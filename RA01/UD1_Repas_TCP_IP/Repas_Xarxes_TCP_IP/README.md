# AA2 – Repàs Xarxes TCP/IP

**Descripció:** Repàs d'adreçament IPv4: classes de xarxa, màscares, adreça de xarxa i broadcast, configuracions vàlides, taules d'encaminament i consulta de connexions amb `netstat`.

**Estat:** lliurada

## Fitxers

- [`AA2-RepasXarxes.pdf`](AA2-RepasXarxes.pdf) – enunciat de l'activitat.
- [`Imatges/`](Imatges/) – carpeta per a les captures de `netstat` de l'activitat 5 (encara buida).

---

## Activitat 1 – Classe, màscara, xarxa i broadcast

**Enunciat:** a partir de cada parella IP / màscara, dir la classe, si la màscara és la per defecte, l'adreça de xarxa, la primera IP possible i l'adreça de broadcast.

**Com es fa:**

- **Classe**, segons el primer octet: A = 1–126 (màscara per defecte 255.0.0.0), B = 128–191 (255.255.0.0), C = 192–223 (255.255.255.0).
- **Adreça de xarxa**: es fa un AND entre la IP i la màscara. Els bits de host queden a 0.
- **Broadcast**: els bits de host es posen tots a 1.
- **Primera IP**: l'adreça de xarxa + 1. L'última IP possible seria el broadcast − 1.

| Dades | Classe | Màscara per defecte? | Adreça de xarxa | Primera IP possible | Adreça de broadcast |
|---|:---:|:---:|---|---|---|
| 192.168.14.3 / 255.255.0.0 | C | No (la de C és /24) | 192.168.0.0 | 192.168.0.1 | 192.168.255.255 |
| 10.23.31.7 / 255.255.255.0 | A | No (la d'A és /8) | 10.23.31.0 | 10.23.31.1 | 10.23.31.255 |
| 8.45.127.12 / 255.0.0.0 | A | **Sí** | 8.0.0.0 | 8.0.0.1 | 8.255.255.255 |
| 8.45.127.12 / 255.255.240.0 | A | No (/20) | 8.45.112.0 | 8.45.112.1 | 8.45.127.255 |
| 223.145.90.131 / 255.255.255.192 | C | No (/26) | 223.145.90.128 | 223.145.90.129 | 223.145.90.191 |
| 140.30.23.31 / 255.224.0.0 | B | No (/11, la de B és /16) | 140.0.0.0 | 140.0.0.1 | 140.31.255.255 |

**Detall dels casos que no són a l'octet sencer:**

- **8.45.127.12 / 255.255.240.0** → l'octet "tallat" és el 3r (240). Els salts són de 256 − 240 = **16**: 0, 16, 32… 112, 128. El 127 cau al bloc que comença a **112**, per tant xarxa 8.45.112.0 i broadcast 8.45.(112+15).255 = 8.45.127.255.
- **223.145.90.131 / 255.255.255.192** → salts de 256 − 192 = **64**: 0, 64, 128, 192. El 131 és al bloc del **128**: xarxa .128 i broadcast .191.
- **140.30.23.31 / 255.224.0.0** → l'octet tallat és el 2n (224). Salts de 256 − 224 = **32**: 0, 32, 64… El 30 és al bloc del **0**: xarxa 140.0.0.0 i broadcast 140.31.255.255. Aquí la màscara és més curta que la per defecte de la classe B.

---

## Activitat 2 – Xarxa i broadcast de 10.254.96.104 / 255.255.252.0

**Resposta correcta: d) 10.254.99.255 – 10.254.96.0** (broadcast – xarxa).

Els dos primers octets de la màscara són 255, així que la xarxa comença per **10.254**. L'últim octet de la màscara és 0, i per tant tot ell és part del host. Només cal mirar el **3r octet** en binari:

```
IP      3r octet:  96  = 0110 0000
Màscara 3r octet: 252  = 1111 1100
                         ───────── AND
Xarxa   3r octet:        0110 0000 = 96
```

- **Adreça de xarxa** = 10.254.**96**.0: els 2 últims bits del 3r octet i tot el 4t octet es posen a 0.
- **Broadcast**: els mateixos bits de host es posen a 1:

```
Xarxa      3r octet:  0110 00|00
Broadcast  3r octet:  0110 00|11 = 99      4t octet: 1111 1111 = 255
```

  Broadcast = 10.254.**99.255**.

Una forma més ràpida: 256 − 252 = salts de **4** al 3r octet (…92, 96, 100…). El 96 és el principi del bloc i el bloc acaba a 96 + 3 = 99.

Les altres opcions no són correctes: a) i b) fan servir màscares /16 i /8, i c) seria la xarxa amb màscara /24.

---

## Activitat 3 – Configuracions possibles o no

**a) IP 170.100.4.10 – Màscara 255.255.255.0 – Porta d'enllaç 170.100.5.140 → NO és possible.**

Amb màscara /24, la IP és a la xarxa **170.100.4.0**, que va de .1 a .254. La porta d'enllaç 170.100.**5**.140 és a una altra xarxa (170.100.5.0). El router ha d'estar a la **mateixa xarxa** que l'equip; si no, l'equip no hi pot arribar directament.

**b) IP 201.100.4.10 – Màscara 255.255.255.0 – Porta d'enllaç 201.100.4.255 → NO és possible.**

La porta d'enllaç és a la mateixa xarxa (201.100.4.0/24), però **201.100.4.255 és l'adreça de broadcast** d'aquesta xarxa. El broadcast no es pot assignar a cap equip, i per tant tampoc a un router.

---

## Activitat 4 – Taula d'encaminament

| Destinació | Màscara | Següent salt |
|---|---|---|
| 10.10.20.0 | 255.255.255.224 (/27) | 10.1.2.2 |
| 10.10.30.0 | 255.255.255.128 (/25) | 10.1.3.2 |
| 10.1.2.0 | 255.255.255.0 (/24) | 0.0.0.0 (connectada) |
| 10.1.3.0 | 255.255.255.0 (/24) | 0.0.0.0 (connectada) |
| 0.0.0.0 | 0.0.0.0 | 10.1.4.254 (ruta per defecte) |

Primer cal saber quines adreces cobreix cada ruta:

- 10.10.20.0/27 → de 10.10.20.0 a **10.10.20.31** (salts de 32)
- 10.10.30.0/25 → de 10.10.30.0 a **10.10.30.127** (salts de 128)

El router tria la ruta **més específica** (amb la màscara més llarga) que conté la destinació. Si cap no hi encaixa, fa servir la ruta per defecte.

| Paquet | Ruta | Per què |
|---|---|---|
| **a) 10.10.20.36** | **10.1.4.254** (per defecte) | El 36 és més gran que 31 i queda fora de 10.10.20.0/27. Tampoc encaixa amb cap altra ruta. |
| **b) 10.10.20.9** | **10.1.2.2** | El 9 és dins de 10.10.20.0–31. |
| **c) 10.1.2.3** | **Directa** (0.0.0.0) | És a la xarxa 10.1.2.0/24, connectada al router, que l'envia ell mateix. |
| **d) 10.10.30.16** | **10.1.3.2** | El 16 és dins de 10.10.30.0–127. |

---

## Activitat 5 – netstat

**Enunciat:** fer servir `netstat` per veure les connexions i els ports oberts de l'ordinador.

> **Pendent:** falten les captures de pantalla d'aquesta activitat. Les ordres i les explicacions de sota són orientatives.

### 5.1. Connexions TCP establertes amb www.upc.edu

```cmd
netstat -n -p tcp
```

Amb el navegador obert a www.upc.edu, apareixen connexions en estat **ESTABLISHED** cap al **port 443** (HTTPS) d'una IP remota. Per reconèixer la connexió de la UPC es pot comparar aquesta IP amb la que dona `nslookup www.upc.edu`. També es pot executar `netstat` sense `-n`, i llavors mostra els noms en lloc de les IP.

### 5.2. Ports UDP oberts i connexions TCP establertes

```cmd
netstat -an -p udp
netstat -an -p tcp
```

La diferència és que a **UDP** no hi ha columna d'estat (ni ESTABLISHED, ni LISTENING…) i l'adreça remota surt com `*:*`. A **TCP** cada connexió té un estat i una adreça remota concreta.

Es deu al fet que **TCP és orientat a connexió**: abans d'enviar dades fa una negociació (*three-way handshake*) i manté l'estat de cada connexió. **UDP no és orientat a connexió**: envia els datagrames sense establir cap sessió, així que només hi ha ports oberts esperant dades.

### 5.3. Aplicacions que han creat cada connexió TCP

```cmd
netstat -b -n -p tcp      (Windows, cal obrir el CMD com a administrador)
netstat -ano -p tcp       (Windows, mostra el PID, que es busca al Gestor de tasques)
sudo netstat -tnp         (Linux)
```

Al costat de cada connexió surt el programa que l'ha oberta (per exemple el navegador, `chrome.exe` o `firefox.exe`) o el seu PID.

---

## Activitat 6 – Packet Tracer amb RIP

Pendent de fer.

---

## Ús d'IA

S'ha utilitzat Claude (Anthropic) per resoldre les activitats 1 a 4 a partir de l'enunciat, redactar les explicacions de l'activitat 5 i preparar aquest README.
