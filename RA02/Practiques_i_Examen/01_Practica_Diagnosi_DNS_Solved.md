![Portada: projecte de consultoria DNS resolt a Zorin OS](../Imatges/Practiques_i_Examen/01_Practica_Diagnosi_DNS_Solved/00-portada-laboratori-dns.png)

---

**Navegació:** [← Comandes DNS](../02_Comandes_DNS.md) · [↑ Índex](../../README.md#ra02-practiques) · [Enunciat de la pràctica →](./02_Practica_Diagnosi_DNS_Unsolved.md)

# Projecte de consultoria DNS — *TechCloud Solutions* (resolució a Zorin OS)

> **Pràctica executada i documentada.** Totes les captures d'aquest document són execucions reals fetes el **1 de desembre de 2026** a la màquina virtual `ZorinClient_BASE` (Zorin OS, `dig` 9.18.39) i, per a la prova mDNS, des de l'equip amfitrió Windows. Els valors (IP, TTL, servidors) són els que es van obtenir aquell dia: si repeteixes la pràctica, alguns canviaran (sobretot els TTL i l'ordre dels registres). Aquest document segueix l'estructura del `guia.md` que cal lliurar.

## Índex

1. [Context i lliurable](#1-context-i-lliurable)
2. [Fase teòrica: píndola formativa](#2-fase-teòrica-píndola-formativa)
3. [Entorn de treball i configuració de xarxa](#3-entorn-de-treball-i-configuració-de-xarxa)
4. [Part A. Diagnosi amb `dig`](#4-part-a-diagnosi-amb-dig)
5. [Part B. `nslookup` en mode interactiu](#5-part-b-nslookup-en-mode-interactiu)
6. [Part C. Resolució local amb mDNS](#6-part-c-resolució-local-amb-mdns)
7. [Taula resum de resultats](#7-taula-resum-de-resultats)
8. [Fonts i eines consultades](#8-fonts-i-eines-consultades)
9. [Rúbrica d'avaluació](#9-rúbrica-davaluació)

---

## 1. Context i lliurable

Com a tècnics en pràctiques de **TechCloud Solutions**, auditem la resolució de noms per al client **Innovació Tecnològica del Maresme S.L.** El projecte té dues fases: una píndola formativa (teoria) i una auditoria amb eines CLI (pràctica).

**Lliurament a Moodle:** `Cognoms_Nom_Practica_DNS_Comandes.zip`, que conté el `guia.md` amb:

- l'enllaç al vídeo de la píndola formativa (YouTube, Vimeo o Google Drive amb permisos oberts);
- les captures de les **6 comandes** (`dig` ×4 i `nslookup` ×2) i de les proves **mDNS**;
- les respostes analítiques de cada punt;
- la comprovació de les dues interfícies de xarxa (`ip a`);
- l'apartat de fonts i eines consultades (incloent-hi l'ús d'IA generativa).

## 2. Fase teòrica: píndola formativa

**Enllaç al vídeo:** `[ENLLAÇ AL VÍDEO — 5 a 10 minuts]`

> El vídeo és individual i no es pot generar automàticament: cada alumne/a l'ha d'enregistrar amb la seva veu, recolzant-se en el mapa conceptual. A continuació hi ha el guió de continguts mínims que ha de cobrir.

| Bloc del vídeo | Idees clau que cal explicar | Temps orientatiu |
|---|---|---|
| **Què és el DNS** | Traduir noms (`tecnocampus.cat`) a IP (`108.157.113.59`) i a l'inrevés. Base distribuïda, jeràrquica i amb memòria cau. Exemple: navegador → resolutor → resposta. | 1 min |
| **Gestió de dominis** | Registrador acreditat (*registrar*) → registre (*registry*, p. ex. Fundació puntCAT per a `.cat`). Comprovar disponibilitat, contractar per anys, indicar els servidors NS, renovar. WHOIS. | 1 min |
| **Arquitectura** | Client (*stub resolver*), resolutor recursiu, servidors arrel, servidors TLD, servidors autoritatius. Registres A, AAAA, NS, SOA, MX, CNAME, PTR, TXT. | 1,5 min |
| **Jerarquia en arbre** | Arrel `.` → TLD (`.cat`, `.com`) → domini (`tecnocampus`) → subdominis. FQDN acabat en punt. | 1 min |
| **Resolució recursiva vs. iterativa** | El client demana una resposta completa al resolutor (recursiva). El resolutor pregunta pas a pas a l'arrel, al TLD i a l'autoritatiu (iterativa). TTL i memòria cau. | 1,5 min |
| **Tipus de zones** | Directa (nom → IP) vs. inversa (`in-addr.arpa`, IP → nom, PTR). Primària (editable, origen del SOA) vs. secundària (còpia per transferència AXFR/IXFR segons el `serial`). | 1,5 min |
| **mDNS** | Resolució `.local` sense servidor: consulta multicast a `224.0.0.251` / `ff02::fb`, port **UDP 5353**. Avahi (Linux), Bonjour (macOS), Windows 10/11. | 1 min |

## 3. Entorn de treball i configuració de xarxa

### Configuració aplicada

| Interfície | Mode a VirtualBox | Configuració a Zorin |
|---|---|---|
| Adaptador 1 → `enp0s3` | **NAT** | DHCP de VirtualBox (`10.0.2.15/24`), ruta per defecte i DNS. |
| Adaptador 2 → `enp0s8` | **Adaptador pont** sobre el Wi-Fi de l'amfitrió | **IP estàtica `10.33.1.210/16`**, sense porta d'enllaç ni DNS. |

L'adreça estàtica s'ha triat dins de la xarxa real de l'amfitrió (`10.33.0.0/16`, porta d'enllaç `10.33.0.1`), després de comprovar que no responia cap equip. Ordres utilitzades:

```powershell
# A l'amfitrió (VM engegada): adaptador 2 en mode pont
VBoxManage controlvm ZorinClient_BASE nic2 bridged "Intel(R) Wi-Fi 6E AX211 160MHz"
```

```bash
# A Zorin: IP estàtica a enp0s8 sense ruta per defecte (Internet continua per la NAT)
nmcli connection modify "Conexión cableada 1" connection.id enp0s8-pont \
  ipv4.method manual ipv4.addresses 10.33.1.210/16 \
  ipv4.gateway "" ipv4.dns "" ipv4.never-default yes ipv6.method link-local
nmcli connection up enp0s8-pont
```

> `ipv4.never-default yes` és important: si `enp0s8` també tingués porta d'enllaç, hi hauria dues rutes per defecte i les consultes DNS podrien sortir per la interfície equivocada.

### Comprovació (`ip a`) després de reiniciar

![Sortida de hostname, ip a, ip route i resolvectl dns a Zorin després de reiniciar: enp0s3 10.0.2.15/24 (NAT) i enp0s8 10.33.1.210/16 estàtica](../Imatges/Practiques_i_Examen/01_Practica_Diagnosi_DNS_Solved/01-ip-a-interficies-zorin.png)

| Element | Valor observat | Interpretació |
|---|---|---|
| Nom d'equip | `user1-VirtualBox` | És el nom que s'anunciarà per mDNS com `user1-VirtualBox.local`. |
| `enp0s3` | `10.0.2.15/24` `dynamic`, porta d'enllaç `10.0.2.2` | Adaptador 1 en **NAT**: sortida a Internet per a les consultes DNS. |
| `enp0s8` | `10.33.1.210/16`, `valid_lft forever` | Adaptador 2 en **pont**: IP **estàtica** (no hi ha `dynamic`), a la mateixa xarxa que la resta d'equips. |
| Rutes | `default via 10.0.2.2 dev enp0s3` i `10.33.0.0/16 dev enp0s8` | Una sola ruta per defecte, per la NAT. |
| DNS de l'enllaç | `8.8.8.8`, `8.8.4.4` a `enp0s3`; cap a `enp0s8` | Servidors que `systemd-resolved` fa servir per sota del resolutor local `127.0.0.53`. |

La captura és posterior a un reinici de la VM: la configuració es manté.

## 4. Part A. Diagnosi amb `dig`

### Comanda 1 — Registre A

```bash
dig tecnocampus.cat A
```

![dig tecnocampus.cat A: quatre registres A 108.157.113.59, .83, .8 i .90 amb TTL 2, servidor 127.0.0.53](../Imatges/Practiques_i_Examen/01_Practica_Diagnosi_DNS_Solved/02-dig-a-tecnocampus.png)

| Dada demanada | Valor | On es llegeix |
|---|---|---|
| IP de resposta | `108.157.113.59`, `108.157.113.83`, `108.157.113.8`, `108.157.113.90` | `ANSWER SECTION` (4 registres A) |
| TTL | `2` segons | Segona columna de l'`ANSWER SECTION` |
| Servidor que respon | `127.0.0.53#53` (UDP) | Línia `;; SERVER:` |

**Anàlisi.** El domini resol a **quatre adreces** del mateix bloc `108.157.113.0/24`, que pertany a la xarxa de distribució (CDN) **Amazon CloudFront** (ho confirma la Comanda 4). Tenir diverses IP permet repartir la càrrega i donar redundància.

El **TTL** que es veu (2 s) és el temps que *queda* a la memòria cau del resolutor, no el TTL original. Una consulta directa a l'autoritatiu (vegeu la [comprovació addicional](#comprovació-addicional-flag-aa-amb-dig)) mostra que el TTL configurat és de **60 s**: un valor curt, típic de CDN, perquè els canvis d'IP es propaguin ràpidament. El `Query time: 0 msec` confirma que la resposta venia de la memòria cau.

El servidor `127.0.0.53` **no és un servidor DNS extern**: és el resolutor local de `systemd-resolved`, que reenvia les consultes a `8.8.8.8`/`8.8.4.4` (vegeu `resolvectl dns`). Els *flags* `qr rd ra` i l'absència d'`aa` indiquen que és una resposta recursiva i **no autoritativa**.

### Comanda 2 — Servidors de noms (NS)

```bash
dig tecnocampus.cat NS
```

![dig tecnocampus.cat NS: ns-1689.awsdns-19.co.uk, ns-1071.awsdns-05.org, ns-130.awsdns-16.com i ns-535.awsdns-02.net](../Imatges/Practiques_i_Examen/01_Practica_Diagnosi_DNS_Solved/03-dig-ns-tecnocampus.png)

**Servidors autoritatius del domini:**

| Servidor de noms | TLD |
|---|---|
| `ns-1689.awsdns-19.co.uk` | `.co.uk` |
| `ns-1071.awsdns-05.org` | `.org` |
| `ns-130.awsdns-16.com` | `.com` |
| `ns-535.awsdns-02.net` | `.net` |

**Anàlisi.** La zona `tecnocampus.cat` està allotjada a **Amazon Route 53** (noms `awsdns-*`). Route 53 reparteix els quatre servidors en **quatre TLD diferents** perquè una incidència en un TLD no deixi el domini sense resolució. El TTL de 7142 s (≈2 h) és més llarg que el dels registres A perquè la delegació canvia molt poc.

> L'enunciat posa com a exemple `a9-66.akam.net` (Akamai). Els servidors **reals** obtinguts el dia de la prova són els de Route 53: cal treballar sempre amb el resultat propi.

### Comanda 3 — Registre SOA

```bash
dig tecnocampus.cat SOA
```

![dig tecnocampus.cat SOA: ns-1071.awsdns-05.org. awsdns-hostmaster.amazon.com. 1 7200 900 1209600 86400](../Imatges/Practiques_i_Examen/01_Practica_Diagnosi_DNS_Solved/04-dig-soa-tecnocampus.png)

Resposta: `ns-1071.awsdns-05.org. awsdns-hostmaster.amazon.com. 1 7200 900 1209600 86400`

| Camp SOA | Valor | Significat |
|---|---|---|
| `mname` (servidor primari) | `ns-1071.awsdns-05.org.` | Servidor que consta com a origen de la zona. |
| **`rname` (correu de l'administrador)** | `awsdns-hostmaster.amazon.com.` → **`awsdns-hostmaster@amazon.com`** | El primer punt substitueix l'`@`. |
| **`serial`** | **`1`** | Versió de la zona. |
| `refresh` | `7200` s (2 h) | Cada quant un secundari comprova si hi ha canvis. |
| `retry` | `900` s (15 min) | Reintent si el `refresh` falla. |
| `expire` | `1209600` s (14 dies) | Quan un secundari deixa de respondre si no contacta amb el primari. |
| `minimum` | `86400` s (1 dia) | TTL de la memòria cau negativa (respostes NXDOMAIN). |

**Anàlisi.** El correu és el genèric d'Amazon, no un de Tecnocampus: és el valor per defecte de Route 53. El **serial = 1** també és característic de Route 53, que no utilitza transferències de zona clàssiques entre primari i secundari (replica les dades internament) i, per tant, no incrementa aquest número. En un BIND tradicional, el serial se sol escriure amb format `AAAAMMDDnn` i s'ha d'incrementar a cada canvi perquè els secundaris el detectin.

### Comanda 4 — Resolució inversa (PTR)

```bash
dig -x 108.157.113.59
```

![dig -x 108.157.113.59: PTR server-108-157-113-59.mad56.r.cloudfront.net](../Imatges/Practiques_i_Examen/01_Practica_Diagnosi_DNS_Solved/05-dig-x-ptr-108-157-113-59.png)

| Dada | Valor |
|---|---|
| Nom consultat | `59.113.157.108.in-addr.arpa.` (IP invertida + `in-addr.arpa`) |
| Tipus | `PTR` |
| Nom resolt | `server-108-157-113-59.mad56.r.cloudfront.net.` |
| TTL | `13363` s |

**Anàlisi.** La IP **no torna a `tecnocampus.cat`**, sinó a un servidor de **Amazon CloudFront**. La zona inversa la gestiona qui té assignat el bloc d'adreces (Amazon), no el propietari del domini. L'etiqueta `mad56` indica un punt de presència (*edge location*) de Madrid, el més proper a l'usuari. Conclusió: el web de Tecnocampus se serveix a través d'una CDN i, per tant, la resolució directa i la inversa **no són simètriques**, cosa habitual en serveis allotjats al núvol.

## 5. Part B. `nslookup` en mode interactiu

Sessió completa executada:

```text
$ nslookup
> set type=A
> tecnocampus.cat
> server ns-1689.awsdns-19.co.uk
> tecnocampus.cat
> exit
```

### Comanda 5 — Consulta no autoritativa

![nslookup interactiu: Server 127.0.0.53 i Non-authoritative answer amb les quatre IP de tecnocampus.cat](../Imatges/Practiques_i_Examen/01_Practica_Diagnosi_DNS_Solved/06-nslookup-no-autoritatiu.png)

**Resposta:** `Server: 127.0.0.53` i, sota **`Non-authoritative answer:`**, les quatre adreces `108.157.113.83`, `.59`, `.8` i `.90`.

**Per què és no autoritativa?** El servidor que respon (`127.0.0.53`, i darrere seu `8.8.8.8`) **no és responsable de la zona** `tecnocampus.cat`: no en té el fitxer de zona ni consta als registres NS. Actua com a **resolutor recursiu**, obté la dada dels servidors autoritatius i la retorna des de la seva **memòria cau**. Per això el valor pot estar lleugerament desactualitzat (fins que caduqui el TTL). Tècnicament, la capçalera de la resposta no porta el bit **AA** (*Authoritative Answer*).

### Comanda 6 — Consulta directa al servidor autoritatiu

![nslookup: server ns-1689.awsdns-19.co.uk (205.251.198.153) i resposta amb les quatre IP sense l'avís Non-authoritative answer](../Imatges/Practiques_i_Examen/01_Practica_Diagnosi_DNS_Solved/07-nslookup-servidor-autoritatiu.png)

Amb `server ns-1689.awsdns-19.co.uk` el servidor per defecte passa a ser `205.251.198.153#53` (també mostra l'adreça IPv6 `2600:9000:5306:9900::1`).

| Aspecte | Comanda 5 (resolutor) | Comanda 6 (autoritatiu) |
|---|---|---|
| Servidor | `127.0.0.53` | `ns-1689.awsdns-19.co.uk` (`205.251.198.153`) |
| Avís | `Non-authoritative answer:` | **Desapareix** |
| IP obtingudes | les 4 mateixes | les 4 mateixes (en un altre ordre) |
| Origen de la dada | memòria cau | fitxer de zona del servidor responsable |

**Conclusió:** l'indicador *no autoritatiu* **ha desaparegut**, perquè ara respon un servidor que figura als registres NS de la zona. Les IP coincideixen, però l'**ordre canvia** (*round robin*): el servidor rota els registres a cada resposta per repartir la càrrega.

### Comprovació addicional: flag `aa` amb `dig`

Per confirmar-ho amb `dig`, es pot preguntar directament a l'autoritatiu, sense recursió:

```bash
dig @ns-1689.awsdns-19.co.uk tecnocampus.cat A +norecurse
```

![dig a ns-1689.awsdns-19.co.uk amb flags qr aa, TTL 60 i secció AUTHORITY amb els quatre NS](../Imatges/Practiques_i_Examen/01_Practica_Diagnosi_DNS_Solved/08-dig-autoritatiu-flag-aa.png)

- *Flags* `qr aa`: apareix **`aa`** (*Authoritative Answer*) i desapareix `ra` (aquest servidor no fa recursió).
- **TTL = 60**: el valor original configurat a la zona (la Comanda 1 mostrava el temps restant a la memòria cau).
- `AUTHORITY SECTION` amb els 4 NS i TTL `172800` (2 dies).

## 6. Part C. Resolució local amb mDNS

### Preparació d'Avahi

En una primera prova (amb l'adaptador 2 encara en mode només amfitrió), Windows va resoldre `user1-VirtualBox.local` a **`10.0.2.15`**, l'adreça NAT del Zorin, i el `ping` va fallar per temps d'espera. La resolució mDNS havia funcionat, però Avahi anuncia el nom per **totes** les interfícies i l'altre equip va rebre una adreça que no és accessible des de fora de la VM. Lliçó: **un `ping` sense resposta no demostra que mDNS falli**; cal mirar a quina IP s'ha resolt.

Per evitar-ho, s'ha limitat Avahi a la interfície de laboratori i s'ha instal·lat `avahi-utils` (per a `avahi-resolve-host-name`):

```bash
sudo sh -c 'sed -i -e "/allow-interfaces=/c allow-interfaces=enp0s8" /etc/avahi/avahi-daemon.conf \
  && grep -n allow-interfaces /etc/avahi/avahi-daemon.conf \
  && systemctl restart avahi-daemon && apt-get install -y avahi-utils'
```

![Configuració d'Avahi: línia 27 allow-interfaces=enp0s8, reinici d'avahi-daemon i instal·lació d'avahi-utils](../Imatges/Practiques_i_Examen/01_Practica_Diagnosi_DNS_Solved/11-avahi-allow-interfaces-i-avahi-utils.png)

### Comprovació a l'equip Zorin

```bash
hostname
systemctl is-active avahi-daemon
grep -n allow-interfaces /etc/avahi/avahi-daemon.conf
avahi-resolve-host-name -4 $(hostname).local
ping -c 3 $(hostname).local
ip -br a
```

![Zorin: hostname user1-VirtualBox, avahi-daemon active, allow-interfaces=enp0s8, avahi-resolve-host-name i ping resolen 10.33.1.210](../Imatges/Practiques_i_Examen/01_Practica_Diagnosi_DNS_Solved/09-mdns-hostname-avahi-zorin.png)

- `hostname` → **`user1-VirtualBox`**, que s'anuncia com a `user1-VirtualBox.local`.
- `avahi-daemon` → **`active`**, limitat a `enp0s8` (`allow-interfaces=enp0s8`).
- `avahi-resolve-host-name` → **`user1-VirtualBox.local 10.33.1.210`**: només s'anuncia l'adreça de la xarxa en pont.

### Prova des d'un altre equip de la xarxa (amfitrió Windows)

Des de l'amfitrió Windows (`10.33.1.10`, mateixa xarxa Wi-Fi a la qual està connectat el pont):

```powershell
ping -4 -n 3 user1-VirtualBox.local
ping -4 -n 3 10.33.1.210
```

![Windows 10.33.1.10: ping a user1-VirtualBox.local resol 10.33.1.210 i respon 3 de 3; ping per IP també correcte](../Imatges/Practiques_i_Examen/01_Practica_Diagnosi_DNS_Solved/10-mdns-ping-des-de-windows.png)

**Resultat:** Windows resol `user1-VirtualBox.local` → **`10.33.1.210`** sense cap servidor DNS ni entrada al fitxer `hosts`, i el `ping` respon **3/3 (0 % pèrdues)**. La prova s'ha repetit després de reiniciar el Zorin amb el mateix resultat.

### Anàlisi: funcionament de mDNS

1. Un equip vol resoldre `nom.local` i, com que el domini `.local` està reservat per a mDNS (RFC 6762), **no** pregunta a cap servidor DNS.
2. Envia la consulta en **multicast** a `224.0.0.251` (IPv4) o `ff02::fb` (IPv6), al **port UDP 5353**, amb el mateix format de missatge que el DNS.
3. Tots els equips del segment reben la pregunta; **només el que té aquest nom respon** amb la seva IP (sovint també en multicast, perquè els altres l'actualitzin a la memòria cau).
4. Cada equip és **autoritatiu dels seus propis noms**; abans d'utilitzar-ne un, en comprova la unicitat (*probing*).

**Avantatges** en entorns sense servidor DNS: configuració zero (*zero-conf*), cap infraestructura que mantenir, els noms segueixen sent vàlids encara que les IP canviïn per DHCP, i és ideal per a xarxes domèstiques, laboratoris o impressores. **Limitacions:** el multicast no travessa encaminadors (només funciona dins del segment), no escala a xarxes grans i no té autenticació.

## 7. Taula resum de resultats

| # | Comanda | Resultat clau |
|---|---|---|
| 1 | `dig tecnocampus.cat A` | 4 IP `108.157.113.{59,83,8,90}`, TTL 2 s (cau), servidor `127.0.0.53` |
| 2 | `dig tecnocampus.cat NS` | 4 NS de Route 53 (`awsdns`) en `.co.uk`, `.org`, `.com`, `.net` |
| 3 | `dig tecnocampus.cat SOA` | rname `awsdns-hostmaster@amazon.com`, serial `1` |
| 4 | `dig -x 108.157.113.59` | PTR `server-108-157-113-59.mad56.r.cloudfront.net` |
| 5 | `nslookup` (resolutor) | `Non-authoritative answer` (resposta des de memòria cau) |
| 6 | `nslookup` + `server ns-1689…` | Sense l'avís no autoritatiu; mateixes IP, ordre rotat |
| C | mDNS | `user1-VirtualBox.local` → `10.33.1.210` (pont) des de Windows, 0 % pèrdues |

## 8. Fonts i eines consultades

- **Eines:** Zorin OS amb `dig` (BIND 9.18.39), `nslookup`, `ip`, `nmcli`, `resolvectl`, `systemctl`, Avahi i `avahi-utils`; Windows `ping`; Oracle VirtualBox (`VBoxManage`).
- **Ús d'IA generativa:** aquesta resolució s'ha elaborat amb **Claude (Anthropic)** a Claude Code, que va executar les comandes a la VM, va capturar les pantalles i va redactar l'anàlisi; el contingut s'ha revisat contrastant-lo amb les fonts següents. Si l'alumnat fa servir IA, ha d'indicar l'eina i, si es pot, l'enllaç a la conversa.
- **Documentació:**
  - [RFC 1034 — Domain Names: Concepts and Facilities](https://www.rfc-editor.org/rfc/rfc1034)
  - [RFC 1035 — Domain Names: Implementation and Specification](https://www.rfc-editor.org/rfc/rfc1035)
  - [RFC 6762 — Multicast DNS](https://www.rfc-editor.org/rfc/rfc6762)
  - [Amazon Route 53 — registres NS i SOA d'una zona allotjada](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/SOA-NSrecords.html)
  - `man dig`, `man nslookup`, `man avahi-daemon.conf`
  - Materials del mòdul: [Serveis de noms](../01_Serveis_De_Noms.md) i [Comandes DNS](../02_Comandes_DNS.md)

## 9. Rúbrica d'avaluació

| Criteri | Descripció | Puntuació |
|---|---|---|
| **Píndola formativa en vídeo** | Claredat expositiva, rigor tècnic (jerarquia, registres, zones, TTL, SOA, mDNS), mapa conceptual visual i adaptació del llenguatge al client (5–10 min). | 3 punts (30 %) |
| **Auditoria de diagnosi amb CLI** | Execució correcta de les 4 comandes `dig` i les 2 consultes `nslookup`. Anàlisi de registres, IP, TTL, servidors autoritatius i justificació de les respostes no autoritatives. | 4 punts (40 %) |
| **Proves de resolució local (mDNS)** | Demostració pràctica entre equips i explicació del funcionament de mDNS i el seu port. | 2 punts (20 %) |
| **Format, documentació i claredat** | Estructura del `guia.md`, captures, configuració de xarxa, redacció tècnica i declaració de fonts/eines. | 1 punt (10 %) |

**Total: 10 punts.**

---

**Navegació:** [← Comandes DNS](../02_Comandes_DNS.md) · [↑ Índex](../../README.md#ra02-practiques) · [Enunciat de la pràctica →](./02_Practica_Diagnosi_DNS_Unsolved.md)
