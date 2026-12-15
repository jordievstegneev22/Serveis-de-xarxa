# AA3 – Servidor Linux DNS BIND

**Mòdul:** MP 0227 Serveis de xarxa · 2n SMX · RA2 (UD3 – Serveis de nom DNS)

**Descripció:** Instal·lació i configuració d'un servidor DNS BIND9 a Ubuntu Server: reenviador absolut, zones directa i inversa pròpies, zona secundària, transferències de zona, reenviador condicional i comprovació des d'un client Zorin OS. Inclou la diagnosi dels errors que han anat sortint.

**Estat:** lliurada

## Índex

- [Fitxers](#fitxers)
- [Objectius](#objectius)
- [Dades del laboratori](#dades-del-laboratori)
- [Bloc 1 – Preparar Ubuntu Server](#bloc-1--preparar-ubuntu-server)
  - [1.1 Adaptador de xarxa en mode pont](#11-adaptador-de-xarxa-en-mode-pont)
  - [1.2 Nom de la màquina](#12-nom-de-la-màquina)
  - [1.3 Interfícies de xarxa](#13-interfícies-de-xarxa)
  - [1.4 IP estàtica amb Netplan](#14-ip-estàtica-amb-netplan)
  - [1.5 Comprovar adreces, rutes i connectivitat](#15-comprovar-adreces-rutes-i-connectivitat)
- [Bloc 2 – Instal·lar BIND9 i reenviador absolut](#bloc-2--installar-bind9-i-reenviador-absolut)
  - [2.1 Actualitzar repositoris](#21-actualitzar-repositoris)
  - [2.2 Instal·lar BIND9](#22-installar-bind9)
  - [2.3 Estat del servei](#23-estat-del-servei)
  - [2.4 Configurar el reenviador absolut](#24-configurar-el-reenviador-absolut)
  - [2.5 Validar la configuració i reiniciar](#25-validar-la-configuració-i-reiniciar)
  - [2.6 Provar la resolució externa](#26-provar-la-resolució-externa)
  - [2.7 El servidor fa servir el seu propi DNS](#27-el-servidor-fa-servir-el-seu-propi-dns)
  - [2.8 Fitxer `named.conf.options` final](#28-fitxer-namedconfoptions-final)
- [Bloc 3 – Zones directa i inversa](#bloc-3--zones-directa-i-inversa)
  - [3.1 Carpeta de zones](#31-carpeta-de-zones)
  - [3.2 Declarar les zones](#32-declarar-les-zones)
  - [3.3 Zona directa](#33-zona-directa)
  - [3.4 Zona inversa](#34-zona-inversa)
  - [3.5 Validar configuració i zones](#35-validar-configuració-i-zones)
  - [3.6 Proves de resolució](#36-proves-de-resolució)
  - [3.7 Recarregar sense reiniciar](#37-recarregar-sense-reiniciar)
- [Bloc 4 – Zona secundària i transferències](#bloc-4--zona-secundària-i-transferències)
  - [4.1 La meva zona és autoritativa](#41-la-meva-zona-és-autoritativa)
  - [4.2 Zona secundària `waytoit.test`](#42-zona-secundària-waytoittest)
  - [4.3 Comprovar el secundari del company](#43-comprovar-el-secundari-del-company)
- [Bloc 5 – Reenviador condicional (`escolapia.cat`)](#bloc-5--reenviador-condicional-escolapiacat)
  - [5.1 Primera prova (11/12) – SERVFAIL](#51-primera-prova-1112--servfail)
  - [5.2 Segona prova (14/12) – amb el reenviador 81.88.63.48](#52-segona-prova-1412--amb-el-reenviador-81886348)
- [Bloc 6 – Client Zorin](#bloc-6--client-zorin)
  - [6.1 Configurar la xarxa amb `nmtui`](#61-configurar-la-xarxa-amb-nmtui)
  - [6.2 Comprovacions de xarxa](#62-comprovacions-de-xarxa)
  - [6.3 Eines DNS al client](#63-eines-dns-al-client)
  - [6.4 Consultes des del client](#64-consultes-des-del-client)
- [Bloc 7 – Diagnosi d'errors](#bloc-7--diagnosi-derrors)
  - [E01 – Hostname mal escrit (`snl`)](#e01--hostname-mal-escrit-snl)
  - [E02 – Caràcter `ç` al principi del Netplan](#e02--caràcter-ç-al-principi-del-netplan)
  - [E03 – `SERVFAIL` en consultar google.com](#e03--servfail-en-consultar-googlecom)
  - [E04 – `unknown option 'dnsses-validation'`](#e04--unknown-option-dnsses-validation)
  - [E05–E08 – `waytoit.test` no es descarrega](#e05e08--waytoittest-no-es-descarrega)
  - [E09–E10 – El Zorin no té IP](#e09e10--el-zorin-no-té-ip)
- [Estat final i incidències pendents](#estat-final-i-incidències-pendents)
- [Fonts](#fonts)
- [Declaració d'ús d'IA](#declaració-dús-dia)

## Fitxers

- [`img/`](img/) – 59 captures organitzades per blocs (`1_ubuntu` … `7_errors`).

## Objectius

- Preparar un Ubuntu Server amb IP fixa i nom de màquina (FQDN) correcte.
- Instal·lar BIND9 i configurar-lo com a servidor cau amb reenviador absolut.
- Crear la zona directa `serveis10.test` i la zona inversa `2.168.192.in-addr.arpa`.
- Fer de servidor secundari d'una zona d'un altre servidor (`waytoit.test`) i permetre la transferència de la meva zona a un company.
- Configurar un reenviador condicional per al domini `escolapia.cat`.
- Comprovar el servei des d'un client Zorin OS.
- Diagnosticar i documentar els errors trobats.

## Dades del laboratori

| Element | Valor |
| --- | --- |
| Xarxa | 192.168.2.0/24 (2n A) |
| Porta d'enllaç | 192.168.2.254 |
| Servidor (hostname) | `nsl` |
| FQDN | `nsl.serveis10.test` |
| IP del servidor | 192.168.2.10 (`enp0s3`, adaptador pont) |
| Segona targeta | `enp0s8` per DHCP |
| Domini | `serveis10.test` |
| Zona inversa | `2.168.192.in-addr.arpa` |
| Serial | 2026121101 |
| Registres | `nsl` → 192.168.2.10 · `gw` → 192.168.2.254 · `client` → 192.168.2.210 · `server` CNAME `nsl` |
| Client Zorin | 192.168.2.210/24, DNS 192.168.2.10 |
| Secundari del company (`allow-transfer`) | 192.168.2.22 |
| Primari de `waytoit.test` | 192.168.2.254 |
| Reenviador absolut | 8.8.8.8 (amb `dnssec-validation no;`) |
| Reenviador condicional `escolapia.cat` | 81.88.57.102 (la del PDF, no responia) → 81.88.63.48 (funciona) |

---

## Bloc 1 – Preparar Ubuntu Server

Un servidor DNS ha de tenir sempre la **mateixa IP**, perquè els clients el configuren com a servidor de noms. Per això s'assigna una IP estàtica amb Netplan en lloc de fer servir DHCP. També cal un **nom complet (FQDN)**, `nsl.serveis10.test`, que és el nom amb què el servidor apareixerà a la seva pròpia zona. L'adaptador pont permet que la VM estigui a la mateixa xarxa que la resta d'equips del laboratori.

### 1.1 Adaptador de xarxa en mode pont

A VirtualBox, a la configuració de la màquina → **Xarxa** → **Adaptador 1** → *Attached to*: **Adaptador pont**.

![VirtualBox adaptador pont](img/1_ubuntu/01_virtualbox_ubuntu_adaptador_pont.png)

La màquina "ubuntu server dns" (Ubuntu 25.04) té l'adaptador 1 connectat com a adaptador pont sobre la targeta Intel I219-LM de l'amfitrió.

### 1.2 Nom de la màquina

```bash
sudo hostnamectl set-hostname nsl
sudo nano /etc/hosts      # 127.0.1.1  nsl.serveis10.test  nsl
hostname
hostname -f
```

![hostname i hostname -f](img/1_ubuntu/02_hostname_i_hostname_-f.png)

`hostname` retorna `nsl` i `hostname -f` retorna l'FQDN `nsl.serveis10.test`.

### 1.3 Interfícies de xarxa

```bash
ip -br link
```

![ip -br link](img/1_ubuntu/03_ip_-br_link.png)

En aquest moment només hi ha `lo` i `enp0s3`, que està en estat `UP`.

### 1.4 IP estàtica amb Netplan

```bash
sudo nano /etc/netplan/00-installer-config.yaml
sudo netplan apply
```

```yaml
network:
  version: 2
  ethernets:
    enp0s3:
      dhcp4: false
      addresses:
        - 192.168.2.10/24
      routes:
        - to: default
          via: 192.168.2.254
      nameservers:
        addresses:
          - 8.8.8.8
          - 8.8.4.4
    enp0s8:
      dhcp4: true
```

![netplan IP estàtica](img/1_ubuntu/04_netplan_ip_estatica.png)

Fitxer de Netplan inicial: `enp0s3` amb IP fixa 192.168.2.10/24, porta d'enllaç 192.168.2.254 i DNS de Google; `enp0s8` per DHCP. (Més endavant el DNS es canvia pel servidor propi, vegeu el pas 2.7.)

### 1.5 Comprovar adreces, rutes i connectivitat

```bash
ip -br address
```

![ip -br address](img/1_ubuntu/05_ip_-br_address.png)

`enp0s3` té 192.168.2.10/24 i `enp0s8` ha rebut 192.168.56.108/24 per DHCP.

```bash
ip route
```

![ip route](img/1_ubuntu/06_ip_route.png)

La ruta per defecte surt per `enp0s3` cap a 192.168.2.254; hi ha també les rutes de les xarxes 192.168.2.0/24 i 192.168.56.0/24.

```bash
ping -c 2 8.8.8.8
```

![ping 8.8.8.8](img/1_ubuntu/07_ping_8.8.8.8.png)

El servidor arriba a Internet: 2 paquets enviats, 2 rebuts, 0 % de pèrdua.

---

## Bloc 2 – Instal·lar BIND9 i reenviador absolut

BIND9 és el servidor DNS més utilitzat a Linux. En aquesta pràctica fa dues feines:

- **Servidor cau (recursiu):** quan un client pregunta per un domini que el servidor no coneix (per exemple `google.com`), el servidor el busca i guarda la resposta un temps.
- **Reenviador absolut:** en lloc de buscar-ho ell mateix des dels servidors arrel, envia totes aquestes consultes a un altre DNS (8.8.8.8).

L'**ACL `xarxa_local`** limita qui pot fer consultes i recursió: només el mateix servidor i la xarxa 192.168.2.0/24. Així el servidor no queda obert a qualsevol equip. `allow-transfer { none; }` impedeix que ningú copiï les zones, tret que s'autoritzi a cada zona.

### 2.1 Actualitzar repositoris

```bash
sudo apt update
```

![apt update](img/2_bind/08_apt_update.png)

Es descarreguen els índexs dels repositoris d'Ubuntu i s'informa que hi ha 218 paquets actualitzables.

### 2.2 Instal·lar BIND9

```bash
sudo apt install bind9 bind9-utils dnsutils
```

![apt install bind9](img/2_bind/09_apt_install_bind9.png)

`bind9`, `bind9-utils` i `bind9-dnsutils` ja estan a la versió més recent (1:9.20.24-1ubuntu0.5); `dnsutils` es resol com a `bind9-dnsutils`.

### 2.3 Estat del servei

```bash
sudo systemctl status bind9
```

![systemctl status bind9](img/2_bind/10_systemctl_status_bind9.png)

El servei `named.service` està `active (running)` i `enabled`. Al registre es veu que escolta al port 53 de 192.168.2.10 (`enp0s3`) i de 192.168.56.108 (`enp0s8`).

### 2.4 Configurar el reenviador absolut

```bash
sudo nano /etc/bind/named.conf.options
```

```conf
acl "xarxa_local" {
    127.0.0.0/8;
    192.168.2.0/24;
};

options {
    directory "/var/cache/bind";

    recursion yes;
    allow-query { xarxa_local; };
    allow-recursion { xarxa_local; };
    allow-transfer { none; };
    listen-on { 127.0.0.1; 192.168.2.10; };

    forwarders {
        8.8.8.8;
    };
    dnssec-validation no;
};
```

No s'ha posat `forward only;`: el professor va confirmar que aquesta configuració és vàlida per a la pràctica.

### 2.5 Validar la configuració i reiniciar

```bash
sudo named-checkconf
```

![named-checkconf](img/2_bind/11_named-checkconf.png)

`named-checkconf` no mostra cap missatge: la sintaxi és correcta.

```bash
sudo systemctl restart bind9
```

![restart bind9](img/2_bind/12_restart_bind9.png)

El servei es reinicia sense errors.

### 2.6 Provar la resolució externa

```bash
dig @127.0.0.1 google.com A
```

![dig google NOERROR](img/2_bind/13_dig_google_noerror.png)

El BIND respon `NOERROR` amb `google.com` → CNAME `forcesafesearch.google.com` → 216.239.38.120. La xarxa del centre força el SafeSearch de Google (vegeu l'error [E03](#e03--servfail-en-consultar-googlecom)).

### 2.7 El servidor fa servir el seu propi DNS

A Netplan es canvia el DNS d'`enp0s3` per 192.168.2.10:

```yaml
      nameservers:
        addresses:
          - 192.168.2.10
```

```bash
sudo netplan apply
```

![netplan DNS propi](img/2_bind/13b_netplan_dns_propi_192.168.2.10.png)

El fitxer de Netplan final: `enp0s3` amb 192.168.2.10/24, porta d'enllaç 192.168.2.254 i com a servidor DNS ell mateix (192.168.2.10).

### 2.8 Fitxer `named.conf.options` final

```bash
cat /etc/bind/named.conf.options
```

![named.conf.options final](img/2_bind/13c_cat_named.conf.options_final.png)

Configuració final: ACL `xarxa_local` (127.0.0.0/8 i 192.168.2.0/24), recursió només per a la xarxa local, transferències prohibides per defecte, escolta a 127.0.0.1 i 192.168.2.10, reenviador 8.8.8.8 i `dnssec-validation no`.

---

## Bloc 3 – Zones directa i inversa

Una **zona** és la part de l'espai de noms de la qual el servidor és responsable (és **autoritatiu**).

- **Zona directa** (`serveis10.test`): tradueix noms a IP (registres `A`).
- **Zona inversa** (`2.168.192.in-addr.arpa`): tradueix IP a noms (registres `PTR`). El nom es forma invertint els tres primers octets de la xarxa.

Registres utilitzats:

- **SOA:** dades de la zona: servidor primari, correu de l'administrador (`admin.serveis10.test.`) i temporitzadors. El **serial** s'ha d'incrementar cada vegada que es modifica la zona, perquè els secundaris sàpiguen que hi ha canvis.
- **NS:** indica quin servidor és autoritatiu per a la zona.
- **A:** nom → IP.
- **CNAME:** àlies (`server` és un altre nom de `nsl`).
- **PTR:** IP → nom.

El **punt final** als noms (`nsl.serveis10.test.`) indica que és un nom complet; sense punt, BIND hi afegiria el nom de la zona.

Als `dig`, el flag **`aa`** (*authoritative answer*) demostra que la resposta ve del servidor que té la zona, i no de la memòria cau.

### 3.1 Carpeta de zones

```bash
sudo mkdir -p /etc/bind/zones
```

![mkdir zones](img/3_zones/14_mkdir_zones.png)

Es crea la carpeta `/etc/bind/zones` on es guarden els fitxers de zona.

### 3.2 Declarar les zones

A `/etc/bind/named.conf.local`:

```conf
zone "serveis10.test" {
    type primary;
    file "/etc/bind/zones/db.serveis10.test";
    allow-transfer { 192.168.2.22; };
    notify yes;
};

zone "2.168.192.in-addr.arpa" {
    type primary;
    file "/etc/bind/zones/db.192.168.2";
    allow-transfer { 192.168.2.22; };
    notify yes;
};
```

### 3.3 Zona directa

```bash
sudo nano /etc/bind/zones/db.serveis10.test
cat /etc/bind/zones/db.serveis10.test
```

![zona directa](img/3_zones/15_cat_zona_directa.png)

Registre SOA amb serial 2026121101, NS `nsl.serveis10.test.` i els registres `nsl`, `gw` i `client` (A) i `server` (CNAME cap a `nsl`).

### 3.4 Zona inversa

```bash
sudo nano /etc/bind/zones/db.192.168.2
cat /etc/bind/zones/db.192.168.2
```

![zona inversa](img/3_zones/16_cat_zona_inversa.png)

Mateix SOA i NS, i els registres PTR: 10 → `nsl`, 254 → `gw` i 210 → `client`.

### 3.5 Validar configuració i zones

```bash
sudo named-checkconf
sudo named-checkzone serveis10.test /etc/bind/zones/db.serveis10.test
sudo named-checkzone 2.168.192.in-addr.arpa /etc/bind/zones/db.192.168.2
```

![named-checkconf i checkzone](img/3_zones/17_named-checkconf_i_checkzone_ok.png)

Les dues zones es carreguen amb el serial 2026121101 i `named-checkzone` respon `OK`.

### 3.6 Proves de resolució

```bash
sudo systemctl restart bind9
dig @192.168.2.10 nsl.serveis10.test A
```

![dig nsl](img/3_zones/18_dig_nsl.png)

`NOERROR` amb el flag `aa` (resposta autoritativa): `nsl.serveis10.test` → 192.168.2.10.

```bash
dig @192.168.2.10 server.serveis10.test A
```

![dig server CNAME](img/3_zones/19_dig_server_cname.png)

`server.serveis10.test` és un CNAME de `nsl.serveis10.test`, que resol a 192.168.2.10.

```bash
dig @192.168.2.10 gw.serveis10.test A
```

![dig gw](img/3_zones/20_dig_gw.png)

`gw.serveis10.test` → 192.168.2.254, resposta autoritativa.

```bash
dig @192.168.2.10 -x 192.168.2.10
```

![dig inversa](img/3_zones/21_dig_inversa.png)

La consulta inversa de 192.168.2.10 retorna el PTR `nsl.serveis10.test.` amb el flag `aa`.

### 3.7 Recarregar sense reiniciar

```bash
sudo named-checkconf -z && sudo rndc reload
```

![named-checkconf -z i rndc reload](img/3_zones/22_named-checkconf_-z_i_rndc_reload.png)

`named-checkconf -z` carrega les dues zones (serial 2026121101) i `rndc reload` respon `server reload successful`.

---

## Bloc 4 – Zona secundària i transferències

Una **zona secundària** és una còpia de només lectura d'una zona que es manté a un altre servidor (el **primari**). Serveix per tenir redundància: si el primari cau, el secundari continua responent.

- El primari ha d'autoritzar el secundari amb **`allow-transfer`**. Si no, la còpia es rebutja.
- **`notify yes`** avisa els secundaris quan la zona canvia.
- La còpia es fa amb una **transferència de zona (AXFR)**, pel port 53 TCP.
- El secundari compara el **serial**: si el del primari és més alt, torna a descarregar la zona.

L'opció **`+norecurse`** del `dig` obliga el servidor a respondre només amb el que té ell mateix. Si respon amb `aa` i el mateix serial, vol dir que té una còpia de la zona.

| Zona | Primari | Secundari |
| --- | --- | --- |
| `serveis10.test` | El meu servidor (192.168.2.10) | Servidor del company (192.168.2.22) |
| `waytoit.test` | Servidor del professor (192.168.2.254) | El meu servidor (192.168.2.10) |

### 4.1 La meva zona és autoritativa

```bash
dig @192.168.2.10 serveis10.test SOA +norecurse
```

![dig SOA norecurse servidor propi](img/4_secundaria/23_dig_soa_norecurse_servidor_propi.png)

Sense recursió, el meu servidor respon el SOA amb el flag `aa` i el serial 2026121101, amb `nsl.serveis10.test` com a NS. Aquesta zona té `allow-transfer { 192.168.2.22; };` perquè el company en pugui fer de secundari.

### 4.2 Zona secundària `waytoit.test`

A `/etc/bind/named.conf.local`:

```conf
zone "waytoit.test" {
    type secondary;
    file "/var/cache/bind/db.waytoit.test";
    primaries { 192.168.2.254; };
};
```

```bash
sudo named-checkconf
sudo systemctl restart bind9
sudo rndc refresh waytoit.test
sudo journalctl -u named -n 50 --no-pager
```

![rndc refresh waytoit i log](img/4_secundaria/24_rndc_refresh_waytoit_i_log.png)

`rndc refresh` respon `zone refresh queued`. Al registre es veu que BIND carrega les meves dues zones (serial 2026121101) i escolta a 192.168.2.10#53.

```bash
ls -l /var/cache/bind/
```

![ls /var/cache/bind](img/4_secundaria/25_ls_var_cache_bind_sense_waytoit.png)

A `/var/cache/bind/` només hi ha `managed-keys.bind` i el seu `.jnl`: el fitxer `db.waytoit.test` no s'ha creat, la zona no s'ha descarregat (vegeu [E05–E08](#e05e08--waytoittest-no-es-descarrega)).

### 4.3 Comprovar el secundari del company

```bash
dig @192.168.2.22 serveis10.test SOA +norecurse
```

![dig SOA secundari company](img/4_secundaria/26_dig_soa_secundari_company_sense_aa.png)

El primer intent dona `host unreachable`; després el servidor 192.168.2.22 respon `NOERROR` però **sense `aa`**, amb `ANSWER: 0` i una referència als servidors arrel (`ROOT-SERVERS.NET`).

```bash
dig @192.168.2.22 serveis10.test NS +norecurse
```

![dig NS secundari company](img/4_secundaria/27_dig_ns_secundari_company_sense_aa.png)

Amb el registre NS passa el mateix: sense `aa`, `ANSWER: 0` i 13 servidors arrel a `AUTHORITY`. El servidor del company no té carregada la zona `serveis10.test`.

---

## Bloc 5 – Reenviador condicional (`escolapia.cat`)

Un **reenviador condicional** només s'aplica a un domini concret. Les consultes de `escolapia.cat` no van a 8.8.8.8 (el reenviador absolut), sinó directament al servidor DNS indicat. És útil, per exemple, per resoldre dominis interns d'una altra organització. Es configura com una zona de tipus **`forward`**.

A `/etc/bind/named.conf.local` (primer amb la IP del PDF, 81.88.57.102, i després amb 81.88.63.48):

```conf
zone "escolapia.cat" {
    type forward;
    forward only;
    forwarders { 81.88.63.48; };
};
```

```bash
sudo named-checkconf
```

![named-checkconf](img/5_escolapia/28_named-checkconf.png)

La configuració és correcta (no surt cap missatge).

```bash
sudo systemctl restart bind9
```

![restart bind9](img/5_escolapia/29_restart_bind9.png)

El servei es reinicia sense errors.

### 5.1 Primera prova (11/12) – SERVFAIL

```bash
nslookup
> server 192.168.2.10
> set type=NS
> escolapia.cat
```

![nslookup escolapia SERVFAIL](img/5_escolapia/30_nslookup_escolapia_servfail_11-12.png)

`nslookup` dona `timed out` i després `SERVFAIL` de 192.168.2.10.

```bash
dig @192.168.2.10 escolapia.cat NS
```

![dig escolapia SERVFAIL](img/5_escolapia/30b_dig_escolapia_servfail_11-12.png)

`dig` també dona `SERVFAIL`, amb `EDE: 22 (No Reachable Authority)` i un temps de consulta de 4994 ms.

```bash
dig @81.88.57.102 escolapia.cat NS
dig @8.8.8.8 escolapia.cat NS
```

![dig 81.88.57.102 timeout i dig 8.8.8.8](img/5_escolapia/31_dig_81.88.57.102_timeout_i_dig_8.8.8.8.png)

El servidor 81.88.57.102 no respon (`timed out`, `no servers could be reached`), mentre que 8.8.8.8 retorna `NOERROR` amb els NS `dns1.nominalia.com` i `dns2.nominalia.com`. El problema és el reenviador del PDF, no el meu servidor.

### 5.2 Segona prova (14/12) – amb el reenviador 81.88.63.48

```bash
dig @192.168.2.10 escolapia.cat NS
```

![dig escolapia NOERROR](img/5_escolapia/32_dig_escolapia_noerror_14-12.png)

Ara el meu servidor respon `NOERROR` amb `dns1.nominalia.com` i `dns2.nominalia.com`.

```bash
nslookup
> server 192.168.2.10
> set type=NS
> escolapia.cat
```

![nslookup escolapia OK](img/5_escolapia/33_nslookup_escolapia_ok_14-12.png)

`nslookup` dona una resposta no autoritativa amb els mateixos dos servidors de noms.

---

## Bloc 6 – Client Zorin

L'objectiu és comprovar que **un altre equip de la xarxa** pot fer servir el servidor. Per això el client té com a DNS la IP del servidor (192.168.2.10) i es fan les mateixes proves que al servidor: un nom propi, una consulta inversa, un domini extern (reenviador absolut) i `escolapia.cat` (reenviador condicional).

### 6.1 Configurar la xarxa amb `nmtui`

```bash
sudo nmtui
```

![nmtui menú](img/6_zorin/34_nmtui_menu.png)

Menú principal de NetworkManager TUI al Zorin.

![nmtui editar connexió](img/6_zorin/35_nmtui_editar_connexio.png)

A *Modificar una conexión* es tria "Conexión cableada 1" → *Editar*.

![nmtui IP gateway DNS](img/6_zorin/36_nmtui_ip_gateway_dns.png)

La connexió, lligada al dispositiu `enp0s3`, queda en manual amb IP 192.168.2.210/24, porta d'enllaç 192.168.2.254 i DNS 192.168.2.10.

![nmtui activar connexió](img/6_zorin/37_nmtui_activar_connexio.png)

A *Activar una conexión* es torna a activar "Conexión cableada 1" per aplicar els canvis.

### 6.2 Comprovacions de xarxa

```bash
ip address
```

![ip address Zorin](img/6_zorin/38_ip_address_zorin.png)

`enp0s3` té 192.168.2.210/24; `enp0s8` té 10.0.3.15/24 per DHCP.

```bash
resolvectl status
```

![resolvectl status Zorin](img/6_zorin/39_resolvectl_status_zorin.png)

L'enllaç `enp0s3` fa servir 192.168.2.10 com a servidor DNS. `enp0s8` té els DNS que li dona el seu DHCP.

```bash
ping -c 2 192.168.2.10
```

![ping al servidor](img/6_zorin/40_ping_al_servidor.png)

El client arriba al servidor: 2 paquets enviats, 2 rebuts.

### 6.3 Eines DNS al client

```bash
dig -v
sudo apt install dnsutils
```

![dig -v](img/6_zorin/41_dig_-v.png)

El Zorin ja té `dig` (DiG 9.18.39-0ubuntu0.24.04.9).

![apt install dnsutils](img/6_zorin/42_apt_install_dnsutils.png)

S'instal·la el paquet `dnsutils` (1:9.18.39-0ubuntu0.24.04.9).

### 6.4 Consultes des del client

```bash
dig @192.168.2.10 nsl.serveis10.test A
```

![dig nsl des del client](img/6_zorin/43_dig_nsl_des_del_client.png)

Des del client, `nsl.serveis10.test` → 192.168.2.10 amb el flag `aa`.

```bash
dig @192.168.2.10 -x 192.168.2.10
```

![dig inversa des del client](img/6_zorin/44_dig_inversa_des_del_client.png)

La resolució inversa també funciona des del client: PTR `nsl.serveis10.test.`

```bash
dig @192.168.2.10 google.com A
```

![dig google des del client](img/6_zorin/45_dig_google_des_del_client.png)

Les consultes externes passen pel reenviador: `google.com` → `forcesafesearch.google.com` → 216.239.38.120, `NOERROR`.

```bash
dig @192.168.2.10 escolapia.cat NS
```

![dig escolapia des del client](img/6_zorin/46_dig_escolapia_des_del_client.png)

El reenviador condicional funciona des del client: `NOERROR` amb `dns1.nominalia.com` i `dns2.nominalia.com`.

---

## Bloc 7 – Diagnosi d'errors

Per diagnosticar s'ha seguit sempre el mateix mètode: **primer comprovar la sintaxi** (`named-checkconf`, `named-checkzone`), **després el servei** (`systemctl status`, `journalctl`) i **finalment la xarxa** (`ping`, `ip route`, `dig` directe a un altre servidor). Així es pot saber si el problema és de la configuració pròpia o d'un equip extern.

Significat de les respostes de `dig`:

- **NOERROR:** tot correcte.
- **NXDOMAIN:** el nom no existeix a la zona.
- **SERVFAIL:** el servidor no ha pogut obtenir la resposta.
- **REFUSED:** el servidor no permet la consulta (ACL).
- **connection refused:** al port 53 d'aquell equip no hi ha cap servei DNS escoltant.

### E01 – Hostname mal escrit (`snl`)

![hostname snl](img/7_errors/e01_hostname_mal_escrit_snl.png)

`hostname` i `hostname -f` retornen `snl` en lloc de `nsl`, i no hi ha FQDN.

| Problema | Comprovació | Causa | Solució |
| --- | --- | --- | --- |
| El nom de la màquina és `snl` i `hostname -f` no dona l'FQDN. | `hostname` i `hostname -f` | Error tipogràfic en posar el nom. | `sudo hostnamectl set-hostname nsl` i corregir `/etc/hosts` amb `127.0.1.1 nsl.serveis10.test nsl`. |

### E02 – Caràcter `ç` al principi del Netplan

![netplan amb ç](img/7_errors/e02_netplan_amb_caracter_c_trencada.png)

La primera línia del fitxer és `çnetwork:` en lloc de `network:`.

| Problema | Comprovació | Causa | Solució |
| --- | --- | --- | --- |
| El fitxer de Netplan no és un YAML vàlid. | `sudo cat /etc/netplan/00-installer-config.yaml` | S'havia escrit una `ç` sense voler davant de `network:`. | Esborrar el caràcter amb `nano` i fer `sudo netplan apply`. |

### E03 – `SERVFAIL` en consultar google.com

```bash
dig @127.0.0.1 google.com A
ping -c 2 8.8.8.8
dig @8.8.8.8 google.com A
```

![SERVFAIL google i diagnosi](img/7_errors/e03_servfail_google_i_diagnosi.png)

El BIND dona `SERVFAIL`, però el `ping` a 8.8.8.8 funciona i `dig @8.8.8.8` retorna `NOERROR` amb `google.com` → CNAME `forcesafesearch.google.com`.

| Problema | Comprovació | Causa | Solució |
| --- | --- | --- | --- |
| El BIND respon `SERVFAIL` per a google.com. | `ping 8.8.8.8` i `dig @8.8.8.8` funcionen: la xarxa i el reenviador van bé. | La xarxa del centre retorna `forcesafesearch` per a Google i la validació DNSSEC del BIND rebutja aquesta resposta. | Posar `dnssec-validation no;` a `named.conf.options` i reiniciar BIND. |

### E04 – `unknown option 'dnsses-validation'`

![error dnsses-validation](img/7_errors/e04_error_dnsses-validation.png)

`named-checkconf` dona `named.conf.options:19: unknown option 'dnsses-validation'`; el servei no arrenca i `dig @127.0.0.1` dona `connection refused`.

| Problema | Comprovació | Causa | Solució |
| --- | --- | --- | --- |
| BIND no s'inicia després d'editar les opcions. | `sudo named-checkconf` indica la línia 19. | Error tipogràfic: `dnsses-validation`. | Corregir-ho a `dnssec-validation no;`, tornar a passar `named-checkconf` i reiniciar. |

### E05–E08 – `waytoit.test` no es descarrega

```bash
grep -A4 waytoit /etc/bind/named.conf.local
sudo journalctl -u named --no-pager | grep -i waytoit
dig @192.168.2.254 waytoit.test SOA
dig @192.168.2.254 waytoit.test AXFR
```

![waytoit connection refused](img/7_errors/e05_waytoit_connection_refused.png)

La zona està ben declarada com a secundària amb primari 192.168.2.254. El log diu `refresh: failure trying primary 192.168.2.254#53 ... connection refused` i tant el SOA com l'AXFR donen `connection refused`.

```bash
sudo journalctl -u named -n 20 --no-pager | grep -i waytoit
```

![waytoit log connection refused](img/7_errors/e06_waytoit_log_connection_refused.png)

Després d'un altre reinici, el registre continua mostrant el mateix error en cada intent de refresc.

```bash
ip -br address
ip route
ip route get 192.168.2.254
ping -c 2 192.168.2.254
dig +tcp @192.168.2.254 waytoit.test SOA
dig @192.168.2.254 waytoit.test SOA
```

![waytoit ruta ping i dig tcp](img/7_errors/e07_waytoit_ruta_ping_i_dig_tcp.png)

La ruta cap a 192.168.2.254 surt per `enp0s3` amb origen 192.168.2.10 i el `ping` respon, però el port 53 rebutja la connexió tant per TCP com per UDP.

![IP 192.168.2.10 sense conflicte](img/7_errors/e08_ip_192.168.2.10_sense_conflicte.png)

Ping a 192.168.2.10 des de l'amfitrió Windows amb l'Ubuntu apagat: `Request timed out`. **Aquesta prova no és concloent**, perquè després vaig comprovar que l'amfitrió no arriba a la xarxa 192.168.2.0/24 (tampoc respon el client 192.168.2.210). El que sí descarta un problema propi és que el `ping` a 192.168.2.254 respon i la ruta surt per `enp0s3`.

| Problema | Comprovació | Causa | Solució |
| --- | --- | --- | --- |
| La zona `waytoit.test` no es transfereix i no es crea `db.waytoit.test`. | Log de `named`, `dig` UDP i TCP al port 53 de 192.168.2.254 (`connection refused`), `ip route get` (surt per `enp0s3`), `ping` (respon) i un intent (no concloent) de descartar IP duplicada. | La configuració pròpia és correcta; el servidor primari 192.168.2.254 no accepta connexions DNS al port 53. | Pendent del professor (servidor primari). |

### E09–E10 – El Zorin no té IP

```bash
ip address
nmcli connection show
```

![Zorin sense IP](img/7_errors/e09_zorin_sense_ip.png)

`enp0s3` està `UP` però no té cap adreça IPv4.

![Zorin connexió sense dispositiu](img/7_errors/e10_zorin_connexio_sense_dispositiu.png)

`nmcli connection show` mostra "Conexión cableada 1" sense dispositiu assignat (`DEVICE --`).

| Problema | Comprovació | Causa | Solució |
| --- | --- | --- | --- |
| El client no té IP a `enp0s3`. | `ip address` i `nmcli connection show` | La VM no estava en adaptador pont i la connexió no estava assignada a `enp0s3`. | Posar l'adaptador en mode pont a VirtualBox i assignar la connexió: `sudo nmcli connection modify "Conexión cableada 1" connection.interface-name enp0s3` i `sudo nmcli connection up "Conexión cableada 1"`. |

---

## Estat final i incidències pendents

| Element | Estat |
| --- | --- |
| Servidor Ubuntu (`nsl.serveis10.test`, 192.168.2.10) | Funciona |
| BIND9 amb reenviador absolut 8.8.8.8 | Funciona |
| Zona directa `serveis10.test` i inversa `2.168.192.in-addr.arpa` | Funcionen (respostes `aa`) |
| Client Zorin (192.168.2.210) | Resol noms locals, inversos i externs |
| Transferència de la meva zona al company | Pendent |
| Zona secundària `waytoit.test` | Pendent |
| Reenviador condicional `escolapia.cat` | Funciona amb 81.88.63.48 |

- **Transferència de la meva zona:** tinc `allow-transfer { 192.168.2.22; };` i el meu servidor respon amb `aa` i serial 2026121101. En canvi, `dig @192.168.2.22 serveis10.test SOA +norecurse` respon sense `aa`, amb `ANSWER: 0` i una referència als servidors arrel: al servidor del company no està declarada la zona secundària.
- **waytoit.test:** pendent del servidor del professor (192.168.2.254 rebutja les connexions al port 53).
- **escolapia.cat:** l'11/12 donava `SERVFAIL` perquè 81.88.57.102 no responia (`timed out`). Amb el reenviador 81.88.63.48 retorna `NOERROR` amb `dns1.nominalia.com` i `dns2.nominalia.com`.

## Fonts

- PDF *UD3.AA3 Servidor Linux DNS BIND* (Carlos Alonso Martínez).
- BIND 9 Administrator Reference Manual: <https://bind9.readthedocs.io/>
- Ubuntu Server docs – DNS: <https://ubuntu.com/server/docs/how-to/networking/install-dns/>
- Repositori del professor: <https://github.com/martizamoramerino/0227_ServeisEnXarxa>

## Declaració d'ús d'IA

He utilitzat Claude per organitzar la guia de comandes, diagnosticar errors a partir de les meves captures i redactar aquesta memòria. Totes les configuracions i proves les he fet jo a les màquines del laboratori i les captures són pròpies.
