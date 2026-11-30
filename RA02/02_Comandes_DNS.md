<!-- IMATGE 00 — PROMPT: Crea una portada horitzontal original per a una guia de diagnosi DNS de 2n SMX. Inclou el títol «09 · Comandes bàsiques de diagnosi DNS» i el subtítol «dig · nslookup · host». Representa una consulta que viatja d'un ordinador amb terminal cap a un resolutor i un servidor DNS, amb fletxes clares i icones de xarxa. Utilitza una paleta blau fosc i cian coherent amb les altres portades del repositori, tipografia gran i llegible i composició neta. Textos en català, sense sortides de terminal falses ni captures de pantalla. Desa-la com a ./Imatges/02_Comandes_DNS/00-comandes-dns-portada.png. -->
![Portada: comandes bàsiques de diagnosi DNS](./Imatges/02_Comandes_DNS/00-comandes-dns-portada.png)

---


**Navegació:** [← Serveis de noms](./01_Serveis_De_Noms.md) · [↑ Índex](../README.md#ra02-dns) · [Projecte de consultoria DNS →](./Practiques_i_Examen/01_Practica_Diagnosi_DNS_Unsolved.md)
# Comandes bàsiques de diagnosi DNS

> **MP 0227 · Serveis de xarxa · 2n SMX · RA2**

Guia d'estudi i consulta de les comandes essencials per diagnosticar la resolució de noms i explorar la jerarquia DNS. Desenvolupa els conceptes de la presentació **AA02_ComandesDNS.pdf**, adreçada als estudiants de 2n SMX.

Ara que coneixem la teoria del DNS i els servidors autoritatius, és moment de practicar les comandes que utilitzen els professionals per validar la configuració, auditar zones i solucionar problemes de resolució. Aquestes eines permeten consultar registres, navegar per la jerarquia i comprovar els temps de resposta.

L'activitat que cal executar i documentar és el [projecte de consultoria DNS](./Practiques_i_Examen/01_Practica_Diagnosi_DNS_Unsolved.md). Els valors de demostració d'aquesta guia no substitueixen els de l'activitat.

<a id="xuleta-rapida"></a>

## Xuleta ràpida

La imatge següent resumeix les comandes més habituals de `dig`, `nslookup` i `host`, juntament amb algunes pistes per interpretar-ne les respostes. Fes-la servir com a referència ràpida; els apartats següents expliquen les ordres amb més detall.

![Xuleta ràpida de comandes DNS: dig, nslookup, host i interpretació de respostes](./Imatges/02_Comandes_DNS/01-xuleta-rapida-dns.png)

## Ruta de treball

| Fase | Apartats | Què aconseguiràs? |
|---|---|---|
| **[Fase 1. Eines fonamentals](#fase-1)** | 1–2 | Identificar les eines de diagnosi i escollir l'adequada segons la tasca. |
| **[Fase 2. Consultes DNS amb `dig`](#fase-2)** | 3–7 | Executar consultes autoritzades, iteratives i explorar la jerarquia. |
| **[Fase 3. Resolució amb `nslookup`](#fase-3)** | 8–11 | Consultar en mode interactiu, canviar servidors i interpretar respostes. |
| **[Fase 4. Verificació ràpida amb `host`](#fase-4)** | 12–13 | Extreure informació essencial de forma concisa. |
| **[Fase 5. Consolidació i diagnosi](#fase-5)** | 14–15 | Diagnosticar problemes reals i justificar conclusions. |

> [!TIP]
> La primera vegada, segueix els apartats en ordre per entendre l'ús de cadascun. Per repassar, consulta l'**objectiu** i el **resultat esperat** de cada apartat per localitzar la comanda que necessitis.

## Índex

- **Preparació:** [Objectius i resultats esperats](#objectius-i-resultats-esperats) · [Convencions](#convencions-de-la-guia) · [Requisits previs](#requisits-previs)
- **[Fase 1 — Eines fonamentals](#fase-1):** [1. Eines disponibles](#1-eines-disponibles-per-diagnosticar-dns) · [2. Instal·lació](#instalacio-verificacio)
- **[Fase 2 — Consultes amb `dig`](#fase-2):** [3. Sintaxi bàsica](#3-sintaxi-bàsica-de-dig) · [4. Registres](#4-consultar-tipus-de-registres) · [5. Jerarquia](#5-explorar-la-jerarquia-dns) · [6. Iterativa](#6-consultes-iteratives-amb-dig) · [7. Analitzar la resposta](#7-analitzar-la-resposta-de-dig)
- **[Fase 3 — Consultes amb `nslookup`](#fase-3):** [8. Mode interactiu](#8-nslookup-mode-interactiu) · [9. Comandes útils](#9-comandes-del-mode-interactiu) · [10. Canviar servidor](#10-canviar-el-servidor-de-consulta) · [11. Casos d'ús](#11-casos-dús-amb-nslookup)
- **[Fase 4 — Verificació ràpida amb `host`](#fase-4):** [12. Sintaxi i ús](#12-sintaxi-de-host) · [13. Comparació amb altres eines](#13-comparació-dig-vs-nslookup-vs-host)
- **[Fase 5 — Consolidació](#fase-5):** [14. Diagnosi de problemes](#14-diagnosi-de-problemes-reals) · [15. Autoavaluació](#15-autoavaluació-final)
- **Consulta i ajuda:** [Xuleta ràpida](#xuleta-rapida) · [Fonts i documentació](#fonts-i-documentació)

---

## Preparació

### Objectius i resultats esperats

En acabar, hauràs de poder:

1. Escollir l'eina adequada (`dig`, `nslookup` o `host`) segons la tasca de diagnosi.
2. Executar consultes a servidors DNS específics i interpretar les seccions de la resposta.
3. Distingir una resposta autoritativa d'una resposta en memòria cau.
4. Reconstruir una consulta recursiva i una consulta iterativa mitjançant observacions reals.
5. Explorar la jerarquia DNS fins a arribar a un servidor autoritatiu.
6. Detectar problemes de resolució analitzant els codis de resposta i els temps de resposta.

### Convencions de la guia

Els exemples utilitzen dominis públics com `example.com`, `tecnocampus.cat` i `google.com` per observar respostes reals. Les adreces IP de servidors DNS públics (com `8.8.8.8`, `1.1.1.1` o els *root servers*) són vàlides en una xarxa amb accés a Internet.

> [!IMPORTANT]
> Dins d'una xarxa aïllada de laboratori (`SMX-LAB` sense NAT), les consultes a servidors públics no funcionaran. Utilitza servidors locals dins de la mateixa xarxa o configura la NAT per a la interfície de sortida.

Els comentaris HTML que comencen per `IMATGE` o `CAPTURA` indiquen on convé incorporar esquemes, diagrames o captures de terminal. Es veuen quan s'edita el Markdown, però no en la vista de lectura. Els noms de fitxer proposats són orientatius.

### Requisits previs

- Disposar d'una màquina Linux (Ubuntu, Zorin OS o similar) o macOS amb accés a una terminal.
- Haver estudiat la [guia de teoria DNS](./01_Serveis_De_Noms.md) i conèixer els conceptes de:
  - Registres DNS (A, AAAA, MX, NS, SOA, CNAME, TXT).
  - Servidors autoritatius i recursius.
  - Consultes recursives i iteratives.
- Tenir accés a Internet o a un entorn de laboratori amb servidors DNS configurats.

---

<a id="fase-1"></a>

## Fase 1. Eines fonamentals

Identifica les eines disponibles i quan utilitza cada una.

### 1. Eines disponibles per diagnosticar DNS

> **Objectiu:** conèixer l'abast i la profunditat de cada eina.
>
> **Resultat esperat:** pots recomanar quina eina utilitzar per a cada tipus de consulta.

Existeixen diverses comandes per consultar DNS. Cadascuna ofereix un nivell de detall i flexibilitat diferent:

| Eina | Disponibilitat | Nivell de detall | Ús principal | Cas d'ús |
|---|---|---|---|---|
| **`dig`** | Linux, macOS, Windows (WSL) | Molt alt; mostra totes les seccions | Diagnosi avançada i auditoria | Explorar jerarquia, comprovar DNSSEC, analitzar resposta completa |
| **`nslookup`** | Linux, macOS, Windows (nativa) | Alt; mode interactiu | Consultes interactives i depuració | Canviar servidors, fer diverses consultes i comparar respostes |
| **`host`** | Linux, macOS | Baix; sortida compacta | Consulta ràpida i verificació | Confirmar una IP amb una consulta senzilla i concisa |
| **`getent`** | Linux | Baix; sense xarxa directa | Resolució local | Comprovar les fonts de resolució i la memòria cau local del sistema |
| **`systemd-resolve`** | Linux (systemd) | Mitjà; diagnosi del resolutor | Diagnosi del servei del sistema | Comprovar la configuració local i la memòria cau del resolutor |

Per començar, ens centrarem en les tres primeres: `dig`, `nslookup` i `host`, que són les més habituals per fer consultes manuals.

<!-- IMATGE 01 — PROMPT: Crea un diagrama vectorial mostrando el flujo de una consulta DNS desde el cliente local, pasando por el resolvedor del sistema (systemd-resolve), até llegar a dig/nslookup/host. Etiqueta claramente "local caching resolver", "recursive query", "authoritative server", y la respuesta. -->

<a id="instalacio-verificacio"></a>

### 2. Instal·lació i verificació

> **Objectiu:** garantir que les eines estan disponibles a l'entorn.
>
> **Resultat esperat:** pots verificar la versió i els paràmetres disponibles.

#### A Ubuntu/Debian/Zorin OS:

```bash
# Instal·lar el paquet dnsutils que inclou dig, nslookup i host
sudo apt update
sudo apt install -y dnsutils

# Verificar que dig està disponible
dig -v

# Verificar que nslookup està disponible
nslookup -version

# Verificar que host està disponible
host -V
```

#### A macOS:

`dig`, `nslookup` i `host` ja estan inclosos a macOS. Verifica que funcionin:

```bash
dig -v
nslookup -version
host -V
```

#### A Windows (WSL):

Dins de Windows Subsystem for Linux (WSL), instal·la el mateix paquet:

```bash
sudo apt update
sudo apt install -y dnsutils
```

#### A Windows (natiu):

`nslookup` ja forma part de Windows. `dig` i `host` es poden instal·lar amb eines com Cygwin, MSYS2 o WSL.

---

<a id="fase-2"></a>

## Fase 2. Consultes DNS amb `dig`

Explora la jerarquia i obté informació detallada sobre registres.

### 3. Sintaxi bàsica de `dig`

> **Objectiu:** conèixer l'estructura de la comanda i els arguments principals.
>
> **Resultat esperat:** pots construir una consulta `dig` sense consultar la documentació.

La sintaxi bàsica de `dig` és:

```bash
dig [@servidor] [nom] [tipus] [opcions]
```

- **`@servidor`** (opcional): especifica el servidor DNS a consultar. Si es costa, es consulta el servidor DNS configurado del sistema.
- **`nom`**: el nom de domini que vols consultar (p. ex., `example.com`).
- **`tipus`**: el tipus de registre (A, AAAA, MX, NS, SOA, CNAME, TXT, ALL, etc.). Per defecte és `A`.
- **`opcions`**: banderes com `+short`, `+trace`, `+nocmd`, etc.

#### Exemple bàsic:

```bash
# Consultar el registre A de example.com
dig example.com

# Equivalent explícit
dig example.com A

# Consultar al servidor 8.8.8.8
dig @8.8.8.8 example.com

# Consultar només el registre A de forma compacta
dig example.com +short
```

### 4. Consultar tipus de registres

> **Objectiu:** obtenir informació específica d'un domini.
>
> **Resultat esperat:** saps usar `dig` per a cadascun dels tipus principals.

Cada tipus de registre proporciona informació diferent:

| Tipus | Informació | Comanda d'exemple |
|---|---|---|
| **A** | Adreça IPv4 | `dig example.com A` |
| **AAAA** | Adreça IPv6 | `dig example.com AAAA` |
| **CNAME** | Alias canònic | `dig www.example.com CNAME` |
| **MX** | Servidors de correu | `dig example.com MX` |
| **NS** | Servidors de noms autoritatius | `dig example.com NS` |
| **SOA** | Dades de l'administrador i números de sèrie | `dig example.com SOA` |
| **TXT** | Registres de text (SPF, DKIM, etc.) | `dig example.com TXT` |
| **ANY** o **ALL** | Tots els registres disponibles | `dig example.com ANY` |

#### Exemple: consulta de servidors de noms:

```bash
dig tecnocampus.cat NS
```

Resposta esperada:
```
; <<>> DiG 9.18.1-1ubuntu1.3-Ubuntu <<>> tecnocampus.cat NS
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 12345
;; flags: qr rd ra; QUERY: 1, ANSWER: 4, AUTHORITY: 0, ADDITIONAL: 0

;; QUESTION SECTION:
;tecnocampus.cat.               IN      NS

;; ANSWER SECTION:
tecnocampus.cat.        3600    IN      NS      ns1.example.com.
tecnocampus.cat.        3600    IN      NS      ns2.example.com.
tecnocampus.cat.        3600    IN      NS      ns3.example.com.
tecnocampus.cat.        3600    IN      NS      ns4.example.com.

;; Query time: 45 msec
;; SERVER: 192.168.1.1#53(192.168.1.1)
;; WHEN: Mon Nov 09 2026 15:40:00 +0100
;; MSG SIZE  rcvd: 98
```

### 5. Explorar la jerarquia DNS

> **Objectiu:** seguir les delegacions de l'arbre DNS.
>
> **Resultat esperat:** pots reproduir la resolució pas a pas d'un domini des de l'arrel.

L'opció `+trace` de `dig` mostra els passos de la resolució iterativa des dels servidors arrel:

```bash
dig example.com +trace
```

Aquesta comanda mostrarà:

1. Els servidors arrel (`.`).
2. Els servidors TLD (`.com`).
3. Els servidors autoritatius de `example.com`.
4. Finalment, la resposta amb l'adreça IP.

#### Comanda de jerarquia completa:

```bash
dig example.com +trace +nocmd
```

L'opció `+nocmd` omet la línia inicial de `dig` i simplifica la sortida.

<!-- CAPTURA 01 — PROMPT: Executa 'dig tecnocampus.cat +trace' en una terminal Linux i captura el resultat. Mostra totes les línies de resposta. -->

### 6. Consultes iteratives amb `dig`

> **Objectiu:** distingir recursives d'iteratives i observar el comportament.
>
> **Resultat esperat:** entens la diferència en el trànsit de xarxa.

Per defecte, `dig` realitza una consulta **recursiva**. Per simular una consulta **iterativa**, cal:

1. Desactivar la recursió amb `+norec`.
2. Consultar directament un servidor autoritatiu.

#### Exemple de consulta recursiva (per defecte):

```bash
# Consulta recursiva: el servidor farà el treball per tu
dig @8.8.8.8 example.com
```

#### Exemple de consulta iterativa:

```bash
# Consulta iterativa: sense recursió
dig @a.root-servers.net example.com +norec
```

Comparant les dues:

| Consulta | Servidor | Recursió | Resposta |
|---|---|---|---|
| Recursiva | 8.8.8.8 (resolutor públic) | Activada | Adreça IP de `example.com` |
| Iterativa | a.root-servers.net (servidor arrel) | Desactivada | Referència als servidors `.com` |

### 7. Analitzar la resposta de `dig`

> **Objectiu:** interpretar cada secció del resultat.
>
> **Resultat esperat:** saps identificar la resposta, els autoritats i el temps.

Una resposta típica de `dig` consta de quatre seccions:

```
;; QUESTION SECTION:
;example.com.                   IN      A

;; ANSWER SECTION:
example.com.            86400   IN      A       93.184.216.34

;; AUTHORITY SECTION:
(pot contenir servidors autoritatius si la resposta és parcial)

;; ADDITIONAL SECTION:
(informació addicional, com adreces dels servidors de noms)
```

**Interpretació:**

- **QUESTION:** quin registre s'ha consultat.
- **ANSWER:** la resposta (o buit si no hi ha registre).
- **AUTHORITY:** els servidors autoritatius per a aquesta zona (sovint buida en respostes completes).
- **ADDITIONAL:** informació addicional per a resoldre l'autoritat.

**Elements importants:**

- **TTL**: Temps de vida del registre (en segons). Per exemple, `86400` = 1 dia.
- **IN**: Classe de registre (quasi sempre `IN` per a Internet).
- **Status**: a la capçalera (FLAGS), busca:
  - `aa` (Authoritative Answer): la resposta ve d'un servidor autoritatiu.
  - `ad` (Authentic Data): la resposta va ser validada amb DNSSEC.
  - `ra` (Recursion Available): el servidor admet consultes recursives.

---

<a id="fase-3"></a>

## Fase 3. Resolució amb `nslookup`

Consultes interactives i flexibles.

### 8. `nslookup` mode interactiu

> **Objectiu:** dominar el mode interactiu de `nslookup`.
>
> **Resultat esperat:** pots fer diverses consultes sense tornar a iniciar `nslookup`.

El mode interactiu de `nslookup` permet fer diverses consultes en una mateixa sessió.

#### Iniciar el mode interactiu:

```bash
nslookup
```

Veuràs un prompt:

```
>
```

Dins d'aquest prompt, pots executar comandes sense repetir `nslookup` cada vegada.

#### Exemple de sessió interactiva:

```bash
$ nslookup
> set type=A
> google.com
Server:         192.168.1.1
Address:        192.168.1.1#53

Non-authoritative answer:
Name:   google.com
Address: 142.250.185.46
> set type=MX
> google.com
; <<>> nslookup <<>>
; server = 192.168.1.1
; got answer:
Non-authoritative answer:
google.com      mail exchanger = 10 smtp.google.com.
> exit
```

### 9. Comandes del mode interactiu

> **Objectiu:** conèixer les principals comandes disponibles dins del mode.
>
> **Resultat esperat:** pots configurar tipus de registre, canviar servidor i sortir.

| Comanda | Funció | Exemple |
|---|---|---|
| `set type=TIPO` | Estableix el tipus de registre a consultar | `set type=MX` |
| `set query=TIPO` | Alias de `set type` | `set query=SOA` |
| `server IP_o_NOM` | Canvia el servidor DNS | `server 8.8.8.8` |
| `server` (sense arguments) | Mostra el servidor actual | `server` |
| `set timeout=N` | Estableix el temps d'espera en segons | `set timeout=5` |
| `set retry=N` | Estableix el nombre de reintentos | `set retry=3` |
| `set debug` | Activa la depuració detallada | `set debug` |
| `set nodebug` | Desactiva la depuració detallada | `set nodebug` |
| `exit` o `quit` | Surt del mode interactiu | `exit` |
| `help` | Mostra l'ajuda | `help` |

### 10. Canviar el servidor de consulta

> **Objectiu:** consultar específicament un servidor autoritatiu.
>
> **Resultat esperat:** saps comprovar si la resposta és autoritativa o prové de la memòria cau.

Dins de `nslookup`, canviar servidor permet verificar directament amb els autoritatius:

```bash
$ nslookup
> server ns1.example.com
Default server: ns1.example.com
Address: 198.51.100.1

> set type=A
> example.com
Server:         ns1.example.com
Address:         198.51.100.1

Authoritative answers can be found from:
example.com     nameserver = ns1.example.com.
example.com     nameserver = ns2.example.com.

Name:   example.com
Address: 93.184.216.34
```

Nota que ara la resposta marca "Authoritative answers" en lloc de "Non-authoritative answer".

### 11. Casos d'ús amb `nslookup`

> **Objectiu:** aplicar `nslookup` a diagnòstics reals.
>
> **Resultat esperat:** pots solucionar problemes de resolució.

#### Cas 1: Verificar si un servidor public DNS respon

```bash
$ nslookup
> server 8.8.8.8
> google.com
```

#### Cas 2: Comprovar la resolució inversa (PTR)

```bash
$ nslookup
> set type=PTR
> set querytype=PTR
> 34.216.184.93.in-addr.arpa
```

O més senzill amb la notació de punt invers:

```bash
$ nslookup 93.184.216.34
```

#### Cas 3: Explorar múltiples registres d'un domini

```bash
$ nslookup
> set type=ANY
> example.com
```

---

<a id="fase-4"></a>

## Fase 4. Verificació ràpida amb `host`

Extreu informació essencial de forma concisa.

### 12. Sintaxi de `host`

> **Objectiu:** aprendre la forma més ràpida de consultar DNS.
>
> **Resultat esperat:** pots executar consultes simples en una única comanda.

La sintaxi de `host` és la més senzilla:

```bash
host [opcions] [nom] [@servidor]
```

#### Exemples bàsics:

```bash
# Consultar adreça IPv4
host example.com

# Consultar adreça IPv6
host example.com

# Consultar servidors de noms
host -t NS example.com

# Consultar al servidor 8.8.8.8
host example.com 8.8.8.8

# Resolució inversa
host 93.184.216.34
```

#### Sortida típica:

```bash
$ host example.com
example.com has address 93.184.216.34
example.com has IPv6 address 2606:2800:220:1:248:1893:25c8:1946
example.com mail is handled by 0 mail.example.com.

$ host -t NS example.com
example.com nameserver a.iana-servers.net.
example.com nameserver b.iana-servers.net.
```

### 13. Comparació: `dig` vs `nslookup` vs `host`

> **Objectiu:** escollir l'eina adequada per a cada tasca.
>
> **Resultat esperat:** saps quan usar cadascuna.

| Tasca | Millor eina | Comanda |
|---|---|---|
| Consulta ràpida de domini | `host` | `host example.com` |
| Detall complet de la resposta | `dig` | `dig example.com` |
| Múltiples consultes consecutives | `nslookup` | `nslookup` + `example.com` |
| Explorar jerarquia completa | `dig` | `dig example.com +trace` |
| Verificar DNSSEC | `dig` | `dig example.com +dnssec` |
| Debug iteratiu | `nslookup` | `nslookup` + `set type=...` |
| Resolució inversa ràpida | `host` | `host 93.184.216.34` |

---

<a id="fase-5"></a>

## Fase 5. Consolidació i diagnosi

Aplica les eines a casos reals i diagnòstics.

### 14. Diagnosi de problemes reals

> **Objectiu:** identificar i resoldre problemes comuns de DNS.
>
> **Resultat esperat:** saps tractar incidències de resolució.

#### Problema 1: «Domini no resolt»

**Símptoma:** `dig example.com` retorna `status: NXDOMAIN` (no existeix el domini).

```bash
$ dig example.com
; <<>> DiG 9.18.1 <<>> example.com
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NXDOMAIN, id: 12345
```

**Diagnosi:**

1. Verifica si el domini està registrat correctament.
2. Consulta directament el servidor autoritatiu:
   ```bash
   dig @ns1.example.com example.com
   ```
3. Comprova els servidors de noms:
   ```bash
   dig example.com NS
   ```

#### Problema 2: "Temps d'espera esgotat"

**Símptoma:** `dig` o `nslookup` tarden excessivament o mostren "timeout".

```bash
$ dig example.com
; <<>> DiG 9.18.1 <<>> example.com
;; (...)
;; Query time: 5001 msec  ← Molt lent
```

**Diagnosi:**

1. Verifica si hi ha connexió a Internet:
   ```bash
   ping 8.8.8.8
   ```
2. Canvia a un servidor DNS públic:
   ```bash
   dig @8.8.8.8 example.com
   ```
3. Comprova si el servidor està responent:
   ```bash
   dig @ns1.example.com example.com +timeout=2
   ```

#### Problema 3: "Resposta en cau d'una xarxa anterior"

**Símptoma:** Es rep una resposta que no és autoritativa (`Non-authoritative answer`).

```bash
$ nslookup example.com
Server:         192.168.1.1
Address:        192.168.1.1#53

Non-authoritative answer:
Name:   example.com
Address: 93.184.216.34
```

**Diagnosi:**

La resposta ve de la memòria cau d'un resolutor intermedi, no del servidor autoritatiu. Per obtenir-ne una resposta autoritativa:

```bash
dig @ns1.example.com example.com
```

Comprova el TTL per saber quan expirarà l'entrada de la memòria cau:

```bash
dig example.com +nocmd +noall +answer
```

### 15. Autoavaluació final

> **Objectiu:** validar que has assolit els objectius.

Respon les preguntes següents sense consultar la guia. Comprova les teves respostes amb la pràctica real.

1. **Diferència entre `dig`, `nslookup` i `host`:**
   - Quina eina triaries per a una consulta única ràpida? Per a una auditoria completa?

2. **Jerarquia DNS:**
   - Executa `dig example.com +trace`. Quants passos es mostren fins a arribar a la resposta final?

3. **Consulta autoritativa:**
   - Consulta els servidors de noms de `google.com` amb `dig`. Després, consulta directament a un d'ells per obtenir l'adreça IP de `google.com`. Compara les respostes.

4. **Resolució inversa:**
   - Resol la IP `8.8.8.8` de forma inversa. Quin nom de servidor DNS obté?

5. **TTL i cau:**
   - Consulta el TTL de `google.com` amb `dig +nocmd +noall +answer`. Interpretació: si el caché local expira després del TTL, per quant de temps es manté la informació en memòria?

---

## Fonts i documentació

- [RFC 1034: Domain Names — Concepts and Facilities](https://tools.ietf.org/html/rfc1034)
- [RFC 1035: Domain Names — Implementation and Specification](https://tools.ietf.org/html/rfc1035)
- Manual d'`dig`: `man dig`
- Manual de `nslookup`: `man nslookup`
- Manual de `host`: `man host`
- [ISC BIND — Documentació oficial](https://www.isc.org/bind/)
- Presentació de classe: **AA02_ComandesDNS.pdf**

---

> **Nota:** Aquesta guia acompanya els conceptes teòrics de [Serveis de noms: introducció al DNS](./01_Serveis_De_Noms.md) i prepara per al [projecte de consultoria DNS](./Practiques_i_Examen/01_Practica_Diagnosi_DNS_Unsolved.md).





---

**Navegació:** [← Serveis de noms](./01_Serveis_De_Noms.md) · [↑ Índex](../README.md#ra02-dns) · [Projecte de consultoria DNS →](./Practiques_i_Examen/01_Practica_Diagnosi_DNS_Unsolved.md)

---


