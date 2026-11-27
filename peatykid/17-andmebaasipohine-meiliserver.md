## 17. Osa III: andmebaasipõhine meiliserver – põhimõtted

Peatükkides 10–13 ehitatud meiliserveris on iga meilikasutaja **Linuxi kasutaja**: `adduser mari` loob nii konto kui ka postkasti, parool on Linuxi parool ja domeen on üks (`perenimi.local`). Laboris on see lihtne ja hea õppimiseks, kuid päris teenusepakkujad ja ettevõtted nii ei tee.

Osas III ehitame sama serveri ümber nii, et **domeenid, postkastid, aliased ja paroolid on MariaDB andmebaasis** ja neid hallatakse **veebiliidesega** (PostfixAdmin). Linuxi kasutajaid meili jaoks enam ei looda.

![Andmebaasipõhine meiliserver](joonised/17-arhitektuur.png)

*Joonis 17.1: PostfixAdmin kirjutab andmebaasi, Postfix ja Dovecot loevad*

### 17.0 Eeldused: mis peab enne Osa III-t töötama

Osa III **ei ehita meiliserverit nullist**. Me võtame peatükkides 10–12 tehtud töötava serveri ja vahetame ühe osa: **kust Postfix ja Dovecot teavad, millised domeenid, postkastid ja paroolid on olemas**. Kõik muu – võrk, DNS, sert, TLS, Postfixi ja Dovecoti põhiseaded, Roundcube – jääb samaks (vt tabel 17.9). Seepärast peavad need enne olema tehtud ja töötama.

| Peatükk | Mis peab olema tehtud | Milleks Osa III seda vajab | Kohustuslik? |
| --- | --- | --- | --- |
| 2 | staatiline IP, hostinimi `mail.perenimi.local`, ufw | sama server, sama nimi | jah |
| 3 | BIND9 Debianis, tsoonis `mail` A-kirje ja **MX-kirje** | PostfixAdmin ei lase lisada domeeni, millel DNS-is kirjeid pole (18.2); teise domeeni `pood` kirjed lisatakse samasse tsooni | jah |
| 7 | **MariaDB Ubuntus** (`mariadb-server`, `mariadb-secure-installation`) | PostfixAdmini andmebaas tuleb samasse MariaDB-sse; Postfix ja Dovecot hakkavad sealt lugema | jah |
| 8 | labori CA ja serdid; Ubuntus `mail.perenimi.local.crt`, Ubuntu usaldab CA-d | PostfixAdmini veebiliides tuleb HTTPS-iga; Postfix ja Dovecot kasutavad edasi sama serti | jah |
| 10 | **Postfix ja Dovecot töötavad**, kõik 10.10 testid läbivad | peatükis 19 muudame just neid seadistusi (`main.cf`, `local.conf`); Mari ja Jaani vanad kirjad kolitakse andmebaasi postkastidesse (19.8) | jah |
| 11 | OpenDKIM, SPF, DMARC, fail2ban | töötavad edasi muutmata; **jaotis 20.2** (DKIM teisele domeenile) eeldab, et OpenDKIM on seadistatud | 18–19 jaoks ei, 20.2 jaoks jah |
| 12 | Roundcube `https://mail.perenimi.local` | PostfixAdmin lisatakse **samasse HTTPS-vhosti** (18.5); pärast peatükki 19 logitakse Roundcube'i sisse täisaadressiga | jah |
| 13 | relay | töötab edasi muutmata, ei ole vajalik | ei |

**Kiirkontroll Ubuntus enne alustamist** – kõik read peavad andma oodatud tulemuse:

```bash
dig +short MX perenimi.local                        # 10 mail.perenimi.local.   (peatükk 3)
hostname -f                                         # mail.perenimi.local       (2.6)
sudo mariadb -e "SELECT VERSION();"                 # 10.11.x-MariaDB           (peatükk 7)
openssl x509 -in /etc/ssl/certs/mail.perenimi.local.crt -noout -subject   # CN = mail.perenimi.local (8.14)
systemctl is-active postfix dovecot apache2         # active active active      (10, 12)
sudo ss -tlnp | grep -E ':(25|465|587|993|443) '    # kõik viis porti kuulavad
swaks --server 192.168.XXX.20 --helo test.perenimi.local \
  --from jaan@perenimi.local --to mari@perenimi.local  # lõpus "250 2.0.0 Ok"   (10.10)
systemctl is-active opendkim                        # active – vajalik jaotises 20.2 (peatükk 11)
```

Ava lisaks Windowsis `https://mail.perenimi.local`, logi sisse kasutajana `mari` ja veendu, et kiri jõudis kohale. Kui mõni rida ebaõnnestub, paranda see **enne** Osa III-t: hiljem on raske aru saada, kas viga on vanas seadistuses või andmebaasis.

> **Tee Ubuntust Proxmoxis hetktõmmis** `enne-osa-3` (VM → *Snapshots* → *Take Snapshot*). Osa III muudab töötava serveri sisemust; kui midagi läheb valesti, saad 10 sekundiga tagasi töötava Osa II serveri juurde.

**Mida Osa III-s juurde tuleb** (paigaldatakse peatükkides 18–19): paketid `postfixadmin`, `postfix-mysql`, `dovecot-mysql`; andmebaas `postfixadmin`; süsteemikasutaja `vmail` (UID 5000) ja kaust `/var/vmail`; lugemiskasutaja `mail_lugeja`; SQL-päringute failid `/etc/postfix/sql/*.cf` ja `/etc/dovecot/dovecot-sql.conf.ext`.

### 17.1 Miks andmebaas?

| Küsimus | Linuxi kasutajad (Osa II) | Andmebaas (Osa III) |
| --- | --- | --- |
| Kuidas lisada kasutajat? | `sudo adduser` – vaja root-õigusi ja SSH-d | veebivorm – haldur ei vaja serverile ligipääsu |
| Mitu domeeni? | üks (`mydestination`); teine domeen = samad kasutajanimed | piiramatult: `mari@perenimi.local` ja `mari@pood.perenimi.local` on eri postkastid |
| Kas meilikasutaja on ka serveri kasutaja? | jah – iga konto on rünnatav ka teistest teenustest (nt SSH, kui shell unustati keelata) | ei – meilikontol pole serveris mingit õigust |
| Kus on parool? | `/etc/shadow`, muuta saab `passwd` käsuga | andmebaasis räsituna; kasutaja saab ise veebis muuta |
| Aliased | `/etc/aliases` + `newaliases`, ainult root | veebivorm, kehtib kohe |
| Kas muudatus vajab teenuste taaskäivitust? | aliaste puhul `newaliases` | **ei** – iga kiri teeb värske päringu |
| Halduse jagamine | ei saa | domeeni haldur näeb ainult oma domeeni |
| Mastaap | sadu kasutajaid | sadu tuhandeid |

Selle hinnaks on rohkem liikuvaid osi: andmebaas, SQL-päringud, eraldi postkastide omanik `vmail` ja veebirakendus, mida tuleb uuendada ja kaitsta.

### 17.2 Postfixi aadressiklassid

Postfix jagab kõik domeenid **klassidesse**. Klass määrab, kuidas Postfix kirja käsitleb. See on kogu Osa III võtmemõiste.

| Klass | Seade | Mida tähendab | Kus laboris |
| --- | --- | --- | --- |
| **local** | `mydestination` | domeen kuulub serverile, kasutajad on **Linuxi kasutajad** (`/etc/passwd`), aliased `/etc/aliases` | Osa II: `perenimi.local`; Osa III: ainult `mail.perenimi.local` ja `localhost` (serveri enda kirjad) |
| **virtual alias** | `virtual_alias_domains` / `virtual_alias_maps` | domeenil pole postkaste, kõik aadressid suunatakse mujale | aliased (`info@` → `mari@`, `jaan@`) |
| **virtual mailbox** | `virtual_mailbox_domains` | domeen kuulub serverile, postkastid on **virtuaalsed** (andmebaasis), ühe süsteemikasutaja omanduses | Osa III: `perenimi.local`, `pood.perenimi.local` |
| **relay** | `relay_domains` | server on domeeni vahejaam (nt varu-MX), viib kirja edasi | laboris ei kasuta |
| **default** | – | kõik muu: saata välja (MX-i järgi või `relayhost`-ile) | `gmail.com` jne |

> **Üks domeen saab olla ainult ühes klassis.** Kui `perenimi.local` jääb `mydestination`-isse ja lisatakse ka `virtual_mailbox_domains`-isse, kirjutab Postfix logisse `warning: do not list domain perenimi.local in BOTH mydestination and virtual_mailbox_domains` ja kasutab local-klassi – kirjad lähevad Linuxi kasutajatele, mitte andmebaasi postkastidesse.

### 17.3 Kuidas kiri saab kohale

![Kuidas Postfix otsustab](joonised/17-otsing.png)

*Joonis 17.2: Iga saaja kohta tehakse kuni kolm SQL-päringut*

Kui Postfix saab `RCPT TO:<info@perenimi.local>`:

1. **Kas domeen on meie oma?** `virtual_mailbox_domains` → päring tabelisse `domain`. Kui ei, kehtivad tavalised relee reeglid (10.5).
2. **Kas aadress on alias?** `virtual_alias_maps` → päring tabelisse `alias`. Kui jah, asendatakse saaja aliase sihtaadressidega (`mari@…`, `jaan@…`) ja kontroll algab nende jaoks otsast. Alias võib osutada ka teise domeeni või välisele aadressile.
3. **Kas postkast on olemas?** `virtual_mailbox_maps` → päring tabelisse `mailbox`. Kui ei leita, vastab Postfix **kohe** SMTP-vestluse ajal `550 5.1.1 User unknown in virtual mailbox table` – saatja saab vea kohe, mitte hiljem tagastusteatena.
4. **Kohaletoimetamine.** `virtual_transport = lmtp:unix:private/dovecot-lmtp` → kiri antakse Dovecotile. Dovecot küsib andmebaasist (`user_query`), kus on postkast (`/var/vmail/perenimi.local/mari/`), ja kirjutab kirja sinna kasutaja `vmail` õigustes.

Sisselogimisel (IMAP või SMTP AUTH) küsib Dovecot `password_query` päringuga parooli räsi ja võrdleb.

### 17.4 Andmebaasi tabelid

PostfixAdmin loob andmebaasi `postfixadmin` ja selles ~15 tabelit. Postfixi ja Dovecoti jaoks on olulised kolm:

![PostfixAdmini tabelid](joonised/17-tabelid.png)

*Joonis 17.3: domain, mailbox ja alias*

| Tabel | Olulised veerud | Kes kasutab |
| --- | --- | --- |
| `domain` | `domain`, `description`, `aliases`/`mailboxes` (piirangud), `active` | Postfix (kas domeen on meie oma?) |
| `mailbox` | `username` (= täisaadress), `password` (räsi), `name`, `maildir` (suhteline tee), `quota`, `domain`, `active` | Postfix (kas postkast on olemas?), Dovecot (parool, postkasti asukoht) |
| `alias` | `address`, `goto` (üks või mitu aadressi komaga), `domain`, `active` | Postfix (kuhu suunata?) |
| `admin`, `domain_admins` | haldurid ja nende domeenid | ainult PostfixAdmin |
| `log` | kes mida muutis | ainult PostfixAdmin |

`active = 1/0` laseb konto ajutiselt välja lülitada ilma andmeid kustutamata – kõik päringud sisaldavad tingimust `AND active = '1'`.

### 17.5 Postkastide omanik: kasutaja vmail

Linuxi kasutajate puhul kuulus iga postkast oma kasutajale (`/home/mari` → `mari`). Virtuaalkasutajatel pole Linuxis kontot, seega kuuluvad **kõik postkastid ühele süsteemikasutajale** `vmail` (UID ja GID 5000). Dovecot kirjutab ja loeb postkaste selle kasutaja õigustes.

```text
/var/vmail/                      omanik vmail:vmail, õigused 770
├── perenimi.local/
│   ├── admin/                   Maildir: cur/ new/ tmp/ .Sent/ .Trash/ …
│   ├── jaan/
│   └── mari/
└── pood.perenimi.local/
    └── myyk/
```

Kaust luuakse esimese kirja saabumisel automaatselt – PostfixAdmini postkasti loomine ise kettale midagi ei kirjuta.

### 17.6 Paroolid andmebaasis

Paroole ei hoita kunagi avatekstina. Andmebaasis on **räsi** (*hash*) – ühesuunaline funktsioon, millest parooli tagasi arvutada ei saa:

```text
{SHA512-CRYPT}$6$mldhfPM1uZYz9j0r$pjIX1P6GWnG25FLmKM8RlIvSuqmYSPAd1yKcZUCMJ…
 ^^^^^^^^^^^^^ ^^ ^^^^^^^^^^^^^^^^ ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
 skeem Dovecotile  sool (salt)      räsi
              $6$ = SHA-512 crypt
```

- **Sool** (*salt*) on juhuslik ja igal paroolil erinev – kahel kasutajal sama parooliga on erinev räsi ning eelnevalt arvutatud räsitabelitest (*rainbow tables*) pole kasu.
- SHA512-CRYPT räsib parooli tuhandeid kordi järjest, mis teeb äraarvamise aeglaseks.
- Eesliide `{SHA512-CRYPT}` ütleb Dovecotile, millise skeemiga räsi kontrollida.

Sisselogimisel räsib Dovecot kasutaja sisestatud parooli sama soolaga ja võrdleb tulemust andmebaasis olevaga.

> **Ära kasuta** PostfixAdmini vaikeväärtust `md5crypt` ega `cleartext`. MD5 on tänapäeval liiga kiire ja avatekst tähendab, et andmebaasi varundusega lekivad kõik paroolid.

### 17.7 Vähima õiguse põhimõte

Andmebaasis on **kaks kasutajat**:

| Kasutaja | Õigused | Kes kasutab | Miks |
| --- | --- | --- | --- |
| `postfixadmin` | kõik õigused andmebaasile `postfixadmin` | PostfixAdmin (veebiliides) | peab saama lisada, muuta ja kustutada |
| `mail_lugeja` | ainult `SELECT` | Postfix, Dovecot | need ainult loevad. Kui Postfixi seadistusfail lekib, ei saa selle parooliga midagi muuta |

### 17.8 PostfixAdmin ja alternatiivid

**PostfixAdmin** on 2003. aastast arendatav avatud lähtekoodiga PHP-rakendus, mis on Ubuntu pakihoidlas (versioon 3.3). See haldab domeene, postkaste, aliasi ja haldureid, oskab eesti keelt ning sisaldab kasutaja portaali, kus kasutaja saab ise parooli muuta. Selle andmebaasiskeem on de facto standard – paljud juhendid ja tööriistad eeldavad just seda.

Teised võimalused: **ViMbAdmin**, **Modoboa** (Python, sisaldab ka DKIM-i ja statistikat), **iRedMail** ja **mailcow** (terviklikud paketid, mis paigaldavad kogu meiliserveri koos haldusliidesega), või **oma PHP-rakendus** sama andmebaasiskeemi peal.

### 17.9 Mis muutub võrreldes Osaga II

| Komponent | Osa II | Osa III |
| --- | --- | --- |
| Domeeni koht Postfixis | `mydestination` | `virtual_mailbox_domains` (SQL) |
| Kasutaja olemasolu | `/etc/passwd` | `virtual_mailbox_maps` (SQL) |
| Aliased | `/etc/aliases` | `virtual_alias_maps` (SQL) + `/etc/aliases` ainult serveri enda kirjadele |
| Kohaletoimetamine | `mailbox_transport` (local → LMTP) | `virtual_transport` (otse LMTP) |
| Saatja kontroll | `regexp:login_maps.regexp` | SQL (`saatjad.cf`) |
| Dovecot passdb / userdb | PAM / passwd | SQL / SQL |
| Kasutajanimi | `mari` (`%Ln`) | `mari@perenimi.local` (`%Lu`) |
| Postkast | `/home/mari/Maildir` | `/var/vmail/perenimi.local/mari` |
| TLS, DKIM, SPF, DMARC, fail2ban, Roundcube, relay | – | **jääb samaks** |

### 17.10 Osa III ülesehitus

| Peatükk | Sisu |
| --- | --- |
| 18 | PostfixAdmin: andmebaas, veebiliides, domeenid, postkastid, aliased |
| 19 | Postfix ja Dovecot loevad andmebaasi; vanade postkastide kolimine |
| 20 | Igapäevane haldus, teine domeen ja DKIM, varundus, laborid 13–15, tõrkeotsing |

Interaktiivne harjutus: [virtuaalpostkastide simulaator](https://valdonolvak.github.io/meili--ja_veebiserverite_haldus/interaktiivne/virtuaal-simulaator.html) – muuda tabeleid ja vaata, milliseid SQL-päringuid Postfix ja Dovecot teevad.

> **Eeldused** ja kiirkontroll on jaotises [17.0](#170-eeldused-mis-peab-enne-osa-iii-t-töötama). Enne peatükki 18 tee Ubuntust hetktõmmis `enne-osa-3`.
