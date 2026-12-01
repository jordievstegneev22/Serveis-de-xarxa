# Instal·lació i configuració d'Ubuntu Server 24.04 LTS

**Descripció:** Creació d'una màquina virtual a VirtualBox, instal·lació d'Ubuntu Server 24.04 LTS pas a pas, actualització del sistema, canvi del nom de la màquina i comprovacions finals des del terminal.

**Estat:** lliurada

## Fitxers

- [`Ubuntu_Server_24_04_Activitat_3.pdf`](Ubuntu_Server_24_04_Activitat_3.pdf) – document de l'activitat lliurat.
- [`Imatges/`](Imatges/) – 18 captures de pantalla del procés (`01_...` a `18_...`).

---

## 1. Objectiu

Instal·lar i configurar una màquina virtual amb Ubuntu Server 24.04 LTS seguint la guia de classe: preparar la màquina virtual, instal·lar el sistema operatiu i configurar el teclat, la xarxa, el sistema de fitxers, l'usuari, el servei SSH, les actualitzacions i el nom de la màquina. Al final es fan comprovacions per verificar que el servidor funciona correctament.

La pràctica serveix per recuperar coneixements de virtualització, Linux, el terminal, els permisos, la configuració de xarxa i l'administració bàsica d'un servidor.

---

## 2. Creació de la màquina virtual

### Captura 1 – Configuració de la màquina virtual

![Configuració de la màquina virtual](Imatges/01_configuracio_maquina_virtual.png)

La màquina es crea a **Oracle VirtualBox** amb el nom **server abuntu**. Té **4096 MB de RAM**, 16 MB de memòria de vídeo (controlador VMSVGA) i un disc virtual `server abuntu.vdi` de **10,27 GB** al port SATA 0. A la unitat òptica hi ha la ISO **ubuntu-24.04.5-live-server-amd64.iso** (3,80 GB).

Com a tipus de sistema operatiu, VirtualBox mostra "Ubuntu 24.10 (Oracular Oriole) (64-bit)", però la ISO que s'instal·la és la 24.04.5. La configuració de xarxa de la màquina no surt a la captura, perquè queda tallada per sota.

---

## 3. Instal·lació i configuració

### 3.1. Selecció d'idioma (captura 2)

![Selecció de l'idioma](Imatges/02_seleccio_idioma.png)

És la primera pantalla de l'instal·lador: la llista d'idiomes es recorre amb les fletxes i ENTER. A la captura el cursor és sobre **English**, però les pantalles següents surten en castellà ("Configuración del teclado", "Hecho"), per tant l'idioma triat per a la instal·lació va ser l'espanyol.

### 3.2. Selecció del teclat (captura 3)

![Configuració del teclat](Imatges/03_configuracio_teclat.png)

S'escull la distribució **Spanish** amb la variant **Spanish**, que coincideix amb el teclat físic. Així els caràcters especials (`/`, `|`, `~`...) surten bé quan s'escriuen ordres al terminal.

### 3.3. Configuració de la instal·lació

En aquest pas l'instal·lador demana les opcions generals abans de configurar la xarxa. No hi ha cap captura específica d'aquesta pantalla.

### 3.4. Configuració de la xarxa (captura 4)

![Configuració de la xarxa](Imatges/04_configuracio_installacio.png)

L'instal·lador detecta una targeta de xarxa, **enp0s3** (tipus `eth`). Ha rebut per **DHCPv4** l'adreça **10.0.2.15/24**. També es veu la MAC `08:00:27:34:ae:95` i el model de la targeta virtual (Intel 82540EM Gigabit Ethernet). Es deixa la configuració automàtica i es continua amb "Hecho".

#### Captura 5 – Configuració del proxy

![Configuració del proxy](Imatges/05_configuracio.png)

Pantalla "Proxy configuration". El camp **Proxy address** es deixa **buit**, perquè la màquina surt a Internet directament, sense servidor intermediari.

#### Captura 6 – Configuració del mirror d'Ubuntu

![Configuració del mirror](Imatges/06_configuracio_installacio.png)

Pantalla "Ubuntu archive mirror configuration". Es deixa el mirror per defecte, **http://archive.ubuntu.com/ubuntu/**. L'instal·lador el prova i es veu que descarrega els índexs de `noble`, `noble-updates` i `noble-backports`. Això confirma que la màquina té connexió a Internet.

### 3.5. Configuració del sistema d'arxius (captures 7 i 8)

![Configuració guiada de l'emmagatzematge](Imatges/07_sistema_fitxers.png)

S'escull **Use an entire disk** sobre el disc `VBOX_HARDDISK_VB69ff0eab-d3f05552` de **10.274G**, amb l'opció **Set up this disk as an LVM group** marcada. El xifratge amb LUKS **no** s'activa.

![Resum i confirmació](Imatges/08_sistema_fitxers_confirmacio.png)

El resum mostra dues particions en **ext4**: `/` de **8.519G** (volum lògic LVM `ubuntu-lv` dins del grup `ubuntu-vg`) i `/boot` de **1.750G** (partició del disc local). Surt l'avís "Confirmar acción destructiva": si es continua, s'esborren les dades del disc i comença la instal·lació.

### 3.6. Configuració del perfil (captura 9)

![Configuració del perfil](Imatges/09_configuracio_perfil.png)

Es crea l'usuari administrador: nom **usuari**, nom del servidor **server** i nom d'usuari **usuari**. La contrasenya surt amagada amb asteriscs. Aquest usuari és el que tindrà permisos de `sudo`.

### 3.7. Servei SSH (captura 10)

![Configuració SSH](Imatges/10_servei_ssh.png)

Pantalla "SSH configuration", que permet instal·lar el servidor **OpenSSH** per administrar el servidor remotament. A la captura la casella **Instalar servidor OpenSSH** està **desmarcada**, així que SSH no es va instal·lar. No hi ha cap clau autoritzada ("No authorized key").

### 3.8. Ubuntu Pro (captura 11)

![Ubuntu Pro](Imatges/11_ubuntu_pro.png)

L'instal·lador ofereix actualitzar a **Ubuntu Pro** (actualitzacions de seguretat ampliades fins al 2034). Es tria **Skip for now**: no s'activa, però es podria activar més endavant amb l'ordre `pro attach`.

### 3.9. Serveis inicials (captura 12)

![Featured server snaps](Imatges/12_installacio_serveis.png)

Pantalla "Featured server snaps", amb paquets snap populars per a servidors (microk8s, nextcloud, etcd, powershell, prometheus, lxd...). **No se'n marca cap**, per tenir un servidor net i instal·lar només el que calgui més endavant.

### 3.10. Reiniciar (captura 13)

![Instal·lació completada](Imatges/13_reiniciar.png)

Surt el missatge **Installation complete!** amb el registre de l'instal·lador: escriu el sistema al disc, configura el teclat, instal·la el nucli i el carregador d'arrencada (`grub-pc`), crea el swap i descarrega actualitzacions de seguretat. Es prem **Reiniciar ahora** per arrencar el sistema ja instal·lat.

### 3.11. Actualitzacions (captura 14)

![Actualitzacions](Imatges/14_actualitzacions.png)

Ja dins del servidor, amb la sessió `usuari@server`, s'executa `sudo apt update && sudo apt upgrade -y`. S'actualitzen **5 paquets** (`krb5-locales`, `libgssapi-krb5-2`, `libk5crypto3`, `libkrb5-3` i `libkrb5support0`, 623 kB descarregats d'archive.ubuntu.com) i 4 queden ajornats per *phasing* (netplan). Al final surt "Running kernel seems to be up-to-date".

### 3.12. Canviar el nom de la màquina (captures 15, 16 i 17)

```bash
sudo hostnamectl set-hostname pepe
```

![Canvi de nom amb hostnamectl](Imatges/15_canvi_nom_maquina.png)

Amb `sudo hostnamectl set-hostname pepe` es canvia el nom de la màquina de **server** a **pepe**. Demana la contrasenya de `usuari` perquè cal ser administrador. El prompt encara diu `usuari@server` perquè no s'actualitza fins que s'obre una sessió nova.

![Fitxer /etc/hosts](Imatges/16_canvi_nom_maquina.png)

S'edita el fitxer **/etc/hosts** amb `nano` (GNU nano 7.2) i s'hi posa la línia `127.0.1.1 pepe.waytoit.test pepe`. Així el nom curt `pepe` i el nom complet **pepe.waytoit.test** apunten a la pròpia màquina.

![Comprovació amb hostname -f](Imatges/17_comprovacio_nom_maquina.png)

Amb `hostname -f` es comprova que el nom complet (FQDN) és **pepe.waytoit.test**, és a dir, que el canvi a `/etc/hosts` funciona.

---

## 4. Comprovacions finals (captura 18)

![Comprovacions finals](Imatges/18_comprovacions_finals.png)

Totes les ordres s'executen des d'una sessió nova on el prompt ja és `usuari@pepe`:

| Ordre | Per a què serveix | Què surt a la captura |
|---|---|---|
| `whoami` | Mostra l'usuari de la sessió actual. | `usuari` |
| `sudo whoami` | Comprova que l'usuari pot fer servir privilegis d'administrador. | Demana la contrasenya i respon `root`. |
| `hostname` | Mostra el nom de la màquina. | `pepe` |
| `hostname -f` | Mostra el nom complet (FQDN). | `pepe.waytoit.test` |
| `ip -br a` | Llista resumida de les interfícies i les seves IP. | `lo` (UNKNOWN, 127.0.0.1/8) i `enp0s3` (**UP**, **10.0.2.15/24** i adreces IPv6). |
| `ip route` | Mostra la taula de rutes. | Ruta per defecte **via 10.0.2.2** per `enp0s3` (obtinguda per DHCP), la xarxa 10.0.2.0/24 i rutes cap a 172.0.2.200 i 172.0.2.201. |
| `resolvectl status` | Mostra la configuració DNS. | A `enp0s3`: servidor DNS actual **172.0.2.201**, servidors DNS 172.0.2.201, 172.0.2.200 i fd17:625c:f037:2::3, i domini **thematrix.local**. Mode `stub`. |
| `timedatectl` | Mostra la data, l'hora i la zona horària. | Dilluns 2026-09-21 16:54:19 **UTC**, zona `Etc/UTC`, rellotge sincronitzat (**yes**) i servei NTP **active**. |
| `sudo ss -ltnp` | Llista els ports TCP que estan escoltant i quin procés els fa servir. | Només el port **53** a 127.0.0.53 i 127.0.0.54, del procés `systemd-resolved` (el DNS local). |

Abans de `resolvectl status` es veuen dos intents amb l'ordre mal escrita (`serolvectl` i `rerolvectl`), que donen "command not found".

A `ss -ltnp` **no surt el port 22 (SSH)**. Concorda amb la captura 10: el servidor OpenSSH no es va marcar durant la instal·lació. Per poder administrar el servidor per SSH caldria instal·lar-lo amb `sudo apt install openssh-server`.

Aquestes comprovacions s'han de repetir després de reiniciar el servidor, per demostrar que la configuració (nom de la màquina, xarxa, serveis...) és persistent.

---

## 5. Incidències

No hi ha hagut cap problema durant la pràctica.

## 6. Conclusions

La pràctica m'ha servit per aprendre a instal·lar i configurar Ubuntu Server 24.04 LTS en una màquina virtual.

La part més fàcil ha estat seguir els passos de la instal·lació i configurar el sistema. La que m'ha costat més ha estat entendre algunes configuracions del servidor i les ordres del terminal.

He necessitat recuperar coneixements del curs anterior sobre màquines virtuals, Linux, xarxes i ordres del terminal. Crec que hauria de repassar sobretot les ordres de Linux i la configuració de xarxa.

Després d'aquesta pràctica, crec que podria repetir el procés amb més autonomia perquè ja conec els passos principals.

---

## Ús d'IA

S'ha utilitzat Claude (Anthropic) per organitzar i reanomenar les captures i com a suport per redactar les explicacions d'aquest README. Les comandes i les captures són pròpies.
