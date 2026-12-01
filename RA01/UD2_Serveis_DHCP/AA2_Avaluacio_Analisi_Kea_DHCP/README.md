# AA2 – Desplegament, configuració i anàlisi de Kea DHCP

**Descripció:** Instal·lació i configuració d'un servidor DHCP amb Kea (`kea-dhcp4`) a Ubuntu, reserva d'una IP per MAC, comprovació del servei i anàlisi del tràfic DORA amb `tcpdump`.

**Estat:** lliurada

**Xarxa de treball:** 192.168.56.0/24 (la "x" de l'enunciat és **56**). El servidor té la IP fixa 192.168.56.2 i la interfície de xarxa interna es diu **enp0s9** (és l'equivalent a l'`eth0` de l'enunciat a la meva màquina virtual).

## Índex

1. [Bloc 1 – Protocol i anàlisi de trànsit](#bloc-1--protocol-i-anàlisi-de-trànsit)
2. [Bloc 2 – Fitxer /etc/kea/kea-dhcp4.conf](#bloc-2--fitxer-etckeakea-dhcp4conf)
3. [Bloc 3 – Reserva per MAC i validació](#bloc-3--reserva-per-mac-i-validació)
4. [Bloc 4 – Comprovació i diagnòstic](#bloc-4--comprovació-i-diagnòstic)
5. [Bloc 5 – Mapa conceptual](#bloc-5--mapa-conceptual)
6. [Conclusió](#conclusió)
7. [Ús d'IA](#ús-dia)

---

## Bloc 1 – Protocol i anàlisi de trànsit

### Els 4 missatges DORA

Quan un client es connecta a la xarxa i no té IP, la demana al servidor DHCP en 4 passos (DORA):

| Pas | Missatge | Qui l'envia | Què fa |
|:---:|---|---|---|
| D | **DHCPDISCOVER** | Client | El client busca servidors DHCP a la xarxa. Encara no té IP, per això surt des de 0.0.0.0. |
| O | **DHCPOFFER** | Servidor | El servidor li ofereix una IP lliure del pool i les opcions (màscara, router, DNS…). |
| R | **DHCPREQUEST** | Client | El client accepta l'oferta i demana formalment aquella IP. Indica quin servidor ha triat (Server-ID), així els altres servidors saben que la seva oferta no s'ha acceptat. |
| A | **DHCPACK** | Servidor | El servidor confirma la cessió. A partir d'aquí el client ja pot fer servir la IP durant el temps de cessió. |

A les captures de `tcpdump` fetes al servidor es veuen els 4 missatges, cadascun amb el seu tipus a l'opció 53 (`DHCP-Message`). Els mateixos passos surten també al client amb `dhclient -v` (Bloc 4) i als logs de Kea (`DHCPDISCOVER`, `LEASE_OFFER`, `DHCPREQUEST`, `LEASE_ALLOC`):

![tcpdump: Discover, Offer i Request](Imatges/11a_tcpdump_discover_offer_request.png)

![tcpdump: Request i ACK](Imatges/11b_tcpdump_request_ack.png)

### Broadcast o Unicast (xarxa local sense relay)

- **Discover → sempre broadcast.** El client no sap on és el servidor ni té IP: `0.0.0.0:68 → 255.255.255.255:67`.
- **Request → broadcast.** Encara que ja sàpiga quin servidor ha triat, l'envia a tothom perquè la resta de servidors sàpiguen que no s'ha agafat la seva oferta (a la captura: `0.0.0.0.68 > 255.255.255.255.67`).
- **Offer i ACK → poden ser broadcast o unicast.** Depèn del **flag de broadcast** que posa el client al seu missatge:
  - Si el flag està activat, el servidor respon a 255.255.255.255.
  - Si no està activat, el servidor respon en unicast directament a la IP oferta i a la MAC del client.

A la meva captura el client envia `Flags [none]`, per això l'Offer i l'ACK van en **unicast**: `192.168.56.2.67 > 192.168.56.50.68`.

> Nota: les renovacions de la cessió (quan passa el `renew-timer`) el client ja les fa en unicast, perquè ja té IP i coneix el servidor.

### Ports UDP

| Rol | Port UDP |
|---|:---:|
| Servidor DHCP | **67** |
| Client DHCP | **68** |

DHCP fa servir UDP (no TCP) perquè el client encara no té IP i no pot establir una connexió.

### Camp que identifica la NIC del client

El camp és **`chaddr`** (*Client Hardware Address*): conté l'**adreça MAC** de la targeta de xarxa del client. Kea el fa servir per saber a qui pertany cada cessió i per aplicar les reserves per MAC. A `tcpdump` apareix com a `Client-Ethernet-Address 08:00:27:b1:0e:61`, i als logs de Kea com a `hwtype=1 08:00:27:b1:0e:61`.

### Opcions DHCP

| Codi | Nom | Per a què serveix | Valor a la meva xarxa |
|:---:|---|---|---|
| 3 | Router | Porta d'enllaç per defecte | 192.168.56.1 |
| 6 | Domain Name Server | Servidors DNS | 1.1.1.1, 8.8.8.8 |
| 15 | Domain Name | Nom de domini del client | oficina.local |
| 51 | Lease Time | Temps de cessió en segons | 7200 |
| 53 | DHCP Message Type | Tipus de missatge (1 = Discover, 2 = Offer, 3 = Request, 5 = ACK) | — |

Al client es pot comprovar que ha rebut totes aquestes opcions mirant el fitxer de cessions de `dhclient`:

![Opcions rebudes pel client](Imatges/10_cliente_opciones_recibidas.png)

---

## Bloc 2 – Fitxer /etc/kea/kea-dhcp4.conf

Abans de configurar Kea, s'actualitzen els repositoris, s'instal·la el paquet i es posa una IP fixa al servidor (un servidor DHCP no pot dependre del DHCP):

![apt update](Imatges/01_apt_update.png)

![Instal·lació de Kea](Imatges/02_instalacion_kea.png)

![IP fixa del servidor](Imatges/07_ip_fija_servidor.png)

Configuració base (sense la reserva, que s'afegeix al Bloc 3):

```json
{
  "Dhcp4": {
    "interfaces-config": {
      "interfaces": [ "enp0s9" ]
    },
    "lease-database": {
      "type": "memfile",
      "persist": true,
      "name": "/var/lib/kea/kea-leases4.csv"
    },
    "valid-lifetime": 7200,
    "renew-timer": 3600,
    "subnet4": [
      {
        "id": 1,
        "subnet": "192.168.56.0/24",
        "pools": [
          { "pool": "192.168.56.50 - 192.168.56.200" }
        ],
        "option-data": [
          { "name": "routers", "data": "192.168.56.1" },
          { "name": "domain-name-servers", "data": "1.1.1.1, 8.8.8.8" },
          { "name": "domain-name", "data": "oficina.local" }
        ]
      }
    ]
  }
}
```

> A l'enunciat la interfície és `eth0`. A la meva màquina es diu `enp0s9`, per això és el nom que hi ha al fitxer.

### Explicació de cada secció

- **`Dhcp4`**: bloc principal. Indica que és la configuració del servidor DHCP per a IPv4.
- **`interfaces-config`**: per quina interfície de xarxa escolta el servidor. Només respon a peticions que arribin per `enp0s9`.
- **`lease-database`**: on es guarden les cessions.
  - `memfile`: les cessions es guarden en memòria i també en un fitxer CSV (no cal base de dades).
  - `persist: true`: es guarden al disc, i així no es perden si es reinicia el servei.
  - `name`: ruta del fitxer CSV.
- **`valid-lifetime: 7200`**: temps de cessió, 2 hores. Passat aquest temps sense renovar, la IP torna a quedar lliure.
- **`renew-timer: 3600`**: a la meitat del temps (1 hora) el client intenta renovar la cessió amb el mateix servidor (T1).
- **`subnet4`**: llista de subxarxes que gestiona el servidor.
  - `id: 1`: identificador únic de la subxarxa (a les versions noves de Kea és obligatori).
  - `subnet`: la xarxa en format CIDR.
  - `pools`: rang d'IPs que es poden repartir (de la .50 a la .200, 151 adreces). Les IPs de fora del pool queden per a equips amb IP fixa o reserves.
  - `option-data`: opcions que s'envien al client: router (opció 3), DNS (opció 6) i nom de domini (opció 15).

![Contingut de kea-dhcp4.conf](Imatges/03_kea-dhcp4_conf.png)

---

## Bloc 3 – Reserva per MAC i validació

Una **reserva** fa que un equip concret rebi sempre la mateixa IP, identificat per la seva MAC. És útil per a impressores o servidors, que han de tenir sempre la mateixa adreça. La reserva va **dins de la subxarxa**, a la secció `reservations`. La IP reservada (.20) és fora del pool (.50–.200), així no hi ha conflicte amb les IPs dinàmiques.

Fitxer final complet amb la reserva:

```json
{
  "Dhcp4": {
    "interfaces-config": {
      "interfaces": [ "enp0s9" ]
    },
    "lease-database": {
      "type": "memfile",
      "persist": true,
      "name": "/var/lib/kea/kea-leases4.csv"
    },
    "valid-lifetime": 7200,
    "renew-timer": 3600,
    "subnet4": [
      {
        "id": 1,
        "subnet": "192.168.56.0/24",
        "pools": [
          { "pool": "192.168.56.50 - 192.168.56.200" }
        ],
        "option-data": [
          { "name": "routers", "data": "192.168.56.1" },
          { "name": "domain-name-servers", "data": "1.1.1.1, 8.8.8.8" },
          { "name": "domain-name", "data": "oficina.local" }
        ],
        "reservations": [
          {
            "hw-address": "aa:bb:cc:11:22:33",
            "ip-address": "192.168.56.20",
            "hostname": "impresora-dir"
          }
        ]
      }
    ]
  }
}
```

- **`hw-address`**: MAC de l'equip (el valor del camp `chaddr`).
- **`ip-address`**: IP que rebrà sempre.
- **`hostname`**: nom que se li assigna.

### Validació de la sintaxi

Abans de reiniciar el servei sempre s'ha de comprovar el fitxer. Si hi ha un error, Kea no arrenca i la xarxa es queda sense DHCP.

```bash
sudo kea-dhcp4 -t /etc/kea/kea-dhcp4.conf
```

L'opció `-t` només comprova la configuració, no arrenca el servidor. Si tot és correcte mostra la subxarxa carregada (`a new subnet has been added ... 192.168.56.0/24`) i la interfície (`listening on interface enp0s9`) sense cap error. A la captura l'executo amb l'usuari propietari de `/etc/kea` (`sudo -u $(stat -c %U /etc/kea) ...`) per evitar avisos de permisos.

![Validació amb kea-dhcp4 -t](Imatges/04_validacion_sintaxis.png)

També es pot comprovar que el JSON està ben format amb **`jq`** (o eines similars com `python3 -m json.tool`). Si el JSON és correcte el mostra ordenat i amb colors; si falta una coma o un claudàtor, dona error i diu la línia:

```bash
jq . /etc/kea/kea-dhcp4.conf
```

![Validació amb jq](Imatges/13_validacion_jq.png)

> `jq` només comprova que el JSON sigui vàlid. `kea-dhcp4 -t` comprova a més que els paràmetres tinguin sentit per a Kea.

---

## Bloc 4 – Comprovació i diagnòstic

### Gestió del servei

```bash
sudo systemctl status kea-dhcp4-server    # estat del servei (active/inactive)
sudo systemctl restart kea-dhcp4-server   # reinicia (per aplicar canvis a la configuració)
sudo systemctl stop kea-dhcp4-server      # atura el servei
sudo systemctl start kea-dhcp4-server     # l'arrenca
sudo systemctl enable kea-dhcp4-server    # que s'arrenqui sol en engegar la màquina
```

![systemctl restart i status](Imatges/05_systemctl_status.png)

![systemctl stop i start](Imatges/08_systemctl_stop_start.png)

A la segona captura es veu el servei `inactive (dead)` després del `stop` i `active (running)` després del `start`. També surt `enabled`, que vol dir que arrencarà automàticament.

### Logs

```bash
sudo journalctl -u kea-dhcp4-server            # tots els logs del servei
sudo journalctl -u kea-dhcp4-server -n 20      # les últimes 20 línies
sudo journalctl -u kea-dhcp4-server -f         # seguir-los en directe
```

Amb `-f` es veuen els missatges en temps real mentre un client demana IP. És la primera cosa a mirar si el servei no arrenca o no reparteix adreces.

![journalctl i fitxer de cessions buit](Imatges/06_journalctl_leases.png)

### Fitxer de cessions

Les cessions es guarden a **`/var/lib/kea/kea-leases4.csv`**. Cada línia és una cessió, amb aquests camps principals:

| Camp | Significat |
|---|---|
| `address` | IP cedida |
| `hwaddr` | MAC del client |
| `client_id` | Identificador del client (si l'envia) |
| `valid_lifetime` | Durada de la cessió (7200 s) |
| `expire` | Quan caduca (en format *timestamp* Unix) |
| `subnet_id` | Subxarxa (l'`id: 1`) |
| `hostname` | Nom del client |
| `state` | Estat (0 = activa) |

Abans de connectar cap client, el fitxer només té la capçalera (captura anterior). Després, apareix la cessió de 192.168.56.50 per a la MAC 08:00:27:b1:0e:61. Pot haver-hi més d'una línia per a la mateixa IP perquè Kea va afegint línies a cada renovació; periòdicament neteja el fitxer (*Lease File Cleanup*).

![Fitxer de cessions i logs del DORA](Imatges/12_leases_y_journalctl_servidor.png)

### Client Linux

Amb `dhclient` (a la meva màquina la interfície és `enp0s9`):

```bash
sudo dhclient -r enp0s9     # allibera la IP actual (envia DHCPRELEASE)
sudo dhclient -v enp0s9     # demana una IP nova (-v mostra el DORA)
ip a show enp0s9            # comprova la IP rebuda
```

![Client Linux amb dhclient](Imatges/09_cliente_dhclient.png)

El client ha rebut la 192.168.56.50 (la primera del pool) amb `valid_lft` de ~7200 s.

Alternativa amb NetworkManager:

```bash
nmcli con show                       # llista les connexions
sudo nmcli con down "nom-connexió"   # desactiva la connexió
sudo nmcli con up "nom-connexió"     # la reactiva i torna a demanar IP
ip a                                 # comprova la IP
```

### Client Windows

```bash
ipconfig /release    # allibera la IP
ipconfig /renew      # en demana una de nova
ipconfig /all        # mostra IP, MAC, servidor DHCP, DNS, cessió obtinguda i caducitat
```

<!-- CAPTURA: client Windows amb ipconfig /release, /renew i /all (no hi és a la carpeta de captures) -->

### Captura de tràfic

Al servidor:

```bash
sudo tcpdump -i enp0s9 port 67 or port 68 -n      # -n: no resol noms
sudo tcpdump -i enp0s9 port 67 or port 68 -n -v   # -v: mostra les opcions DHCP
```

Amb **Wireshark** n'hi ha prou amb el filtre de visualització:

```
dhcp
```

<!-- CAPTURA: Wireshark amb el filtre "dhcp" (si la tens; les captures de tcpdump ja són al Bloc 1) -->

---

## Bloc 5 – Mapa conceptual

Aquest mapa resumeix com es relacionen els elements de l'activitat: el protocol DORA, la configuració de Kea i les eines de comprovació.

<!-- CAPTURA: imatge del mapa conceptual, per exemple ![Mapa conceptual de Kea DHCP](Imatges/14_mapa_conceptual.png) -->

---

## Conclusió

He instal·lat i configurat Kea DHCP per repartir IPs de la xarxa 192.168.56.0/24 amb les opcions de router, DNS i domini, i amb una reserva per MAC. Abans de cada reinici he validat el fitxer amb `kea-dhcp4 -t` i `jq`. Amb `tcpdump` i els logs de `journalctl` he pogut veure els 4 missatges DORA i comprovar que el client rep la IP i les opcions correctes.

---

## Fitxers

- [`Imatges/`](Imatges/) – captures de la instal·lació, la configuració i les proves.

## Ús d'IA

He fet servir Claude (Anthropic) per redactar la part teòrica i les explicacions d'aquest README a partir de les meves captures i del meu fitxer de configuració. Les captures i les proves a les màquines virtuals les he fet jo.
