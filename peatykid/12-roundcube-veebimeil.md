## 12. Veebimeil Roundcube (Ubuntu)

Lõppeesmärk: Windowsi kliendis avad brauseris **`https://mail.perenimi.local`**, logid sisse kasutajaga `mari`, loed kirju ja saadad neid nii oma domeeni kui ka välja. Selleks paigaldame Ubuntu masinasse Apache2 ja **Roundcube'i**.

![Roundcube on vahendaja](joonised/11-roundcube.png)

*Joonis 12.1: Roundcube ühendub kasutaja nimel Dovecoti ja Postfixiga*

#### Kuidas veebimeil töötab

Roundcube on **PHP-rakendus**, mis töötab Ubuntu Apache'is. Kasutaja brauser räägib ainult Roundcube'iga (HTTPS). Kõik meiliga seotud tegevused teeb Roundcube kasutaja nimel ise:

1. **Sisselogimine.** Kasutaja sisestab nime ja parooli. Roundcube **ei kontrolli parooli ise** – ta proovib nende andmetega Dovecoti IMAP-i sisse logida. Kui Dovecot lubab, on kasutaja sees. Roundcube hoiab parooli krüpteeritult sessioonis (`des_key` võtmega), sest vajab seda iga järgmise IMAP-päringu ja kirja saatmise jaoks.
2. **Kirjade lugemine.** Iga kord, kui kasutaja avab kausta või kirja, teeb Roundcube IMAP-päringu. Kirjad jäävad Dovecoti postkasti; Roundcube hoiab ainult vahemälu.
3. **Kirja saatmine.** Roundcube ühendub Postfixi pordile 587, teeb STARTTLS-i ja logib sisse **sama kasutaja ja parooliga** (`%u`, `%p`). Postfixi jaoks on Roundcube tavaline meiliklient nagu Thunderbird.
4. **Saadetud kirja koopia.** Postfix ei pane saadetud kirja kuhugi. Roundcube salvestab koopia IMAP-iga kausta „Saadetud“ (*Sent*).

Seepärast peavad enne Roundcube'i kõik peatüki 10 testid töötama: kui IMAP või port 587 ei tööta, ei tööta ka Roundcube.

### 12.1 Mõisted

| Termin | Selgitus |
| --- | --- |
| Veebimeil | MUA, mis töötab serveris ja mida kasutatakse brauseriga. |
| Roundcube | PHP-s kirjutatud avatud lähtekoodiga veebimeil. Ei hoia kirju ise – kasutab IMAP-i ja SMTP-d. |
| `imap_host` / `smtp_host` | kuhu Roundcube ühendub. Eesliide `ssl://` = implicit TLS (993), `tls://` = STARTTLS (587). |
| `%u` / `%p` | sisseloginud kasutaja nimi / parool – Roundcube kasutab neid ka SMTP autentimiseks. |
| SQLite | failipõhine andmebaas; Roundcube hoiab seal seadeid, kontakte, sessioone. Eraldi andmebaasiserverit pole vaja. |
| Sessioon | sisselogimise olek, seotud küpsisega. `ip_check` seob selle kliendi IP-ga. |

### 12.2 Paigaldus

**Ubuntu:**

```bash
sudo apt update
sudo apt install -y apache2 roundcube roundcube-sqlite3 roundcube-plugins php-intl
```

Paigaldusdialoogis:

| Küsimus | Vastus |
| --- | --- |
| Configure database for roundcube with dbconfig-common? | **Yes** |
| Database type to be used by roundcube | **sqlite3** |

Kui dialoog jäi vahele või valisid valesti: `sudo dpkg-reconfigure roundcube-core`.

Paigaldus loob:

| Asukoht | Sisu |
| --- | --- |
| `/etc/roundcube/config.inc.php` | **sinu seadistus** |
| `/etc/roundcube/defaults.inc.php` | kõik võimalikud seaded vaikeväärtustega – ära muuda, kopeeri vajalik `config.inc.php`-sse |
| `/var/lib/roundcube/public_html/` | veebi juurkaust (`DocumentRoot`) |
| `/var/lib/dbconfig-common/sqlite3/roundcube/` | SQLite andmebaas |
| `/var/log/roundcube/errors.log` | vead ja ebaõnnestunud sisselogimised (fail2ban loeb seda) |

### 12.3 Roundcube'i seadistus

Paketi vaikeseadistus on `imap_host = localhost:143` ja `smtp_host = localhost:587`. **Meie karmistatud serveriga need ei tööta:** port 143 on suletud (10.7) ja pordil 587 kontrollib Roundcube serdi nime – sert on tehtud nimele `mail.perenimi.local`, mitte `localhost`.

**Ubuntu:**

```bash
sudo cp /etc/roundcube/config.inc.php /etc/roundcube/config.inc.php.orig
sudo nano /etc/roundcube/config.inc.php
```

Muuda olemasolevad read:

```php
$config['imap_host'] = ['ssl://mail.perenimi.local:993'];
$config['smtp_host'] = 'tls://mail.perenimi.local:587';
$config['smtp_user'] = '%u';
$config['smtp_pass'] = '%p';
$config['product_name'] = 'Perenimi veebimeil';
```

ja lisa faili lõppu:

```php
// --- Labori lisaseaded ---
$config['username_domain'] = 'perenimi.local';   // "mari" -> mari@perenimi.local
$config['mail_domain'] = 'perenimi.local';       // saatja aadressi domeen
$config['language'] = 'et_EE';
$config['force_https'] = true;
$config['login_autocomplete'] = 0;               // brauser ei salvesta parooli
$config['ip_check'] = true;                      // sessioon seotud IP-ga
$config['session_lifetime'] = 30;                // minutit tegevuseta
$config['plugins'] = ['archive', 'zipdownload'];
```

Kontrolli PHP süntaksit:

```bash
sudo php -l /etc/roundcube/config.inc.php      # No syntax errors detected
```

> **Miks `mail.perenimi.local`, mitte `localhost`?** Roundcube kontrollib TLS-ühenduse serti nagu brauser: nimi peab olema SAN-is ja CA usaldatud. Ubuntu usaldab labori CA-d (8.14), seega ühendus valideerub. Kui CA pole paigaldatud, on `errors.log`-is `certificate verify failed`.

> **Kas peatükk 8 on tehtud? Kontrolli kohe, enne kui Windowsist proovid.**
> ```bash
> openssl x509 -in /etc/ssl/certs/mail.perenimi.local.crt -noout -subject -issuer
> ```
> - `issuer=CN = Perenimi Labori CA` (vms CA nimi) → sert on CA allkirjaga, kõik korras, mine edasi.
> - `issuer=CN = mail.perenimi.local` ehk **`issuer` = `subject`** → see on 10.4 **ajutine isesigneeritud sert**. Sellega ei saa Roundcube sisse logida (logis `Unknown reason`). Lisa kohe faili lõppu **ajutise lahenduse** read – vt 12.10.4.

| Seade | Mida teeb |
| --- | --- |
| `imap_host` | kuhu ja kuidas Roundcube IMAP-iga ühendub. `ssl://` = TLS kohe (993) |
| `smtp_host` | kuhu Roundcube kirjad saatmiseks annab. `tls://` = STARTTLS (587) |
| `smtp_user` / `smtp_pass` = `%u` / `%p` | Postfixi logitakse sisse sama kasutaja ja parooliga, millega Roundcube'i sisse logiti |
| `username_domain` | kui kasutaja kirjutab ainult `mari`, lisatakse `@perenimi.local` |
| `force_https` | HTTP-päring suunatakse HTTPS-ile ka siis, kui Apache seda ei teeks |
| `login_autocomplete = 0` | brauser ei paku parooli salvestamist (ühiskasutatavad arvutid) |
| `ip_check` | kui keegi varastab sessiooniküpsise, ei saa ta seda teisest IP-st kasutada |
| `session_lifetime` | tegevusetuse aeg minutites, mille järel tuleb uuesti sisse logida |

**Vahekontroll:** `sudo php -l /etc/roundcube/config.inc.php` → `No syntax errors detected`.

### 12.4 Apache virtuaalhost mail.perenimi.local

Pakett lisab üldise aliase `/roundcube`, mis töötaks igal saidil. Meie tahame veebimeili **oma nimel**, seega keelame aliase ja teeme vhosti.

**Ubuntu:**

```bash
sudo a2disconf roundcube
sudo a2enmod ssl headers rewrite
sudo a2dissite 000-default
sudo nano /etc/apache2/sites-available/mail.perenimi.local.conf
```

```apache
# HTTP -> suuna kõik HTTPS-ile
<VirtualHost *:80>
    ServerName mail.perenimi.local
    Redirect permanent / https://mail.perenimi.local/
</VirtualHost>

<VirtualHost *:443>
    ServerName mail.perenimi.local
    DocumentRoot /var/lib/roundcube/public_html

    SSLEngine on
    SSLCertificateFile    /etc/ssl/certs/mail.perenimi.local.crt
    SSLCertificateKeyFile /etc/ssl/private/mail.perenimi.local.key

    Header always set Strict-Transport-Security "max-age=31536000"
    Header always set X-Content-Type-Options "nosniff"
    Header always set X-Frame-Options "SAMEORIGIN"
    Header always set Referrer-Policy "same-origin"

    <Directory /var/lib/roundcube/public_html/>
        Options +FollowSymLinks
        AllowOverride All
        Require all granted
    </Directory>
    <Directory /var/lib/roundcube/config>
        Require all denied
    </Directory>
    <Directory /var/lib/roundcube/temp>
        Require all denied
    </Directory>
    <Directory /var/lib/roundcube/logs>
        Require all denied
    </Directory>

    ErrorLog  ${APACHE_LOG_DIR}/mail.perenimi.local_error.log
    CustomLog ${APACHE_LOG_DIR}/mail.perenimi.local_access.log combined
</VirtualHost>
```

```bash
sudo a2ensite mail.perenimi.local
sudo apache2ctl configtest
sudo systemctl reload apache2
```

**Miks eraldi vhost?** Nii on veebimeil oma nimel (`mail.perenimi.local`), oma serdiga ja oma logidega. Port 80 ainult suunab HTTPS-ile – parooli ei tohi kunagi HTTP-ga saata. Päised (`Strict-Transport-Security`, `X-Frame-Options` jt) kaitsevad tüüpiliste veebirünnakute eest: HSTS keelab brauseril HTTP-d kasutada, `X-Frame-Options` takistab Roundcube'i peitmist võõra lehe raami sisse (*clickjacking*).

Roundcube 1.6 hoiab veebis nähtavaid faile kaustas `public_html` – seadistus, logid ja ajutised failid jäävad veebist väljapoole. `Require all denied` plokid on lisakaitse.

#### Tulemüür: pordid 80 ja 443

Ubuntu tulemüür (`ufw`) lubab peatüki 10.9 järel ainult meiliporte (22, 25, 465, 587, 993). Veebiserveri pordid tuleb eraldi avada, muidu jääb Windowsi brauser `https://mail.perenimi.local` avamisel ootama ja lõpuks annab vea *„Saidile ei saa ühendust“* (ERR_CONNECTION_TIMED_OUT).

**Ubuntu:**

```bash
sudo ufw status                 # vaata, mis praegu lubatud on
sudo ufw allow 80/tcp           # HTTP – ainult suunab HTTPS-ile
sudo ufw allow 443/tcp          # HTTPS – Roundcube
sudo ufw status verbose
```

Oodatav väljund (lühendatult):

```text
Status: active
To                         Action      From
--                         ------      ----
22/tcp                     ALLOW IN    Anywhere
25/tcp                     ALLOW IN    Anywhere
587/tcp                    ALLOW IN    Anywhere
465/tcp                    ALLOW IN    Anywhere
993/tcp                    ALLOW IN    Anywhere
80/tcp                     ALLOW IN    Anywhere
443/tcp                    ALLOW IN    Anywhere
```

| Port | Milleks | Miks avatud |
| --- | --- | --- |
| 80 | HTTP | Kui kasutaja kirjutab brauserisse ainult `mail.perenimi.local`, proovib brauser esmalt porti 80. Apache vastab `301` ja suunab HTTPS-ile. Kui 80 on kinni, ei jõua kasutaja suunamiseni. |
| 443 | HTTPS | Roundcube ise: sisselogimine, kirjade lugemine ja saatmine – kõik TLS-iga. |

> **Märkused:**
> - Sama tulemuse annab `sudo ufw allow 'Apache Full'` (Apache'i paigaldus lisab rakenduseprofiili, mis avab 80 ja 443 korraga). Profiile näeb käsuga `sudo ufw app list`.
> - Kui `ufw status` näitab `Status: inactive`, on tulemüür välja lülitatud ja pordid on niigi lahti. Enne sisselülitamist (`sudo ufw enable`) **luba kindlasti SSH**: `sudo ufw allow 22/tcp` – muidu kaotad SSH-ühenduse.
> - Roundcube ise ühendub IMAP-i (993) ja SMTP-ga (587) **samas masinas** (`localhost`) – nende jaoks uusi reegleid vaja ei ole.
> - Kui tegid peatüki 11.9 juba enne, on 80 ja 443 seal lahti tehtud; `ufw` ütleb siis `Skipping adding existing rule`.

Kontroll **Windowsist** (PowerShell):

```powershell
Test-NetConnection mail.perenimi.local -Port 443    # TcpTestSucceeded : True
Test-NetConnection mail.perenimi.local -Port 80     # TcpTestSucceeded : True
```

### 12.5 Manuste suurus

PHP lubab vaikimisi üles laadida 2 MB faili. Postfix lubab 25 MB kirja (10.3); manus kasvab kodeerimisel ~37%, seega sobib ~18 MB manus.

**Ubuntu:**

```bash
sudo nano /etc/php/8.3/apache2/php.ini
```

```ini
upload_max_filesize = 18M
post_max_size = 20M
```

```bash
sudo systemctl reload apache2
```

### 12.6 Test käsurealt

**Ubuntu:**

```bash
curl -sI http://mail.perenimi.local/ | head -2           # 301 -> https://mail.perenimi.local/
curl -s https://mail.perenimi.local/ | grep -o "<title>[^<]*"
```

### 12.7 Test Windowsi kliendist

1. Windowsi klient on saanud DHCP-st aadressi ja nimeserveri `192.168.XXX.10` (peatükk 4) ja labori CA on usaldatud (8.7).
2. Ava **`https://mail.perenimi.local`** – lukk, hoiatust pole.
   Kui leht ei avane üldse ja brauser jääb ootama (*ERR_CONNECTION_TIMED_OUT*), on Ubuntu tulemüüris pordid 80/443 kinni – vt 12.4 „Tulemüür: pordid 80 ja 443“ ja 12.10.2.
3. Logi sisse: kasutaja **`mari`** (või `mari@perenimi.local`) ja Ubuntu kasutaja parool.
4. **Koosta kiri** → saaja `jaan@perenimi.local` → *Saada*.
5. Logi välja, logi sisse kui `jaan` – kiri on postkastis. Vasta sellele.
6. Ava kirja lähtetekst (kirja menüüst **Rohkem** → *Näita lähtekoodi*) ja leia päised `DKIM-Signature: … d=perenimi.local; s=s1` ja `Received: from … with ESMTPSA`.
7. Kontrolli kausta **Saadetud** – Roundcube salvestab sinna koopia IMAP-i kaudu.

Ubuntu logis näed kogu ahelat:

```text
postfix/submission/smtpd[…]: …: client=mail.perenimi.local[192.168.XXX.20], sasl_method=LOGIN, sasl_username=mari
opendkim[…]: …: DKIM-Signature field added (s=s1, d=perenimi.local)
postfix/lmtp[…]: …: to=<jaan@perenimi.local>, relay=mail.perenimi.local[private/dovecot-lmtp], status=sent
```

Pane tähele: Postfixi jaoks on klient **Ubuntu ise** (Roundcube), mitte Windows – Windows räägib ainult HTTPS-i Apache'iga.

> **Kui midagi ei tööta** (leht ei avane, sisselogimine või saatmine ebaõnnestub) – vaata peatüki lõpus jaotist **[12.10 Tõrkeotsing](#1210-tõrkeotsing)**.

### 12.8 Thunderbird (valikuline)

Thunderbirdi või Outlooki saab samale postkastile seadistada käsitsi:

| | Server | Port | Turvalisus | Autentimine | Kasutaja |
| --- | --- | --- | --- | --- | --- |
| Sissetulev (IMAP) | `mail.perenimi.local` | 993 | SSL/TLS | tavaline parool | `mari` |
| Väljaminev (SMTP) | `mail.perenimi.local` | 587 | STARTTLS | tavaline parool | `mari` |

Saada kiri Thunderbirdist ja ava see Roundcube'is – mõlemad näevad sama postkasti, sest kirjad on serveris (IMAP).

### 12.9 Turvalisus

- **fail2ban** `roundcube-auth` vangla (11.8) – lülita see sisse alles nüüd, kui sisselogimine Windowsist **töötab**. fail2ban loeb iga `Login failed` rea veaks, ka siis, kui põhjus oli sert või nimelahendus – seadistamise ajal blokeeriks see Windowsi kliendi.

  ```bash
  sudo sed -i '/^\[roundcube-auth\]/,/^\[/ s/^enabled *= *false/enabled  = true/' /etc/fail2ban/jail.d/meiliserver.conf
  grep -A3 "roundcube-auth" /etc/fail2ban/jail.d/meiliserver.conf   # enabled  = true
  sudo fail2ban-client -t && sudo systemctl restart fail2ban
  sudo fail2ban-client status roundcube-auth
  ```

  Kui Roundcube lakkab hiljem järsku avanemast (brauser jääb ootama), vaata, kas Windowsi IP on vanglas: `sudo fail2ban-client status roundcube-auth` → *Banned IP list*. Vabasta: `sudo fail2ban-client set roundcube-auth unbanip 192.168.XXX.50`.
- `errors.log` peab kuuluma `www-data`-le. Proovi valet parooli ja vaata: `sudo tail -1 /var/log/roundcube/errors.log` → `IMAP Error: Login failed for mari@perenimi.local … from 192.168.XXX.50`.
- Uuenda Roundcube'i regulaarselt (`apt upgrade`) – veebimeil on internetis üks enim rünnatud rakendusi.

### 12.10 Tõrkeotsing

Siin on koos kõik tüüpilised vead, mis Roundcube'iga laboris ette tulevad. **Alusta alati vealogist (12.10.1)** – brauseri teade on lühike, tegelik põhjus on logis. Seejärel vali sümptomi järgi õige alajaotis.

| Mida näed | Tõenäoline põhjus | Vaata |
| --- | --- | --- |
| Brauser jääb ootama, *ERR_CONNECTION_TIMED_OUT* | Ubuntu tulemüür, vale IP, fail2ban blokeering | 12.10.2 |
| *Saiti ei leitud* / *DNS_PROBE_FINISHED_NXDOMAIN* | Windows ei leia nime | 12.10.2 |
| Avaneb Apache'i vaikeleht või vale sait | virtuaalhost pole sisse lülitatud | 12.10.2 |
| Brauser hoiatab serdi eest | Windows ei usalda labori CA-d | 12.10.2 |
| „Ei õnnestunud IMAP serveriga ühendust luua“, logis `getaddrinfo … Name or service not known` | **Ubuntu** ei leia nime `mail.perenimi.local` | 12.10.3 |
| „Ei õnnestunud IMAP serveriga ühendust luua“, logis `Unknown reason` | isesigneeritud (ajutine) sert | 12.10.4 |
| „Ei õnnestunud IMAP serveriga ühendust luua“, logis `Connection refused` | Dovecot ei tööta või vale port | 12.10.5 |
| „Sisselogimine ebaõnnestus“, logis `AUTHENTICATIONFAILED` | vale kasutajanimi või parool | 12.10.6 |
| Kirja saatmisel „SMTP viga“ | Roundcube ei saa Postfixiga ühendust või sisse | 12.10.7 |

#### 12.10.1 Kõigepealt: Roundcube'i vealogi

Brauseris näitab Roundcube ainult lühikest teadet („Sisselogimine ebaõnnestus“ või „Ei õnnestunud IMAP serveriga ühendust luua“). **Tegelik põhjus on alati kirjas Ubuntu failis `/var/log/roundcube/errors.log`.** Ära hakka seadistust huupi muutma – loe enne logi.

**Ubuntu:**

```bash
# Viimased read
sudo tail -20 /var/log/roundcube/errors.log

# Jälgi logi otse: käivita see, siis proovi Windowsis sisse logida ja vaata, mis rida tekib
sudo tail -f /var/log/roundcube/errors.log          # välju Ctrl+C

# Ainult sisselogimise vead
sudo grep "Login failed" /var/log/roundcube/errors.log | tail -5
```

Logirida on pikk, aga seda saab lugeda tükkhaaval. Näide päris laborist:

```text
[28-Nov-2026 09:25:32 +0000]: <97p3r6td> IMAP Error: Login failed for mari@kaasik.local
against mail.kaasik.local from 192.168.16.51. Could not connect to ssl://mail.kaasik.local:993:
php_network_getaddresses: getaddrinfo for mail.kaasik.local failed: Name or service not known
in /usr/share/roundcube/program/lib/Roundcube/rcube_imap.php on line 211
```

| Logi osa | Tähendus |
| --- | --- |
| `[28-Nov-2026 09:25:32 +0000]` | aeg **UTC-s** (Eesti aeg = +2 h talvel) |
| `<97p3r6td>` | brauseri sessiooni ID – sama ID-ga read on sama katse |
| `IMAP Error: Login failed for mari@kaasik.local` | kes proovis sisse logida – **see ei tähenda veel, et parool oli vale** |
| `against mail.kaasik.local` | millise IMAP-serveriga Roundcube ühenduda proovis (`imap_host`, 12.3) |
| `from 192.168.16.51` | brauseri (Windowsi) IP-aadress |
| `Could not connect to ssl://mail.kaasik.local:993:` | **ühendus ei tekkinudki** – Dovecotini ei jõutud |
| `getaddrinfo … failed: Name or service not known` | **põhjus:** Ubuntu ei leia nimele IP-aadressi (nimelahenduse viga) |
| `in /usr/share/roundcube/…rcube_imap.php on line 211` | koht Roundcube'i koodis – vigade otsimisel pole oluline |

**Kõige tähtsam on rea lõpp** – pärast `Could not connect …:` või `Login failed …` tulev osa. Selle järgi vali allolevast tabelist õige lahendus:

| Rea lõpus | Mis on valesti | Kuhu vaadata |
| --- | --- | --- |
| `getaddrinfo … failed: Name or service not known` | **nimelahendus** – Ubuntu ei leia `mail.perenimi.local`-i | 12.10.3 |
| `Unknown reason`, `certificate verify failed`, `self-signed certificate` | **sert** – Ubuntu ei usalda Dovecoti serti (sageli 10.4 ajutine sert) | 12.10.4 |
| `Connection refused` | Dovecot ei kuula seda porti (ei tööta või vale port) | 12.10.5 |
| `Connection timed out` | tulemüür või vale IP | `sudo ufw status` (12.4), `getent hosts mail.perenimi.local` (12.10.3) |
| `AUTHENTICATIONFAILED` / `Authentication failed` | ühendus **töötab**, vale on kasutajanimi või parool | 12.10.6 |
| `SMTP Error … (530/535)` (kirja saatmisel) | Roundcube ei saa Postfixi pordil 587 sisse logida | 12.10.7 |

> **Kui `errors.log` on tühi või puudub**, vaata Apache'i ja Dovecoti logi:
> ```bash
> sudo tail -20 /var/log/apache2/mail.perenimi.local_error.log    # PHP vead, valed õigused
> sudo journalctl -u dovecot -n 20 --no-pager                      # kas Dovecot nägi ühendust
> sudo grep dovecot /var/log/mail.log | tail -10                  # imap-login: Login / auth failed
> ```
> Kui Dovecoti logis pole sel ajal **ühtegi** rida, ei jõudnud Roundcube Dovecotini üldse (nimi, sert, port või tulemüür). Kui seal on `auth failed`, on viga paroolis.

#### 12.10.2 Leht ei avane brauseris

Siin pole Roundcube veel mängus – viga on Windowsi ja Apache'i vahel.

**Windowsis (PowerShell):**

```powershell
Resolve-DnsName mail.perenimi.local                 # peab andma 192.168.XXX.20
Test-NetConnection mail.perenimi.local -Port 443    # TcpTestSucceeded : True
```

| Tulemus | Põhjus | Lahendus |
| --- | --- | --- |
| `Resolve-DnsName` annab vea | Windowsi DNS-server ei ole Debian (`192.168.XXX.10`) või BIND-is pole `mail` kirjet | `ipconfig /all` → *DNS Servers*; DHCP valik 6 (peatükk 4); tsoonifail (peatükk 3); siis `ipconfig /flushdns` |
| `TcpTestSucceeded : False` | Ubuntu tulemüür ei luba porti 443 või Apache ei tööta | `sudo ufw allow 80/tcp`, `sudo ufw allow 443/tcp` (12.4), `sudo systemctl status apache2` |
| Leht avanes varem, pärast mitut ebaõnnestunud sisselogimist jääb brauser ootama | fail2ban blokeeris Windowsi IP (`roundcube-auth` vangla) | `sudo fail2ban-client status roundcube-auth`, `sudo fail2ban-client set roundcube-auth unbanip <Windowsi IP>` |
| Avaneb *Apache2 Ubuntu Default Page* | `mail.perenimi.local` virtuaalhost on sisse lülitamata | `sudo a2ensite mail.perenimi.local`, `sudo apache2ctl -S`, `sudo systemctl reload apache2` (12.4) |
| Brauser: *Teie ühendus pole privaatne* | Windows ei usalda labori CA-d või sert on ajutine | peatükk 8.7 (CA Windowsi), 8.9–8.10 (Apache'i sert) |

#### 12.10.3 Nimelahenduse viga: `getaddrinfo … Name or service not known`

Roundcube ühendub aadressile `ssl://mail.perenimi.local:993`. Selleks peab **Ubuntu ise** teadma, mis IP-aadress sellel nimel on. Nime otsitakse selles järjekorras:

1. fail `/etc/hosts` (2.6, 10.2);
2. DNS-server, mis on kirjas netplanis (2.5) → Debiani BIND9 (`192.168.XXX.10`, peatükk 3).

Kui kumbki ei vasta, tuleb `Name or service not known`. Windowsi brauseris võib leht samal ajal avaneda (Windows küsib nime ise DNS-ist), seega **viga on Ubuntu enda seadistuses**.

**1. Kontrolli Ubuntus samm-sammult:**

```bash
getent hosts mail.perenimi.local          # PEAB andma: 192.168.XXX.20  mail.perenimi.local
```

Kui see on tühi, otsi põhjus:

```bash
grep mail /etc/hosts                       # kas /etc/hosts-is on rida?
resolvectl status | grep -A2 "DNS Servers" # milline DNS-server on kasutusel? peab olema 192.168.XXX.10
resolvectl query mail.perenimi.local       # kas systemd-resolved leiab nime?
dig +short mail.perenimi.local @192.168.XXX.10   # kas Debiani DNS teab nime?
ping -c1 192.168.XXX.10                    # kas Debian on üldse kättesaadav?
```

**2. Paranda vastavalt sellele, mis kontrollist välja tuli:**

| Kontrolli tulemus | Põhjus | Parandus |
| --- | --- | --- |
| `resolvectl` näitab muud DNS-serverit (nt `8.8.8.8`, `192.168.XXX.1`, ruuteri aadress) või mitte midagi | **netplanis on vale nimeserver** | parandus A |
| `dig @192.168.XXX.10` vastab, aga `resolvectl query` ütleb `No appropriate name servers` | `.local` läheb mDNS-i, mitte BIND-ile | `sudo resolvectl domain ens18 perenimi.local '~local'` (vt 2.5) või netplanis `search: [perenimi.local]` |
| `dig @192.168.XXX.10` ei vasta midagi | Debiani tsoonis pole `mail` kirjet või BIND ei laadinud tsooni | parandus B |
| `ping 192.168.XXX.10` ei vasta | võrguühendus Debianiga puudub | kontrolli mõlema masina IP-sid ja Proxmoxi vneti |

**Parandus A – nimeserver netplanis** (sama mis 2.5):

```bash
ls /etc/netplan/                           # vaata faili nime
sudo nano /etc/netplan/50-labor.yaml
```

```yaml
      nameservers:
        addresses: [192.168.XXX.10]
        search: [perenimi.local]
```

```bash
sudo netplan try                           # kinnita Enteriga
resolvectl status ens18                    # DNS Servers: 192.168.XXX.10, DNS Domain: perenimi.local
getent hosts mail.perenimi.local           # 192.168.XXX.20  mail.perenimi.local
```

> Kui Ubuntu on *cloud-init* tõmmisest, võib cloud-init netplani taaskäivitusel üle kirjutada – keela see (vt 2.5).

**Parandus B – kirje puudub Debiani DNS-is** (Debianis, peatükk 3):

```bash
grep -n mail /etc/bind/zones/db.perenimi.local     # kas "mail IN A 192.168.XXX.20" on olemas?
sudo named-checkzone perenimi.local /etc/bind/zones/db.perenimi.local
sudo rndc reload                                   # pärast muutmist – ära unusta seerianumbrit suurendada!
```

**Lisakindlus (soovitatav): `/etc/hosts` Ubuntus.** Kui rida on olemas, leiab Ubuntu oma nime ka siis, kui DNS ajutiselt ei tööta:

```bash
echo "192.168.XXX.20  mail.perenimi.local mail" | sudo tee -a /etc/hosts   # ainult siis, kui rida veel puudub!
sudo systemctl restart postfix             # muidu: "/etc/hosts and /var/spool/postfix/etc/hosts differ"
```

**3. Proovi uuesti.** Kui `getent hosts mail.perenimi.local` annab õige IP, logi Windowsis Roundcube'i uuesti sisse. Apache'it ega Roundcube'i pole vaja taaskäivitada – PHP otsib nime iga ühenduse juures uuesti. Kontrolli logi: `sudo tail -3 /var/log/roundcube/errors.log` – uut `getaddrinfo` rida ei tohi tekkida.

> **Ära „paranda“ seda nii, et kirjutad 12.3-s `imap_host` väärtuseks `localhost` või IP-aadressi.** Nimelahenduse viga kaob, aga kohe tuleb uus: sert on tehtud nimele `mail.perenimi.local`, mitte `localhost`-ile, ja TLS-kontroll ebaõnnestub (`Unknown reason`). Paranda nimelahendus, mitte Roundcube'i seadistus.

#### 12.10.4 Viga: `Unknown reason` – Dovecoti sert on isesigneeritud

See on kõige sagedasem viga, kui peatükk 8 (labori CA) on tegemata ja Ubuntus on 10.4 **ajutine sert**. Näide päris laborist:

```text
[28-Nov-2026 09:37:33 +0000]: <4j4l0f07> IMAP Error: Login failed for mari@lehtpuu.local
against mail.lehtpuu.local from 192.168.18.30. Could not connect to ssl://mail.lehtpuu.local:993:
Unknown reason in /usr/share/roundcube/program/lib/Roundcube/rcube_imap.php on line 211
```

**Mida see tähendab?** Nimelahendus töötab (`getaddrinfo` viga pole) ja Dovecot vastab pordil 993. Aga TLS-ühenduse loomisel kontrollib Roundcube (PHP) Dovecoti serti **nagu brauser**: kes on serdi allkirjastanud ja kas see allkirjastaja on Ubuntu usaldusloendis. Isesigneeritud serti pole keegi usaldusväärne allkirjastanud, seega PHP katkestab ühenduse. Põhjust PHP täpsemalt ei ütle, sellepärast `Unknown reason`. **Parool pole selles süüdi** – sisselogimiseni ei jõutudki.

**1. Kontrolli serti Ubuntus:**

```bash
openssl x509 -in /etc/ssl/certs/mail.perenimi.local.crt -noout -subject -issuer
```

```text
subject=CN = mail.perenimi.local
issuer=CN = mail.perenimi.local      <- issuer = subject: isesigneeritud!
```

Sama näitab ühenduse test – see teeb täpselt seda, mida Roundcube:

```bash
openssl s_client -connect mail.perenimi.local:993 -verify_hostname mail.perenimi.local </dev/null 2>/dev/null | grep "Verify return"
# Verify return code: 18 (self-signed certificate)
```

| `Verify return code` | Põhjus | Lahendus |
| --- | --- | --- |
| `0 (ok)` | sert on korras – viga on mujal | vaata uuesti `errors.log`-i ja tabelit 12.10.1 |
| `18 (self-signed certificate)` | ajutine sert (10.4) | **ajutine lahendus (samm 2)** või peatükk 8 |
| `20` / `21 (unable to get local issuer certificate)` | sert on CA oma, aga Ubuntu ei usalda CA-d | 8.14: CA sert kausta `/usr/local/share/ca-certificates/` ja `sudo update-ca-certificates --fresh` |
| `62 (hostname mismatch)` | serdi nimi (SAN) ei ole `mail.perenimi.local` | tee sert õige nimega uuesti (8.9) |

> **`systemctl reload postfix dovecot` ei aita.** Teenused laadivad uuesti **sama** serdi. Muuta tuleb kas serti (peatükk 8) või seda, kas Roundcube serti kontrollib (ajutine lahendus).

**2. Ajutine lahendus** – Roundcube ei kontrolli Dovecoti ja Postfixi serti:

```bash
sudo nano /etc/roundcube/config.inc.php
```

Lisa faili **päris lõppu** (pärast kõiki teisi `$config` ridu):

```php
// AJUTINE: isesigneeritud sert (peatükk 8 tegemata). Kustuta pärast peatükki 8.14!
$config['imap_conn_options'] = [
    'ssl' => [
        'verify_peer'      => false,
        'verify_peer_name' => false,
    ],
];
$config['smtp_conn_options'] = [
    'ssl' => [
        'verify_peer'      => false,
        'verify_peer_name' => false,
    ],
];
```

```bash
sudo php -l /etc/roundcube/config.inc.php                   # No syntax errors detected
grep -c "'verify_peer' " /etc/roundcube/config.inc.php      # 2
```

Muutus kehtib kohe, Apache'it pole vaja taaskäivitada. Logi Windowsis uuesti sisse kasutajaga **`mari`** või **`mari@perenimi.local`** – oma perenimega, mitte juhendi kohatäitega!

**3. Kontrolli logi:**

```bash
sudo tail -2 /var/log/roundcube/errors.log
```

- uut rida pole → sisselogimine **õnnestus**;
- `AUTHENTICATIONFAILED` → ühendus töötab, vale on parool (12.10.6);
- endiselt `Unknown reason` → read läksid vale faili või on kirjaviga: `grep -n conn_options /etc/roundcube/config.inc.php`.

Ühendus jääb krüpteerituks, aga Roundcube ei kontrolli enam, **kellega** ta räägib. Laboris, kus Roundcube ja Dovecot on samas masinas, on see talutav, tootmises mitte kunagi.

**4. Pärast peatükki 8 kustuta need read.** Kui sert on labori CA allkirjaga ja `openssl verify /etc/ssl/certs/mail.perenimi.local.crt` annab `OK`, eemalda faili lõpust kogu `AJUTINE` plokk ja kontrolli, et sisselogimine töötab ka nii. Kui pärast seda tuleb jälle `Unknown reason`, näita `openssl s_client` käsuga (samm 1), mis serdiga on veel probleem.

#### 12.10.5 Viga: `Connection refused`

Roundcube leidis serveri, aga sellel pordil keegi ei kuula.

| Logis | Põhjus | Lahendus |
| --- | --- | --- |
| `Connection refused` … `:143` | `imap_host` on endiselt paketi vaikimisi `localhost:143`, aga port 143 on Dovecotis suletud (10.7) | 12.3: `$config['imap_host'] = ['ssl://mail.perenimi.local:993'];` |
| `Connection refused` … `:993` | Dovecot ei tööta (sageli seadistusviga) | `sudo systemctl status dovecot`, `sudo journalctl -u dovecot -n 20`, `sudo doveconf -n` |
| `Connection refused` … `:587` (saatmisel) | Postfixi `submission` teenus pole `master.cf`-is sisse lülitatud | 10.6, `sudo ss -tlnp \| grep 587` |

```bash
sudo ss -tlnp | grep -E ':(993|587) '        # mõlemad peavad kuulama
```

#### 12.10.6 Vale kasutajanimi või parool (`AUTHENTICATIONFAILED`)

Ühendus Dovecotiga **töötab** – vale on ainult kasutajanimi või parool.

```bash
sudo doveadm auth test mari                 # küsib parooli: "auth succeeded" või "auth failed"
sudo grep "auth failed\|Login" /var/log/mail.log | tail -5
```

| Põhjus | Lahendus |
| --- | --- |
| parool on tegelikult vale | `sudo passwd mari` |
| sisse logiti juhendi kohatäitega, nt `mari@perenimi.local`, mitte oma domeeniga | kasuta `mari` või `mari@<sinu-perenimi>.local` |
| `username_domain` 12.3-s on vale (nt jäi `perenimi.local`) | paranda `$config['username_domain']` |
| fail2ban blokeeris Windowsi IP pärast mitut valet katset | `sudo fail2ban-client status roundcube-auth`, vajadusel `sudo fail2ban-client set roundcube-auth unbanip 192.168.XXX.50` |

#### 12.10.7 Kirja saatmine ebaõnnestub (`SMTP Error`)

Sisselogimine töötab, aga *Saada* annab vea. Roundcube annab kirja Postfixile pordil 587 (12.3 `smtp_host`) ja logib sisse sama kasutajaga.

```bash
sudo tail -5 /var/log/roundcube/errors.log
sudo grep "submission" /var/log/mail.log | tail -10
```

| Logis | Põhjus | Lahendus |
| --- | --- | --- |
| `SMTP Error (-1): Connection to server failed` / `Failed to connect socket` | sama mis IMAP-i puhul: nimi, sert või port | 12.10.3, 12.10.4 (`smtp_conn_options`), 12.10.5 |
| `SMTP Error (535): Authentication failed` | `smtp_user`/`smtp_pass` pole `%u`/`%p` või Postfixi SASL ei tööta | 12.3; 10.5: `sudo ls -l /var/spool/postfix/private/auth` |
| `SMTP Error (553) … Sender address rejected: not owned by user` | saatja aadress ei klapi sisseloginud kasutajaga | 12.3 `mail_domain`; Roundcube'i *Seaded → Identiteedid* – aadress peab olema `mari@perenimi.local` |
| `SMTP Error (552) … message size exceeds` | manus on suurem kui Postfixi `message_size_limit` | 12.5 |
| Manuse lisamisel „Faili üleslaadimine ebaõnnestus“ | PHP `upload_max_filesize` liiga väike | 12.5 |

