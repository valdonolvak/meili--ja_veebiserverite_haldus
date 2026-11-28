## 11. Meiliserveri turvalisus: DKIM, SPF, DMARC ja fail2ban

Peatükis 10 tehtud server on juba **suletud releega**, **krüpteeritud ühendustega** ja **autentimisega**. Selles peatükis lisame selle, mis aitab **teistel serveritel** sinu kirju usaldada (SPF, DKIM, DMARC), ja kaitse paroolide äraarvamise vastu (fail2ban).

![Meiliserveri kaitsekihid](joonised/10-kaitsekihid.png)

*Joonis 11.1: Kaitsekihid ja kus need laboris seadistatakse*

### 11.0 Mida saab laboris kontrollida

SPF-i, DKIM-i ja DMARC-i kontrollib alati **vastuvõttev** server. Laboris on meie domeen `perenimi.local` ainult laborivõrgus ja kirjad liiguvad meie enda serveris, seega mõne osa töö on näha ainult siis, kui keegi kirja „väljastpoolt“ toob. Selle rolli saab laboris **Debian**: ta saadab `swaks`-iga pordile 25 kirju nagu võõras meiliserver.

| Osa | Laboris | Kuidas kontrollid |
| --- | --- | --- |
| DKIM allkiri väljaminevatele kirjadele | **töötab täielikult** | kirjas on päis `DKIM-Signature` (11.5, 11.7) |
| DKIM avalik võti DNS-is | **töötab täielikult** | `opendkim-testkey` → `key OK` (11.7) |
| DKIM allkirja kehtivus ja kirja muutmine | **töötab täielikult** | `opendkim-testmsg` – muudetud kiri annab `Bad signature` (11.7) |
| SPF ja DMARC kirjed DNS-is | **töötab täielikult** | `dig +short TXT …` Debianis (11.6) |
| SPF-kontroll sissetulevale kirjale | töötab, kui teed 11.11 | Debian võltsib saatjat `mari@perenimi.local` → `550 5.7.23 … SPF fail` |
| DMARC-kontroll sissetulevale kirjale | töötab, kui teed 11.11 | Debian võltsib `From:` päist → kiri jääb karantiini (`postqueue -p`) |
| fail2ban | **töötab täielikult** | Debianist 6 vale parooli → IP blokeeritakse (11.8) |
| DMARC raportid (`rua=`) | **ei tööta** | raporteid saadavad suured postiteenused (nt Gmail) neile, kelle domeen on internetis |
| Välised testid (mail-tester.com, Gmaili „Show original“) | **ei tööta** | `.local` domeen ja `192.168.` aadressid pole internetist nähtavad |

> Ubuntu peab leidma `.local` nimed **DNS-ist** (Debiani BIND), mitte mDNS-ist. Kontroll Ubuntus: `resolvectl query -t TXT perenimi.local` peab näitama SPF-kirjet (pärast 11.6). Kui tuleb viga, vaata 2.5 (`nameservers` ja `search: [perenimi.local]` netplanis).

### 11.1 Miks SPF, DKIM ja DMARC?

SMTP-s võib igaüks kirjutada `MAIL FROM:<direktor@pank.ee>` ja `From: direktor@pank.ee` – protokoll seda ei kontrolli. Nii tehakse õngitsuskirju (*phishing*). Kolm DNS-põhist mehhanismi lasevad vastuvõtjal kontrollida, kas kiri tuli päriselt domeeni omanikult.

![SPF, DKIM, DMARC](joonised/10-spf-dkim-dmarc.png)

*Joonis 11.2: Kuidas vastuvõttev server kirja kontrollib*

| | SPF | DKIM | DMARC |
| --- | --- | --- | --- |
| Täisnimi | *Sender Policy Framework* | *DomainKeys Identified Mail* | *Domain-based Message Authentication, Reporting and Conformance* |
| Küsimus | Kas see **IP** tohib saata domeeni nimel? | Kas kiri on **allkirjastatud** domeeni võtmega ja **muutmata**? | Kas SPF/DKIM domeen **ühtib** `From:` päisega ja mida teha, kui ei? |
| Mida kontrollib | ümbriku `MAIL FROM` domeeni | allkirja `d=` domeeni | `From:` päise domeeni |
| DNS-kirje | `perenimi.local TXT "v=spf1 …"` | `s1._domainkey.perenimi.local TXT "v=DKIM1; p=…"` | `_dmarc.perenimi.local TXT "v=DMARC1; …"` |
| Nõrkus üksi | katkeb edasisaatmisel (*forward*) | ei ütle, mida teha, kui allkiri puudub | vajab SPF-i või DKIM-i |

#### Kuidas DKIM-allkiri töötab – samm-sammult

DKIM põhineb samal võtmepaari ideel nagu TLS-serdid (peatükk 8), kuid ilma CA-ta: avalik võti pannakse **DNS-i**.

1. **Ettevalmistus (üks kord).** Genereerime võtmepaari. Privaatvõti jääb serverisse (`s1.private`), avalik võti läheb DNS-i kirjena `s1._domainkey.perenimi.local`.
2. **Saatmine.** Mari saadab kirja. Postfix annab kirja OpenDKIM-ile (*milter*). OpenDKIM arvutab kirja sisust räsi (`bh=`), valib päised (`From`, `To`, `Subject`, `Date` …), arvutab neist allkirja privaatvõtmega (`b=`) ja lisab kirja päise `DKIM-Signature: d=perenimi.local; s=s1; …`.
3. **Vastuvõtmine.** Saaja server loeb päisest `d=perenimi.local` ja `s=s1`, küsib DNS-ist `s1._domainkey.perenimi.local` avaliku võtme ja kontrollib allkirja.
4. **Tulemus.** Kui allkiri klapib, on tõestatud kaks asja: kiri tuli kelleltki, kellel on `perenimi.local` privaatvõti, ja allkirjastatud osa pole teel muudetud. Saaja server lisab päise `Authentication-Results: … dkim=pass`.

**Milter** (*mail filter*) on Postfixi liides väliste filtrite jaoks: Postfix saadab kirja filtrile, filter võib seda muuta (lisada päise), tagasi lükata või lasta läbi. OpenDKIM on milter; samamoodi töötavad rämpspostifiltrid ja viirusetõrje.

> **Vaata animatsioonina:** [e-kirja teekonna animatsioon](https://valdonolvak.github.io/meili--ja_veebiserverite_haldus/interaktiivne/e-kirja-animatsioon.html) näitab, kuidas saaja server SPF-i, DKIM-i ja DMARC-i kontrollib ning mis juhtub, kui ründaja võltsib meie domeeni või muudab kirja teel (stsenaariumid „Võõras server võltsib meie domeeni“ ja „Kirja sisu muudetakse teel“, vale ja õige seadistusega).

### 11.2 OpenDKIM paigaldus ja võti

**Ubuntu:**

```bash
sudo apt update
sudo apt install -y opendkim opendkim-tools

sudo mkdir -p /etc/opendkim/keys/perenimi.local
sudo opendkim-genkey -b 2048 -d perenimi.local -D /etc/opendkim/keys/perenimi.local -s s1 -v
sudo chown -R opendkim:opendkim /etc/opendkim
sudo chmod 700 /etc/opendkim/keys
```

- `-s s1` – **selektor**: võtme nimi. Ühel domeenil võib olla mitu võtit (nt `s1`, `s2` võtmevahetuseks).
- Tekivad failid `s1.private` (privaatvõti, jääb serverisse) ja `s1.txt` (DNS-kirje).
- `-b 2048` – võtme pikkus. 1024 bitti peetakse tänapäeval nõrgaks; 2048 on standard. Pikem võti ei mahu ühte 255-märgilisse DNS TXT stringi – seepärast on `s1.txt` failis võti mitmeks osaks jagatud.
- `chmod 700 keys` – privaatvõtit ei tohi keegi peale OpenDKIM-i lugeda: kes selle saab, saab allkirjastada kirju sinu domeeni nimel.

**Vahekontroll:** `sudo ls -l /etc/opendkim/keys/perenimi.local/` → `s1.private` ja `s1.txt`, omanik `opendkim`.

### 11.3 OpenDKIM tabelid

**Ubuntu:**

```bash
sudo nano /etc/opendkim/key.table
```

```text
s1._domainkey.perenimi.local  perenimi.local:s1:/etc/opendkim/keys/perenimi.local/s1.private
```

```bash
sudo nano /etc/opendkim/signing.table
```

```text
*@perenimi.local  s1._domainkey.perenimi.local
```

```bash
sudo nano /etc/opendkim/trusted.hosts
```

```text
127.0.0.1
::1
localhost
```

| Fail | Küsimus |
| --- | --- |
| `signing.table` | millise saatja aadressiga kirjad allkirjastada ja millise võtmega? |
| `key.table` | kus see võti failisüsteemis asub? |
| `trusted.hosts` | kelle kirju **allkirjastada** (mitte kontrollida)? |

OpenDKIM allkirjastab kirja, kui see tuleb `trusted.hosts`-is olevalt aadressilt **või sisseloginud kasutajalt** (port 587/465, ka Roundcube). Seepärast piisab siin ainult serverist endast.

> **Ära lisa siia kogu laborivõrku (`192.168.XXX.0/24`).** Siis allkirjastaks OpenDKIM ka kirja, mille mõni teine masin (nt Debian) toob pordile 25 **ilma paroolita** ja võltsitud saatjaga `mari@perenimi.local` – võltskiri saaks ehtsa DKIM-allkirja. Selle võtte proovid järele 11.11-s.

### 11.4 /etc/opendkim.conf

**Ubuntu:**

```bash
sudo cp /etc/opendkim.conf /etc/opendkim.conf.orig
sudo nano /etc/opendkim.conf
```

Asenda kogu sisu:

```text
# /etc/opendkim.conf – DKIM allkirjastamine ja kontroll
Syslog                  yes
SyslogSuccess           yes
LogWhy                  yes
UMask                   007
UserID                  opendkim

Mode                    sv
Canonicalization        relaxed/simple
OversignHeaders         From
SignatureAlgorithm      rsa-sha256

KeyTable                refile:/etc/opendkim/key.table
SigningTable            refile:/etc/opendkim/signing.table
ExternalIgnoreList      /etc/opendkim/trusted.hosts
InternalHosts           /etc/opendkim/trusted.hosts

Socket                  inet:8891@127.0.0.1
PidFile                 /run/opendkim/opendkim.pid

# Ubuntu OpenDKIM kasutab DNS-päringuteks libunboundi, mis EI loe /etc/resolv.conf-i
# ja ei leia .local tsooni üles. Seepärast ütleme nimeserveri otse:
Nameservers             192.168.XXX.10
```

| Seade | Selgitus |
| --- | --- |
| `Mode sv` | **s**ign + **v**erify: allkirjastab väljaminevad, kontrollib sissetulevaid |
| `Canonicalization relaxed/simple` | kuidas päiseid/sisu enne räsimist normaliseerida; `relaxed` talub tühikute muutusi päistes |
| `OversignHeaders From` | takistab hiljem teise `From:` päise lisamist |
| `Socket inet:8891@127.0.0.1` | Postfix ühendub TCP-ga – nii pole vaja tegeleda Postfixi chrooti ja sokli õigustega |
| `Nameservers` | **ilma selleta ei leia OpenDKIM laboris DKIM-võtit** ja `opendkim-testkey` annab vea `unexpected reply class/type (-1/-1)` |

```bash
sudo opendkim -n -x /etc/opendkim.conf && echo "seadistus OK"
sudo systemctl restart opendkim
sudo systemctl enable opendkim
sudo ss -tlnp | grep 8891
```

**Vahekontroll:** `sudo systemctl status opendkim` on `active (running)` ja `ss` näitab `127.0.0.1:8891`. Kui teenus ei käivitu, vaata `sudo journalctl -u opendkim -n 20` – sageli on põhjus vale õigus võtmefailil või kirjaviga tabelis.

### 11.5 Postfix kasutab OpenDKIM-i

**Ubuntu:**

```bash
sudo postconf -e \
  'milter_default_action = accept' \
  'milter_protocol = 6' \
  'smtpd_milters = inet:127.0.0.1:8891' \
  'non_smtpd_milters = $smtpd_milters'
sudo systemctl reload postfix
```

- `milter_default_action = accept` – kui OpenDKIM on maas, võetakse kirjad ikkagi vastu (allkirjata). Alternatiiv `tempfail` lükkab kirjad ajutiselt tagasi.
- `non_smtpd_milters` – allkirjastatakse ka käsuga `mail`/`sendmail` saadetud kirjad.
- `smtpd_milters = inet:127.0.0.1:8891` – iga `smtpd` kaudu tulnud kiri saadetakse OpenDKIM-ile. Kas OpenDKIM allkirjastab või kontrollib, otsustab ta ise: kui kiri tuleb `InternalHosts`-is loetletud IP-lt või sisseloginud (SASL) kasutajalt ja saatja domeen on `signing.table`-is → **allkirjastab**; muidu → **kontrollib** olemasolevat allkirja.
- `milter_protocol = 6` – milteri protokolli versioon, mida OpenDKIM toetab.

**Vahekontroll:** saada testkiri (10.10 test 4) ja vaata logist `grep opendkim /var/log/mail.log | tail -2` → `DKIM-Signature field added (s=s1, d=perenimi.local)`. Allkiri on olemas, kuigi DNS-i kirjet veel pole – kontrollija jaoks on see aga veel kasutu.

### 11.6 DNS-kirjed: SPF, DKIM, DMARC (Debian)

Allkiri ja poliitika on kasutud, kui teised neid DNS-ist ei leia. Kõik kolm kirjet lähevad tsooni `perenimi.local` – BIND-i Debianis. Mõtle neist kui avalikest teadetest kogu maailmale:

- **SPF:** „Minu domeeni nimel saadavad kirju ainult need IP-d.“
- **DKIM:** „Siin on minu avalik võti – sellega saad kontrollida minu kirjade allkirju.“
- **DMARC:** „Kui kiri väidab end olevat minu domeenist, aga ei läbi kontrolli, tee sellega nii – ja saada mulle aruanne.“

Vaata Ubuntus DKIM-kirjet ja kopeeri see Debianisse:

**Ubuntu:**

```bash
sudo cat /etc/opendkim/keys/perenimi.local/s1.txt
sudo cp /etc/opendkim/keys/perenimi.local/s1.txt /tmp/ && sudo chmod 644 /tmp/s1.txt
scp /tmp/s1.txt opilane@192.168.XXX.10:
```

Fail on juba BIND-i vormingus (pikk võti on jagatud mitmeks jutumärkides osaks sulgude sees – nii on lubatud):

```text
s1._domainkey	IN	TXT	( "v=DKIM1; h=sha256; k=rsa; "
	  "p=MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEA4zIiLkO5uGrcHua5/…"
	  "OpzKzY7uqCPIuSj3r9hMod+/jaDypCGopY4rDN+Ghp5N7VorBFDostKFB0F…IDAQAB" )  ; ----- DKIM key s1 for perenimi.local
```

**Debian:**

```bash
sudo nano /etc/bind/zones/db.perenimi.local
```

Suurenda **seerianumbrit** ja lisa faili lõppu:

```text
; --- E-posti autentimine ---
@       IN  TXT     "v=spf1 mx -all"
_dmarc  IN  TXT     "v=DMARC1; p=quarantine; adkim=s; aspf=s; rua=mailto:postmaster@perenimi.local"
```

ja DKIM-kirje failist:

```bash
cat ~/s1.txt | sudo tee -a /etc/bind/zones/db.perenimi.local
sudo named-checkzone perenimi.local /etc/bind/zones/db.perenimi.local
sudo rndc reload perenimi.local
dig +short TXT perenimi.local
dig +short TXT _dmarc.perenimi.local
dig +short TXT s1._domainkey.perenimi.local
```

**SPF kirje lahti seletatuna** – `v=spf1 mx -all`:

| Osa | Tähendus |
| --- | --- |
| `v=spf1` | SPF versioon 1 |
| `mx` | lubatud on IP-d, mis on domeeni MX-kirjete taga (`mail` → 192.168.XXX.20) |
| `-all` | kõik teised IP-d: **fail** (`~all` = softfail, `?all` = neutraalne) |

Muud võimalikud osad: `ip4:192.168.XXX.20`, `a`, `include:_spf.google.com` (luba teenusepakkuja serverid).

**DMARC kirje** – `v=DMARC1; p=quarantine; adkim=s; aspf=s; rua=mailto:postmaster@perenimi.local`:

| Osa | Tähendus |
| --- | --- |
| `p=quarantine` | kui kontroll ebaõnnestub, pane rämpsposti. Alustatakse tavaliselt `p=none` (ainult raportid), siis `quarantine`, lõpuks `reject`. |
| `adkim=s`, `aspf=s` | range (*strict*) vastavus: domeen peab täpselt ühtima (`r` = relaxed lubab alamdomeene) |
| `rua=` | kuhu saata koondraportid (teised serverid saadavad päevased XML-raportid) |

### 11.7 DKIM kontroll

**Ubuntu:**

```bash
sudo opendkim-testkey -x /etc/opendkim.conf -d perenimi.local -s s1 -vvv
```

Oodatav viimane rida: `key OK`. (`key not secure` tähendab ainult, et tsoon pole DNSSEC-iga allkirjastatud – laboris normaalne.)

Saada kiri ja kontrolli allkirja:

```bash
swaks --server mail.perenimi.local -p 587 -tls --auth LOGIN --auth-user jaan --auth-password 'jaani-parool' \
      --from jaan@perenimi.local --to mari@perenimi.local --h-Subject "DKIM test"
F=$(sudo bash -c 'grep -l "DKIM test" /home/mari/Maildir/new/* /home/mari/Maildir/cur/* 2>/dev/null' | tail -1)
sudo grep -A1 "^DKIM-Signature" "$F"
sudo opendkim-testmsg -C /etc/opendkim.conf < <(sudo cat "$F") && echo "Allkiri kehtib"
sudo grep opendkim /var/log/mail.log | tail -3      # "DKIM-Signature field added (s=s1, d=perenimi.local)"
```

Allkirja väljad: `d=` domeen, `s=` selektor, `h=` allkirjastatud päised, `bh=` sisu räsi, `b=` allkiri.

> **Miks `sudo bash -c '…'`?** Ubuntu kodukaustad on teistele suletud (`drwxr-x---`). Kui kirjutad `sudo grep … /home/mari/Maildir/new/*`, proovib tärni `*` failinimedeks laiendada **sinu** shell tavakasutajana – see ei näe Mari kausta ja `grep` saab sõna-sõnalt `…/new/*` (viga `No such file or directory`). `sudo bash -c` laiendab tärni root'ina. `cur/` on loendis sellepärast, et kiri liigub sinna, kui Mari on postkasti juba avanud.

### 11.8 fail2ban

Meiliserver, mille port 587 või 993 on internetis nähtav, saab mõne tunni jooksul esimesed paroolide äraarvamise katsed (*brute force*). Ründaja proovib tuhandeid levinud paroole tavaliste kasutajanimedega (`admin`, `info`, `test`). Iga katse läheb logisse, kuid ise ei takista Postfix ega Dovecot midagi.

fail2ban loeb logisid ja blokeerib tulemüüris IP-aadressid, kust tuleb palju valesid paroole.

**Kuidas fail2ban töötab:**

1. **Filter** (regulaaravaldis, `/etc/fail2ban/filter.d/`) teab, milline logirida tähendab ebaõnnestunud sisselogimist ja kust sealt IP-aadress võtta.
2. **Vangla** (*jail*) ütleb, millist logifaili millise filtriga jälgida ja kui palju vigu lubada: `maxretry = 5` vea korral `findtime = 10m` jooksul.
3. **Tegevus** (*action*) – vaikimisi lisab fail2ban tulemüüri reegli, mis blokeerib selle IP `bantime = 1h` ajaks. Pärast seda reegel eemaldatakse automaatselt.

Fail `jail.d/meiliserver.conf` kirjutab üle vaikeseadeid failist `jail.conf` (seda ei muudeta, sest paketiuuendus kirjutaks selle üle).

**Ubuntu:**

```bash
sudo apt update
sudo apt install -y fail2ban
sudo nano /etc/fail2ban/jail.d/meiliserver.conf
```

```ini
[DEFAULT]
bantime  = 1h
findtime = 10m
maxretry = 5
ignoreip = 127.0.0.1/8 ::1
backend  = auto

[sshd]
enabled = true

[postfix-sasl]
enabled  = true
filter   = postfix[mode=auth]
port     = smtp,submission,submissions
logpath  = /var/log/mail.log

[dovecot]
enabled  = true
port     = imaps
logpath  = /var/log/mail.log

[roundcube-auth]
# lülitatakse sisse peatükis 12.9, kui Roundcube'i sisselogimine töötab
enabled  = false
port     = http,https
logpath  = /var/log/roundcube/errors.log
```

> `roundcube-auth` vangla jääb esialgu **välja** (`enabled = false`): logifail `/var/log/roundcube/errors.log` tekib alles peatükis 12 ja fail2ban ei käivitu, kui sisselülitatud vangla logifaili pole. Lisaks loeb fail2ban Roundcube'i logis **iga** ebaõnnestunud sisselogimise veaks – ka siis, kui põhjus on serdis või nimelahenduses, mitte paroolis. Kui see vangla oleks Roundcube'i seadistamise ajal sees, blokeeriks fail2ban pärast viit katset Windowsi kliendi ja `https://mail.perenimi.local` ei avaneks tunni aja jooksul üldse. Lülita vangla sisse 12.9-s, kui sisselogimine juba töötab.

```bash
sudo fail2ban-client -t                       # OK: configuration test is successful
sudo systemctl restart fail2ban
sudo fail2ban-client status
sudo fail2ban-client status postfix-sasl
```

Kas filter tabab päris logiridu?

```bash
sudo fail2ban-regex /var/log/mail.log "postfix[mode=auth]"     # Lines: … matched
```

Test: Windowsi kliendist või Debianist proovi 6 korda vale parooliga (Thunderbird, Roundcube või `swaks … --auth-password vale`). Seejärel:

```bash
sudo fail2ban-client status postfix-sasl      # Banned IP list: 192.168.XXX.10
sudo fail2ban-client set postfix-sasl unbanip 192.168.XXX.10
```

> Ära blokeeri iseennast: kui testid Windowsi kliendist ja see satub vanglasse, ei pääse ka Roundcube'i. `ignoreip` reale võib lisada õpetaja masina IP.

### 11.9 Tulemüüri lõplik seis

**Ubuntu:**

```bash
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw status verbose
```

Lubatud peavad olema ainult: 22, 25, 80, 443, 465, 587, 993. Port 8891 (OpenDKIM) kuulab ainult `127.0.0.1` ega vaja tulemüüri reeglit.

### 11.10 Turvakontrolli tabel

| Kontroll | Käsk / tegevus | Oodatav tulemus |
| --- | --- | --- |
| Avatud relee | test 3 peatükis 10.10 | `554 5.7.1 Relay access denied` |
| AUTH ilma TLS-ita | test 6 | AUTH-i ei pakuta |
| Võltssaatja | test 5 | `553 5.7.1 … not owned by user` |
| Saatmine ilma paroolita pordilt 587 | `swaks --server mail.perenimi.local -p 587 -tls --from mari@perenimi.local --to jaan@perenimi.local` | `554 5.7.1 … Client host rejected: Access denied` |
| VRFY | `openssl s_client -starttls smtp -connect mail.perenimi.local:587 -crlf -quiet`, siis `VRFY mari` | `502 5.5.1 VRFY command is disabled` |
| Vanad TLS-versioonid | `openssl s_client -connect mail.perenimi.local:993 -tls1_1` | ühendus ebaõnnestub |
| DKIM allkiri | 11.7 | `key OK`, allkiri kehtib |
| fail2ban | 11.8 | IP blokeeritakse |
| SPF sissetulevale kirjale (valikuline) | 11.11 test 1 Debianist | `550 5.7.23 … SPF fail - not authorized` |
| DMARC sissetulevale kirjale (valikuline) | 11.11 test 4 Debianist | `milter-hold`, kiri on `postqueue -p` loendis `!`-ga |

### 11.11 Valikuline: sissetulevate kirjade SPF- ja DMARC-kontroll

Seni tegi meie server SPF-i, DKIM-i ja DMARC-i jaoks ainult **saatja** poole: allkirjastas kirjad ja avaldas DNS-is kirjed. Nüüd paneme ta ka **vastuvõtjana** kontrollima, kas pordile 25 toodud kiri tuli päriselt sealt, kust väidab. Võõra meiliserveri rolli mängib **Debian**.

Selleks on kaks lisateenust:

| Teenus | Pakett | Mida teeb | Kuidas Postfixiga ühendub |
| --- | --- | --- | --- |
| SPF-kontroll | `postfix-policyd-spf-python` | kontrollib ümbriku `MAIL FROM` domeeni SPF-kirjet, `fail` korral lükkab kirja tagasi | *policy service* – Postfix küsib RCPT TO ajal „kas lubada?“ |
| DMARC-kontroll | `opendmarc` | võrdleb `From:` päise domeeni SPF-i ja DKIM-i tulemusega ning rakendab domeeni DMARC-poliitikat (`p=quarantine` → karantiini) | *milter*, nagu OpenDKIM |

Mõlemad kontrollivad ainult **võõrastelt serveritelt pordile 25** tulevaid kirju. Sisseloginud kasutajaid (587/465, Roundcube) need ei puuduta.

#### A. SPF-kontroll

**Ubuntu:**

```bash
sudo apt update
sudo apt install -y postfix-policyd-spf-python
sudo nano /etc/postfix/master.cf
```

Lisa faili **lõppu** (teine rida algab tühikutega – see on eelmise rea jätk):

```text
policyd-spf  unix  -       n       n       -       0       spawn
    user=policyd-spf argv=/usr/bin/policyd-spf
```

Lisa SPF-kontroll saajapiirangutesse – **pärast** `reject_unauth_destination`:

```bash
sudo postconf -e \
  'policyd-spf_time_limit = 3600' \
  'smtpd_recipient_restrictions = reject_non_fqdn_recipient, permit_mynetworks, reject_unauth_destination, check_policy_service unix:private/policyd-spf, reject_unknown_recipient_domain'
sudo postfix check
sudo systemctl restart postfix
```

| Osa | Selgitus |
| --- | --- |
| `spawn … argv=/usr/bin/policyd-spf` | Postfix käivitab vajadusel SPF-kontrolli programmi kasutajana `policyd-spf` |
| `check_policy_service unix:private/policyd-spf` | iga saaja juures küsitakse SPF-programmilt: `fail` → `550 5.7.23`, muu → lubatakse ja kirjale lisatakse päis `Received-SPF` |
| järjekord | `permit_mynetworks` (server ise) ja `reject_unauth_destination` (relee) enne – SPF-i kontrollitakse ainult kirjadel, mis on meie domeenile. Pordil 587 kehtivad `master.cf`-i omad piirangud, sinna SPF-kontrolli ei lisata. |
| `policyd-spf_time_limit` | Postfix ootab SPF-programmi vastust kuni tund (DNS-päringud võivad venida) |

Seaded on failis `/etc/postfix-policyd-spf-python/policyd-spf.conf`. Vaikimisi `HELO_reject = Fail` ja `Mail_From_reject = Fail` sobivad, muuta pole vaja.

**Test 1 – Debian võltsib saatjat (PEAB ebaõnnestuma).** Debian ütleb, et kiri on Marilt, aga Debiani IP ei ole `perenimi.local` MX-server:

**Debian:**

```bash
swaks --server 192.168.XXX.20 --helo debian.perenimi.local \
      --from mari@perenimi.local --to jaan@perenimi.local --h-Subject "SPF test"
```

Oodatav:

```text
<** 550 5.7.23 <jaan@perenimi.local>: Recipient address rejected: Message rejected due to: SPF fail - not authorized. …ip=192.168.XXX.10;r=perenimi.local
```

**Test 2 – õige server (peab õnnestuma).** Sama kiri Ubuntust endast – IP `192.168.XXX.20` on MX:

**Ubuntu:**

```bash
swaks --server 192.168.XXX.20 --helo mail.perenimi.local \
      --from mari@perenimi.local --to jaan@perenimi.local --h-Subject "SPF pass"
sudo bash -c 'grep -h "^Received-SPF" $(grep -l "SPF pass" /home/jaan/Maildir/new/* /home/jaan/Maildir/cur/* 2>/dev/null)'
```

Oodatav: `250 2.0.0 Ok` ja päis `Received-SPF: Pass (mailfrom) … client-ip=192.168.XXX.20`.

**Test 3 – Debian saadab oma nimel (peab õnnestuma).** `--from root@debian.perenimi.local`: domeenil `debian.perenimi.local` pole SPF-kirjet, tulemus on `None` ja kiri võetakse vastu. SPF keelab ainult seda, mida domeeni omanik on oma kirjes keelanud.

> **NB!** Pärast seda annab peatüki 10.10 **test 2 Debianist** (`--from jaan@perenimi.local`) vea `550 5.7.23 … SPF fail`. See on õige käitumine – Debian ei tohi meie domeeni nimel saata. Tee test 2 edaspidi Ubuntus või kasuta Debianis oma domeeni saatjat (`--from root@debian.perenimi.local`).

#### B. DMARC-kontroll (OpenDMARC)

SPF kontrollib ainult ümbrikku (`MAIL FROM`). Inimene näeb aga päist `From:`. Ründaja saab ümbrikusse panna oma domeeni (SPF läbib) ja päisesse `From: mari@perenimi.local`. Seda püüab kinni DMARC: `From:` domeen peab ühtima SPF-i **või** DKIM-i domeeniga.

**Ubuntu:**

```bash
sudo apt install -y opendmarc
```

Paigaldus küsib *„Configure database for opendmarc with dbconfig-common?“* – vasta **No** (andmebaasi on vaja ainult raportite saatmiseks, laboris neid ei saadeta).

```bash
sudo cp /etc/opendmarc.conf /etc/opendmarc.conf.orig
sudo nano /etc/opendmarc.conf
```

Asenda kogu sisu:

```text
# /etc/opendmarc.conf – sissetulevate kirjade DMARC-kontroll
AuthservID                  mail.perenimi.local
TrustedAuthservIDs          mail.perenimi.local
IgnoreAuthenticatedClients  true
IgnoreHosts                 /etc/opendmarc/ignore.hosts
SPFSelfValidate             true
RejectFailures              true
HoldQuarantinedMessages     true

Socket                      inet:8893@127.0.0.1
PidFile                     /run/opendmarc/opendmarc.pid
PublicSuffixList            /usr/share/publicsuffix/public_suffix_list.dat
Syslog                      true
UMask                       0002
UserID                      opendmarc
```

```bash
sudo mkdir -p /etc/opendmarc
printf '127.0.0.1\n::1\n' | sudo tee /etc/opendmarc/ignore.hosts
sudo systemctl restart opendmarc
sudo systemctl enable opendmarc
sudo ss -tlnp | grep 8893                                     # 127.0.0.1:8893
sudo postconf -e 'smtpd_milters = inet:127.0.0.1:8891, inet:127.0.0.1:8893'
sudo systemctl reload postfix
```

| Seade | Selgitus |
| --- | --- |
| `AuthservID` / `TrustedAuthservIDs` | serveri nimi päises `Authentication-Results`; OpenDMARC usaldab OpenDKIM-i tulemust ainult sama nimega päisest |
| `IgnoreAuthenticatedClients` | sisseloginud kasutajate kirju ei kontrollita – need on meie omad |
| `SPFSelfValidate` | OpenDMARC teeb SPF-kontrolli ise, kui varasemat tulemust pole |
| `RejectFailures` | `p=reject` korral lükatakse kiri tagasi (`550 5.7.1`) |
| `HoldQuarantinedMessages` | `p=quarantine` korral jääb kiri Postfixi **ootejärjekorda** (*hold*) – administraator vaatab üle, kas kustutada või edasi saata |
| `smtpd_milters = …8891, …8893` | **järjekord on tähtis:** kõigepealt OpenDKIM (kontrollib allkirja), siis OpenDMARC (kasutab DKIM-i tulemust) |

**Test 4 – Debian võltsib `From:` päist (läheb karantiini).** Ümbrik on Debiani oma (`root@debian…`), päis väidab, et kiri on Marilt:

**Debian:**

```bash
swaks --server 192.168.XXX.20 --helo debian.perenimi.local \
      --from root@debian.perenimi.local --h-From 'Mari <mari@perenimi.local>' \
      --to jaan@perenimi.local --h-Subject "DMARC test"
```

Debian saab vastuseks `250 Ok` – ründajale ei öelda, et kiri karantiini läks. Vaata Ubuntus:

**Ubuntu:**

```bash
sudo postqueue -p
sudo grep milter-hold /var/log/mail.log | tail -1
```

```text
-Queue ID-  --Size-- ----Arrival Time---- -Sender/Recipient-------
1D96FC4150!     627 Sat Nov 28 14:37:13  root@debian.perenimi.local
                                         jaan@perenimi.local
… milter-hold: END-OF-MESSAGE from debian.perenimi.local[192.168.XXX.10]: milter triggers HOLD action …
```

`!` järjekorranumbri järel tähendab **ootel** (*on hold*): kiri ei jõua Jaani postkasti. SPF andis `None` (Debiani domeenil kirjet pole), DKIM-allkirja polnud ja `From:` domeen `perenimi.local` ei ühti kummagagi → DMARC `fail` → meie kirje ütleb `p=quarantine`.

```bash
sudo postcat -hq 1D96FC4150 | grep -E "^(From|Authentication-Results)"   # dmarc=fail (p=quarantine …)
sudo postsuper -d 1D96FC4150      # kustuta
# või: sudo postsuper -H 1D96FC4150   # vabasta ja toimeta kohale
```

**Test 5 – DKIM päästab DMARC-i (peab õnnestuma).** Kui kiri kannab kehtivat `perenimi.local` allkirja, läbib DMARC ka siis, kui selle toob kohale teine server (nt listiserver või edasisuunamine). Kopeeri Mari postkastist mõni 11.7 allkirjastatud kiri Debiani ja saada see sealt uuesti:

**Ubuntu:**

```bash
F=$(sudo bash -c 'grep -l "DKIM test" /home/mari/Maildir/new/* /home/mari/Maildir/cur/* 2>/dev/null' | tail -1)
sudo sed '1,/^DKIM-Signature/{/^DKIM-Signature/!d}' "$F" > /tmp/allkirjaga.eml    # eemalda Postfixi lisatud read enne allkirja
scp /tmp/allkirjaga.eml opilane@192.168.XXX.10:
```

**Debian:**

```bash
swaks --server 192.168.XXX.20 --helo debian.perenimi.local \
      --from root@debian.perenimi.local --to jaan@perenimi.local --data @allkirjaga.eml
```

Jaani postkasti jõudnud kirjas on `dkim=pass header.d=perenimi.local` ja `dmarc=pass` – SPF ei klapinud, aga ühtiv DKIM-allkiri piisab.

| Test | Saatja (Debian) | SPF | DKIM | DMARC | Tulemus |
| --- | --- | --- | --- | --- | --- |
| 1 | ümbrik `mari@perenimi.local` | **fail** | – | – | `550 5.7.23`, kiri tagasi |
| 2 | Ubuntu, ümbrik `mari@perenimi.local` | pass | – | pass | postkasti |
| 3 | ümbrik ja päis `root@debian.perenimi.local` | none | – | none | postkasti |
| 4 | ümbrik `root@debian…`, päis `From: mari@perenimi.local` | none | none | **fail** | karantiin (`hold`) |
| 5 | ümbrik `root@debian…`, allkirjastatud Mari kiri | none | **pass** | pass | postkasti |

Täielikum lahendus, mis teeb ühe teenusena DKIM-i, SPF-i, DMARC-i ja rämpspostifiltri, on **Rspamd**.
