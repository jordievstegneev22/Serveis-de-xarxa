# AA2 – Comandes DNS (dig, nslookup i host)

**Descripció:** Pràctica de consultes DNS amb les eines `dig`, `host` i `nslookup`: tipus de registres (A, MX, NS, SOA), servidors concrets, resolució inversa, seguiment de la jerarquia DNS i respostes autoritatives.

**Estat:** lliurada

## Fitxers

- [`Imatges/`](Imatges/) – 19 captures de les comandes.

## Introducció

Quan escrivim un nom com `example.com`, l'ordinador li pregunta a un servidor DNS quina adreça IP té. Per fer aquestes preguntes "a mà" i veure què respon el servidor tenim tres eines:

- **`dig`** (Linux): és la més completa. Mostra tota la resposta del servidor: capçalera, flags, seccions i temps. És la que s'utilitza per diagnosticar problemes.
- **`host`** (Linux): és la més senzilla. Dona la resposta en una frase curta, fàcil de llegir.
- **`nslookup`** (Windows, macOS i Linux): eina clàssica que funciona a tots els sistemes. Té un mode directe i un mode interactiu.

Les captures de `dig` i `host` estan fetes en una màquina virtual **Ubuntu** (DiG 9.20.24). Les de `nslookup` estan fetes al **Terminal de macOS**.

### Com es llegeix una resposta de `dig`

- **status**: `NOERROR` vol dir que la consulta ha anat bé. (`NXDOMAIN` voldria dir que el nom no existeix.)
- **flags**:
  - `qr` → és una resposta (query response).
  - `rd` → hem demanat recursió (que el servidor busqui la resposta per nosaltres).
  - `ra` → el servidor accepta fer recursió.
  - `aa` → resposta autoritativa: ve del servidor "oficial" del domini.
  - `ad` → les dades s'han validat amb DNSSEC.
- **Seccions**: `QUESTION` (què hem preguntat), `ANSWER` (la resposta), `AUTHORITY` (quins servidors són responsables), `ADDITIONAL` (dades extra, com les IP d'aquests servidors).
- **TTL**: els segons que la resposta es pot guardar a la memòria cau (caché).
- **SERVER**: quin servidor DNS ens ha respost.

---

## Part 1 – Linux: `dig` i `host`

### 1. Versió de dig

```bash
dig -v
```

![dig -v](Imatges/01_dig_version.png)

Mostra la versió instal·lada: **DiG 9.20.24-1ubuntu0.5-Ubuntu**. Serveix per comprovar que l'eina està instal·lada (forma part del paquet BIND).

### 2. Consulta bàsica a un servidor concret (8.8.8.8)

```bash
dig @8.8.8.8 example.com
```

![dig @8.8.8.8 example.com](Imatges/02_dig_server_8888.png)

Amb `@8.8.8.8` li preguntem directament al DNS públic de Google en lloc del nostre. L'estat és `NOERROR` i els flags `qr rd ra ad`: és una resposta, amb recursió, i validada amb DNSSEC (`ad`). A la secció `ANSWER` hi ha **2 registres A** per a example.com (`104.20.23.154` i `172.66.147.243`) amb TTL 300. La línia `SERVER: 8.8.8.8#53` confirma qui ha respost.

### 3. Registre MX (correu)

```bash
dig example.com MX
```

![dig example.com MX](Imatges/03_dig_MX.png)

Preguntem quin servidor rep el correu del domini. La resposta és `MX 0 .`, que és un "MX nul": vol dir que **example.com no accepta correu**. Aquí qui respon és el resolutor local d'Ubuntu (`SERVER: 127.0.0.53`), i els flags `qr rd ra` indiquen que no és autoritativa.

### 4. Registre NS (servidors de noms)

```bash
dig example.com NS
```

![dig example.com NS](Imatges/04_dig_NS.png)

Mostra quins servidors DNS són els responsables del domini: **hera.ns.cloudflare.com** i **elliott.ns.cloudflare.com**. Per tant, example.com té el DNS allotjat a Cloudflare. El TTL és alt (76098 s), perquè aquests registres canvien poc.

### 5. Registre SOA (inici d'autoritat)

```bash
dig example.com SOA
```

![dig example.com SOA](Imatges/05_dig_SOA.png)

El SOA té la informació "administrativa" de la zona: el servidor principal (`elliott.ns.cloudflare.com`), el correu de l'administrador (`dns.cloudflare.com`), el número de sèrie (`2421050422`) i els temps de refresc (10000), reintent (2400), caducitat (604800) i TTL mínim (1800).

### 6. Seguir tota la jerarquia amb +trace

```bash
dig example.com +trace +nocmd
```

![dig +trace (inici)](Imatges/06a_dig_trace_inici.png)

![dig +trace (final)](Imatges/06b_dig_trace_final.png)

`+trace` fa el camí complet com si fos un resolutor, des de l'arrel fins al servidor final. Es veu cada salt amb la línia `Received ... from`:

1. El resolutor local (`127.0.0.53`) dona la llista dels **13 servidors arrel** (`a.` a `m.root-servers.net`).
2. Un servidor arrel (`k.root-servers.net`) diu qui porta el **.com** (`*.gtld-servers.net`).
3. Un servidor de .com (`l.gtld-servers.net`) diu qui porta **example.com** (els NS de Cloudflare).
4. El servidor autoritatiu (`elliott.ns.cloudflare.com`) dona la **resposta final**: les dues IP.

Les línies `RRSIG` i `DS` són signatures DNSSEC. La sortida era més llarga que la pantalla i està en dues captures; falta un tros del mig (la resta de la llista de servidors .com).

### 7. Preguntar a un servidor arrel sense recursió

```bash
dig @a.root-servers.net example.com +norec
```

![dig @a.root-servers.net +norec](Imatges/07a_dig_root_norec.png)

![dig @a.root-servers.net +norec (final)](Imatges/07b_dig_root_norec_final.png)

Amb `+norec` li demanem al servidor arrel que no busqui per nosaltres. Els flags només són `qr` (ni `rd` ni `ra`) i `ANSWER: 0`: l'arrel **no sap la IP**, però a la secció `AUTHORITY` ens diu a qui hem de preguntar (els 13 servidors de `.com`) i a `ADDITIONAL` (27 registres) ens dona les seves IP (A i AAAA). Això és una **referència** (delegació). Respon `198.41.0.4` (a.root-servers.net).

### 8. Resposta autoritativa de google.com

```bash
dig @ns1.google.com google.com
```

![dig @ns1.google.com google.com](Imatges/08_dig_ns1_google_autoritativa.png)

Preguntem directament al servidor oficial de Google. Els flags són `qr aa rd`: apareix **`aa`** (resposta autoritativa) i no hi ha `ra`, per això surt l'avís `recursion requested but not available` (aquest servidor només respon dels seus dominis). La resposta és `google.com 300 IN A 142.251.140.238`, amb el TTL complet de 300 s.

### 9. Consulta senzilla amb host

```bash
host example.com
```

![host example.com](Imatges/09_host_example.png)

`host` ho resumeix en frases: dues adreces IPv4, dues **IPv6** (`2606:4700:10::...`), el correu (`mail is handled by 0 .`, l'MX nul) i un registre HTTPS (`HTTP service bindings`, amb `alpn="h3,h2"`). Amb una sola comanda veiem molts tipus de registre.

### 10. Resolució inversa amb host

```bash
host 8.8.8.8
```

![host 8.8.8.8](Imatges/10_host_inversa_8888.png)

Si li passem una IP, `host` fa la **resolució inversa** (de IP a nom) consultant el registre PTR de `8.8.8.8.in-addr.arpa`. El resultat és **dns.google**.

### 11. Només la resposta

```bash
dig google.com +nocmd +noall +answer
```

![dig google.com +noall +answer](Imatges/11_dig_google_answer.png)

Les opcions `+noall +answer` amaguen tot excepte la secció ANSWER, i així la sortida és d'una línia: `google.com 177 IN A 216.58.205.110`. El TTL és **177** (no 300) perquè la resposta ve de la memòria cau del resolutor i ja han passat 123 segons.

---

## Part 2 – nslookup (Terminal de macOS)

### 12. Consulta bàsica

```bash
nslookup example.com
```

![nslookup example.com](Imatges/12_nslookup_basic.png)

Primer diu quin servidor DNS fa servir (`172.20.10.1`, el router de la xarxa) i després les dues IP d'example.com. Posa **Non-authoritative answer** perquè la resposta ve d'un servidor intermedi (cau), no del servidor oficial del domini.

### 13. Consulta a un servidor concret

```bash
nslookup example.com 8.8.8.8
```

![nslookup example.com 8.8.8.8](Imatges/13_nslookup_server_8888.png)

Si posem una IP al final, nslookup pregunta a aquest servidor (`Server: 8.8.8.8`). El resultat és el mateix (les dues IP), però l'ordre pot canviar. També és no autoritativa.

### 14. Registre MX de google.com

```bash
nslookup -type=MX google.com
```

![nslookup -type=MX google.com](Imatges/14_nslookup_MX.png)

Amb `-type=MX` triem el tipus de registre. Google rep el correu a **smtp.google.com** amb prioritat 10 (com més baix el número, més preferència).

### 15. Registre NS d'example.com

```bash
nslookup -type=NS example.com
```

![nslookup -type=NS example.com](Imatges/15_nslookup_NS.png)

Mostra els mateixos servidors de noms que vam veure amb `dig`: **elliott.ns.cloudflare.com** i **hera.ns.cloudflare.com**.

### 16. Resolució inversa

```bash
nslookup 8.8.8.8
```

![nslookup 8.8.8.8](Imatges/16_nslookup_inversa_8888.png)

Igual que `host 8.8.8.8`: consulta `8.8.8.8.in-addr.arpa` i obté el nom **dns.google**.

### 17. Mode interactiu

```bash
nslookup
> server 8.8.8.8
> set type=MX
> google.com
> set type=A
> google.com
> exit
```

![nslookup interactiu](Imatges/17_nslookup_interactiu.png)

Si escrivim `nslookup` sol, entrem en mode interactiu (prompt `>`) i podem fer diverses consultes seguides. Amb `server 8.8.8.8` canviem el servidor, amb `set type=` canviem el tipus de registre: primer surt l'MX (`smtp.google.com`, prioritat 10) i després l'A (`142.251.140.238`). Per sortir del mode interactiu cal escriure **`exit`**; si no, nslookup es queda esperant més consultes amb el prompt `>`.

---

## Autoavaluació

**1. Quina eina faries servir per a una consulta ràpida i quina per a una auditoria completa?**

Per a una consulta ràpida, **`host`** (o `dig +noall +answer`): en una línia tens la IP, com a la captura 10 (`host 8.8.8.8` → `dns.google`). Per a una auditoria completa, **`dig`**, perquè mostra l'estat, els flags, totes les seccions, el TTL i el servidor que respon, i permet opcions com `+trace` o `+norec` per seguir tota la jerarquia (captures 6 i 7). `nslookup` és útil quan estàs en un ordinador Windows o macOS sense `dig`.

**2. Quants passos surten amb `dig +trace` fins a la resposta final?**

Surten **4 blocs** `Received ... from`:
1. Resolutor local `127.0.0.53` → llista de servidors arrel.
2. `k.root-servers.net` → delegació a `.com` (gtld-servers).
3. `l.gtld-servers.net` → delegació a example.com (Cloudflare).
4. `elliott.ns.cloudflare.com` → resposta final (`104.20.23.154` i `172.66.147.243`).

És a dir, 3 nivells de la jerarquia (arrel → .com → example.com) més la consulta inicial per saber quins són els servidors arrel.

**3. Quina diferència hi ha entre la resposta normal i l'autoritativa de google.com?**

| | Normal (captura 11) | Autoritativa (captura 8) |
|---|---|---|
| Qui respon | Resolutor local (cau) | `ns1.google.com` (216.239.32.10) |
| Flag `aa` | No | **Sí** (`qr aa rd`) |
| Recursió (`ra`) | Sí | No (avís "recursion requested but not available") |
| TTL | 177 (va baixant a la cau) | 300 (valor original) |
| IP | 216.58.205.110 | 142.251.140.238 |

La normal ve d'una còpia guardada a la cau; l'autoritativa ve directament del servidor oficial del domini i per això té el TTL complet. La IP és diferent perquè Google té moltes IP i en dona una o altra segons el moment i la ubicació (repartiment de càrrega).

**4. Quin nom surt a la resolució inversa de 8.8.8.8?**

**`dns.google`**. Surt igual amb `host 8.8.8.8` (captura 10) i amb `nslookup 8.8.8.8` (captura 16), a partir del registre PTR `8.8.8.8.in-addr.arpa`.

**5. Quin TTL té google.com i què significa?**

El servidor autoritatiu dona un TTL de **300 segons** (5 minuts) (captura 8). Vol dir que qualsevol servidor o ordinador pot guardar aquesta resposta a la cau durant 5 minuts com a màxim; després l'ha de tornar a preguntar. A la captura 11 surt **177** perquè és una còpia de la cau i només li queden 177 segons de vida.

---

## Ús d'IA

S'ha utilitzat Claude (Anthropic) per organitzar i reanomenar les captures i com a suport per redactar les explicacions d'aquest README. Les comandes i les captures són pròpies.
