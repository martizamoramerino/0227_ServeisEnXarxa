<!-- IMATGE 00 — PROMPT: Crea una portada horitzontal original per a la Tasca 09 del Projecte Intermodular de 2n SMX. Inclou el títol «Tasca 09 · Instal·lant un servidor de noms» i el subtítol «MP 0227 · Serveis de xarxa · RA2 · Projecte 4». Representa una petita agència (Digicore) amb servidors de desenvolupament, base de dades i gestió interna que passen d'identificar-se per adreces IP a identificar-se per noms, amb un servidor DNS primari i un de secundari sincronitzats. Utilitza una paleta blau fosc i cian coherent amb les altres portades del repositori. No incloguis adreces IP, sortides de terminal ni configuracions concretes. Desa-la com a ../Imatges/Practiques_i_Examen/04_Tasca09_DNS/00-portada-tasca09-dns.png. -->
![Portada: Tasca 09 · Instal·lant un servidor de noms](../Imatges/Practiques_i_Examen/04_Tasca09_DNS/00-portada-tasca09-dns.png)

---

**Navegació:** [← Servidor BIND9](./03_DNS_Bind_Linux.md) · [↑ Índex](../../README.md#ra02-practiques)
# Tasca 09 · Instal·lant un servidor de noms

> **MP 0227 · Serveis de xarxa · 2n SMX · RA2 · Projecte Intermodular 4**

Implantaràs des de zero el servei DNS intern de l'agència **Digicore**. Amb BIND9 a Ubuntu Server configuraràs un servidor **primari** per al domini `digicore-XX.test`, amb zona directa, zona inversa, registres coherents i un reenviador per a les consultes externes. A més, el teu servidor allotjarà la **zona secundària** del domini d'un company o companya de l'equip. Ho demostraràs des d'un client Zorin i ho documentaràs al repositori de GitHub del Projecte Intermodular.

Aquest document desplega l'enunciat oficial [Tasca09-DNS.md](https://github.com/SMX-ProjecteIntermodular/Projecte4/blob/main/activitats/Tasca09-DNS.md) del Projecte 4 amb fases de treball, punts de control i evidències. **No en substitueix les condicions**: si hi ha cap diferència, prevalen l'enunciat del projecte i les indicacions del professorat. Per a la sintaxi de BIND9, consulta la [pràctica guiada de servidor DNS amb BIND9](./03_DNS_Bind_Linux.md).

## Ruta de treball

| Fase | Apartats | Què aconseguiràs? |
|---|---|---|
| **[Fase 1. Preparació](#fase-1)** | 1–3 | VM preparada, dades del laboratori planificades i còpies de seguretat |
| **[Fase 2. Servei i reenviament](#fase-2)** | 4–5 | BIND9 actiu, accés restringit i consultes externes resoltes |
| **[Fase 3. Zones primàries](#fase-3)** | 6–8 | Zona directa i inversa de `digicore-XX.test` validades i consultables |
| **[Fase 4. Client](#fase-4)** | 9–10 | Client que fa servir el teu DNS i proves interpretades |
| **[Fase 5. Treball en equip](#fase-5)** | 11–13 | Transferència autoritzada, zona secundària i actualització comprovada |
| **[Fase 6. Lliurament](#fase-6)** | 14–15 | Incidències documentades i carpeta `tasca09` publicada |

> [!TIP]
> Treballa i documenta alhora. Cada apartat té un **objectiu** i un **resultat esperat**: si reprens la feina, comprova'ls per saber des d'on continuar.

## Índex

- **Presentació:** [El cas Digicore](#presentació-de-lactivitat) · [El vostre repte](#el-vostre-repte) · [Durada](#durada-de-lactivitat) · [Objectius](#objectius-específics-de-lactivitat) · [Competències i criteris](#competències-resultats-daprenentatge-i-criteris-davaluació) · [Semàfor d'ús de la IA](#semàfor-dús-de-la-ia)
- **Preparació:** [Objectius i resultats esperats](#objectius-i-resultats-esperats) · [Criteris i evidències](#criteris-i-evidències) · [Convencions](#convencions-de-lenunciat) · [Requisits previs](#requisits-previs)
- **[Fase 1 — Preparació](#fase-1):** [1. Preparar la màquina virtual](#1-preparar-la-màquina-virtual) · [2. Planificar l'adreçament i el domini](#2-planificar-ladreçament-i-el-domini) · [3. Conservar l'estat inicial](#3-conservar-lestat-inicial)
- **[Fase 2 — Servei i reenviament](#fase-2):** [4. Instal·lar BIND9](#4-installar-bind9) · [5. Configurar opcions i reenviador](#5-configurar-opcions-i-reenviador)
- **[Fase 3 — Zones primàries](#fase-3):** [6. Declarar les zones](#6-declarar-les-zones) · [7. Escriure les zones directa i inversa](#7-escriure-les-zones-directa-i-inversa) · [8. Validar i consultar el servidor](#8-validar-i-consultar-el-servidor)
- **[Fase 4 — Client](#fase-4):** [9. Configurar el DNS del client](#9-configurar-el-dns-del-client) · [10. Provar des del client](#10-provar-des-del-client)
- **[Fase 5 — Treball en equip](#fase-5):** [11. Acordar la transferència](#11-acordar-la-transferència) · [12. Configurar la zona secundària](#12-configurar-la-zona-secundària) · [13. Comprovar una actualització](#13-comprovar-una-actualització)
- **[Fase 6 — Lliurament](#fase-6):** [14. Documentar les incidències](#14-documentar-les-incidències) · [15. Publicar la carpeta tasca09](#15-publicar-la-carpeta-tasca09)
- **Consulta i ajuda:** [Errors freqüents](#errors-freqüents-durant-la-tasca) · [Material de suport i fonts](#material-de-suport-i-fonts)

---

## Presentació de l'activitat

Després de l'experiència de formació, els clients de **Digicore** estan satisfets amb la nostra feina i ens encarreguen la implantació des de zero dels seus serveis de DNS interns.

Actualment, l'agència fa servir adreces IP per accedir als seus servidors de desenvolupament, bases de dades i eines de gestió interna. Aquest mètode dificulta el treball diari:

| Problema actual | Conseqüència | Què hi aporta el DNS? |
|---|---|---|
| **Usabilitat deficient** | Els empleats han de memoritzar o buscar adreces com `192.168.10.25`. | Noms fàcils de recordar, com `db.digicore-XX.test`. |
| **Manteniment feixuc** | Quan un servidor canvia d'IP, cal revisar totes les aplicacions que hi accedeixen. | Només cal modificar el registre a la zona. |
| **Identificació dels serveis** | Una IP no diu quin servei ofereix l'equip. | El nom identifica el recurs i la seva funció. |

La nostra missió és implementar un sistema DNS intern perquè els equips de l'agència localitzin els serveis per nom.

### El vostre repte

Utilitzareu **BIND9** per instal·lar i configurar un servidor DNS **primari** en un sistema Linux. Creareu:

- Una **zona directa**, per resoldre noms a adreces IP.
- Una **zona inversa**, per consultar el nom associat a una IP.

Per a la prova de concepte, usareu el domini **`digicore-XX.test`**, on `XX` és el vostre número de llista. A més, cada servidor allotjarà una **zona secundària** del domini d'un company o companya de l'equip.

> [!IMPORTANT]
> **Pas previ:** prepareu un Ubuntu Server amb **4 GB de RAM** i **20 GB de disc**. La màquina virtual tindrà **dues interfícies**: una en **adaptador pont** i una segona en **host-only**. El professorat indicarà els paràmetres de xarxa a l'inici del repte. Instal·leu **BIND9** i el servei **SSH** per administrar el servidor i copiar els fitxers de configuració al vostre repositori de GitHub.

### Durada de l'activitat

La durada prevista és de **8 hores a classe**. Caldrà dedicar el temps de treball autònom necessari a repassar conceptes i completar la documentació.

| Bloc | Fases | Dedicació orientativa a classe |
|---|---|---|
| Preparació, servei i reenviament | 1–2 | 1,5 h |
| Zones primàries i validació | 3 | 2,5 h |
| Client i proves | 4 | 1 h |
| Transferències amb l'equip | 5 | 2 h |
| Incidències i revisió del lliurament | 6 | 1 h |

La distribució és una orientació per organitzar-te; el lliurament es completa en temps autònom.

### Objectius específics de l'activitat

- Instal·lar i configurar un servidor DNS amb BIND9 que resolgui **noms interns** i **consultes externes**, utilitzant zones directa i inversa, registres coherents i un reenviador.
- Coordinar-se amb l'equip per configurar **zones primàries i secundàries**, autoritzar transferències i comprovar que les còpies de zona es poden consultar.
- **Verificar** el funcionament des del client, **diagnosticar** incidències de manera sistemàtica i **documentar** la configuració, les proves i les solucions amb evidències pròpies.

### Competències, resultats d'aprenentatge i criteris d'avaluació

**Competències treballades**

- **f)** Instal·lar, configurar i mantenir serveis multiusuari, aplicacions i dispositius compartits en un entorn de xarxa local, atenent les necessitats i els requeriments especificats.
- **g)** Realitzar proves funcionals en sistemes microinformàtics i xarxes locals, localitzant i diagnosticant disfuncions per comprovar i ajustar-ne el funcionament.

**Resultat d'aprenentatge:** 0227RA2. Instal·la serveis de resolució de noms, descrivint-ne les característiques i aplicacions.

| Criteri | Descripció | On es treballa |
|---|---|---|
| **2.4** | Instal·la un servei jeràrquic de resolució de noms. | [§§4, 6–8](#fase-2) |
| **2.5** | Prepara el servei per emmagatzemar les respostes procedents de servidors de xarxes públiques i servir-les als equips de la xarxa local. | [§5](#5-configurar-opcions-i-reenviador) |
| **2.6** | Afegeix registres de noms corresponents a una zona nova, amb opcions relatives a servidors de correu i àlies. | [§7](#7-escriure-les-zones-directa-i-inversa) |
| **2.7** | Treballa en grup per realitzar transferències de zona entre dos o més servidors. | [§§11–13](#fase-5) |
| **2.8** | Comprova el funcionament correcte del servidor. | [§§8, 10, 13](#8-validar-i-consultar-el-servidor) |

**Continguts:** C2. Instal·lació de serveis de resolució de noms — 2.1 Sistemes de noms plans i jeràrquics · 2.2 Zones primàries i secundàries. Transferències de zona. Tipus de registres.

**Capacitats clau:** autonomia · organització del treball · treball en equip · innovació · resolució de problemes · responsabilitat · relació interpersonal.

### Semàfor d'ús de la IA

> [!WARNING]
> 🟠 **L'ús de la IA està permès parcialment o amb restriccions.**

Se'n permet l'ús com a eina de suport per millorar la redacció dels informes, fer cerques preliminars d'informació, estructurar idees o explicar conceptes teòrics complexos.

**Condicions:**

- Cal processar, entendre i **validar a les vostres màquines** tot resultat rebut.
- Està totalment prohibit copiar l'enunciat al xat i lliurar la resposta generada sense treball propi ni anàlisi crítica.
- No es permet lliurar configuracions, explicacions o captures alienes com si fossin pròpies.
- Si utilitzeu IA, indiqueu al `README.md` **per a què** l'heu fet servir i **com heu comprovat** el resultat.
- Durant l'**avaluació pràctica individual**, la IA **no està permesa**. L'únic material de suport és el full manuscrit indicat.

---

## Preparació

### Objectius i resultats esperats

- [ ] Ubuntu Server amb 4 GB de RAM, 20 GB de disc, adaptador pont i adaptador host-only.
- [ ] IP del servidor estable a la xarxa pont, segons les indicacions del professorat.
- [ ] BIND9 i SSH instal·lats, actius i habilitats.
- [ ] Consultes i recursió limitades a la xarxa del laboratori.
- [ ] Reenviador configurat i una consulta externa resolta pel teu servidor.
- [ ] Zona directa `digicore-XX.test` amb SOA, NS, A, CNAME i MX coherents.
- [ ] Zona inversa amb els PTR dels equips publicats.
- [ ] `named-checkconf` i `named-checkzone` sense errors.
- [ ] Client Zorin que utilitza el teu DNS i proves interpretades.
- [ ] Transferència de la teva zona autoritzada només al secundari del company.
- [ ] Zona secundària del company descarregada i consultable al teu servidor.
- [ ] Actualització del primari comprovada al secundari pel número de sèrie.
- [ ] Carpeta `tasca09` amb `README.md`, `config/` i `captures/` publicada al GitHub.

### Criteris i evidències

Fes servir aquesta taula per comprovar que el lliurament conté evidències de tots els apartats avaluats. Els resultats han de ser els **de la teva pràctica**, no valors ni captures dels exemples.

| Criteri | On preparar-lo | Evidència que has d'incloure o explicar |
|---|---|---|
| Entorn i adreçament | [§§1–2](#1-preparar-la-màquina-virtual) | Recursos de la VM, dos adaptadors, interfícies identificades i taula d'adreçament pròpia. |
| Instal·lació del servei (2.4) | [§4](#4-installar-bind9) | BIND9 i SSH actius i habilitats; versió identificada. |
| Reenviador i memòria cau (2.5) | [§5](#5-configurar-opcions-i-reenviador) | `named.conf.options` amb ACL, recursió limitada i reenviador; consulta externa al teu DNS. |
| Zona directa (2.6) | [§§6–7](#6-declarar-les-zones) | Fitxer de zona amb SOA, NS, A, CNAME i MX; validació sense errors. |
| Zona inversa | [§§6–7](#6-declarar-les-zones) | Nom `in-addr.arpa` correcte i PTR coherents amb els registres A. |
| Validació i servei (2.8) | [§8](#8-validar-i-consultar-el-servidor) | `named-checkconf`, `named-checkzone` de cada zona, estat del servei i consultes A, CNAME, MX i PTR. |
| Client | [§§9–10](#fase-4) | DNS del client, consulta explícita i consulta habitual diferenciades i interpretades. |
| Transferències en equip (2.7) | [§§11–13](#fase-5) | `allow-transfer` restringit, zona secundària declarada, còpia consultable i serial actualitzat. |
| Diagnosi | [§14](#14-documentar-les-incidències) | Incidències amb símptoma, hipòtesi, prova, resultat, correcció i comprovació final. |
| Documentació i publicació | [§15](#15-publicar-la-carpeta-tasca09) | `README.md`, `config/`, `captures/`, taula de comprovacions, fonts i declaració d'ús de la IA. |

### Convencions de l'enunciat

**`XX` és el teu número de llista.** Escriu-lo sempre amb dues xifres (`07`, `17`) si el professorat no indica el contrari. En els exemples s'utilitza **XX = 17**: substitueix-lo per la teva dada.

| Marcador | Què significa | Exemple amb dades inventades |
|---|---|---|
| `XX` | Número de llista | `digicore-17.test` |
| `C` | Tercer octet de la xarxa pont indicada pel professorat | `192.168.C.0/24` |
| `S` | Darrer octet de la IP del teu servidor | `192.168.C.S` |
| `Y` | Darrer octet de la IP del client | `192.168.C.Y` |
| `IP_COMPANY` | IP pont del servidor del company o companya | Servidor primari del domini que copiaràs |
| `YY` | Número de llista del company o companya | `digicore-YY.test` |
| `INTERFICIE_PONT` / `INTERFICIE_HOSTONLY` | Noms reals de les interfícies d'Ubuntu | Consulta'ls amb `ip -br link` |

> [!IMPORTANT]
> Els exemples són per entendre l'estructura, **no valors per copiar**. Les IP, les interfícies, els noms dels equips i les dades dels companys han de ser les del vostre laboratori.

#### Adaptacions respecte d'altres materials del repositori

| Element | [Pràctica guiada BIND9](./03_DNS_Bind_Linux.md) | En aquesta tasca |
|---|---|---|
| Domini | `serveisXX.test` | **`digicore-XX.test`** |
| Disc del servidor | OVA de 25 GB | **20 GB**, segons l'enunciat del projecte |
| Adaptadors | Un adaptador en pont | **Pont + host-only** |
| Zona secundària | `waytoit.test`, d'un primari del docent | **Domini d'un company o companya de l'equip** |
| Registres | A, NS i CNAME | A, NS, CNAME i **MX** (criteri 2.6) |
| Lliurament | Memòria segons el docent | **Carpeta `tasca09` al GitHub** del Projecte Intermodular |

Si fas servir l'OVA d'una activitat anterior amb un disc més gran, indica-ho al `README.md`; no cal reduir el disc si el professorat no ho demana.

### Requisits previs

- Servidor Ubuntu Server instal·lat i configurat a l'activitat anterior. Si cal, torna'l a desplegar a partir del fitxer `.OVA` que vas generar.
- Client **Zorin** o equivalent, amb permisos d'administració.
- Accés a Internet i al repositori de GitHub del **Projecte Intermodular**.
- Eina `dig` al client i al servidor. Si no hi és, instal·la el paquet `dnsutils`.
- Repàs de: IP, màscara, porta d'enllaç, DNS, adaptadors virtuals, ordres bàsiques de Linux, edició de fitxers i permisos. Pots consultar la [guia de serveis de noms](../01_Serveis_De_Noms.md) i la [referència de comandes DNS](../02_Comandes_DNS.md).
- **Connectivitat per IP** entre client i servidor i **accés per SSH** comprovats abans de començar.

---

<a id="fase-1"></a>

## Fase 1. Preparació

Prepara la màquina, planifica les dades i assegura't de poder tornar enrere.

### 1. Preparar la màquina virtual

> **Objectiu:** disposar d'un servidor amb els recursos i els adaptadors de l'enunciat.
>
> **Resultat esperat:** la VM té 4 GB de RAM, 20 GB de disc, un adaptador en pont i un en host-only, i hi entres per SSH.

1. Importa l'OVA o clona la VM de treball. Si n'hi ha més d'una còpia en marxa, assigna MAC noves i un hostname diferent.
2. A VirtualBox, configura:

| Adaptador | Connectat a | Funció a la tasca |
|---|---|---|
| 1 | **Adaptador pont** | Xarxa del laboratori: client, servidors dels companys i sortida a Internet. |
| 2 | **Host-only** | Xarxa separada amb l'amfitrió (per exemple, per administrar-lo per SSH des del teu ordinador). |

3. Arrenca el servidor i identifica cada interfície per la seva MAC:

```bash
hostname
ip -br link
ip -br addr
ip route
```

4. Instal·la o comprova SSH i accedeix-hi des del client o des de l'amfitrió:

```bash
sudo apt update
sudo apt install openssh-server
systemctl status ssh --no-pager
```

> [!NOTE]
> El client i els servidors dels companys s'han de comunicar per la **xarxa pont**. La interfície host-only correspon a una **xarxa diferent**: no la facis servir com a adreça del DNS ni per a les transferències.

**Si falla:** abans de tocar BIND, resol l'adreçament i la connectivitat. Una interfície confosa o una IP duplicada no es corregeix als fitxers de zona.

> **[CAPTURA 01 — Màquina i adaptadors]** Mostra a VirtualBox la RAM, el disc i els dos adaptadors de la VM, i a Ubuntu la sortida de `ip -br addr` amb cada interfície identificada. Indica quina és la de pont i quina la de host-only.

### 2. Planificar l'adreçament i el domini

> **Objectiu:** convertir les dades del professorat en una taula coherent abans d'editar cap fitxer.
>
> **Resultat esperat:** tens totes les dades del servidor, del client, del domini i del company anotades.

Completa aquesta taula i inclou-la al `README.md`:

| Dada | Exemple XX = 17 | El teu valor |
|---|---|---|
| Número de llista | 17 | |
| Domini | `digicore-17.test` | |
| Interfície pont / IP / màscara | `enp0s3` · `192.168.C.S/24` | |
| Porta d'enllaç | Indicada pel professorat | |
| Interfície host-only / IP | `enp0s8` · `192.168.56.x/24` | |
| Nom del servidor DNS | `ns1.digicore-17.test` | |
| IP del client | `192.168.C.Y` | |
| Zona inversa | `C.168.192.in-addr.arpa` | |
| Reenviador | Indicat pel professorat | |
| Company/a i domini que copiaràs | `digicore-YY.test` | |
| IP pont del servidor del company/a | `IP_COMPANY` | |

#### Registres mínims de la zona

L'enunciat demana **registres coherents** i, segons el criteri 2.6, **opcions de correu i àlies**. Com a concreció docent, la zona directa ha d'incloure **com a mínim**:

| Nom | Tipus | Apunta a | Servei de Digicore |
|---|---|---|---|
| `@` | `NS` | `ns1.digicore-XX.test.` | Servidor autoritatiu |
| `ns1` | `A` | IP pont del teu servidor | Servidor DNS |
| `dev` | `A` | IP del servidor de desenvolupament | Desenvolupament |
| `db` | `A` | IP del servidor de base de dades | Base de dades |
| `gestio` | `A` | IP de l'eina de gestió interna | Gestió interna |
| `mail` | `A` | IP del servidor de correu | Correu |
| `@` | `MX` | `mail.digicore-XX.test.` amb preferència | Recepció de correu del domini |
| `client` | `A` | IP del client Zorin | Equip de proves |
| `intranet` | `CNAME` | `gestio.digicore-XX.test.` | Àlies del servei de gestió |
| `www` | `CNAME` | El nom canònic que decideixis | Àlies web |

Els equips de desenvolupament, base de dades, gestió i correu poden ser **adreces reservades** de la xarxa del laboratori, encara que no hi hagi cap servei instal·lat: l'objectiu és provar la resolució de noms. Fes servir adreces que el professorat no hagi assignat a cap altre equip. Pots afegir-hi més registres si els justifiques.

**Abans de continuar:** explica per què un `CNAME` ha d'apuntar a un **nom** i no a una IP, i per què el registre `MX` apunta a `mail` i no directament a una adreça.

### 3. Conservar l'estat inicial

> **Objectiu:** poder comparar i recuperar la configuració original.
>
> **Resultat esperat:** tens còpies dels fitxers que modificaràs i una instantània de la VM.

1. Fes una instantània de la VM abans d'instal·lar BIND9, per exemple `T09_ABANS_BIND`.
2. Abans d'editar cada fitxer, conserva'n una còpia amb un nom que no existeixi:

```bash
sudo cp -a /etc/netplan /root/netplan-abans-t09
```

3. Fes el mateix amb els fitxers de BIND quan existeixin (§4).

Al `README.md` has d'**explicar la funció de cada canvi**, no només enganxar-ne el resultat.

---

<a id="fase-2"></a>

## Fase 2. Servei i reenviament

Instal·la BIND9, limita qui el pot fer servir i fes que resolgui també els dominis externs.

### 4. Instal·lar BIND9

> **Objectiu:** tenir el servei DNS instal·lat i controlat amb systemd.
>
> **Resultat esperat:** `named` està actiu, habilitat i escolta a la IP pont del servidor.

```bash
sudo apt update
sudo apt install bind9 bind9-utils dnsutils
named -v
systemctl status named --no-pager
systemctl is-enabled named
```

A Ubuntu el servei també es pot trobar com a `bind9`, que és un àlies de `named`. Utilitza el nom que mostri `systemctl` i mantén-lo de manera coherent a la documentació.

Fes la còpia dels fitxers originals abans d'editar-los:

```bash
sudo cp -a /etc/bind /root/bind-abans-t09
```

Investiga i explica al `README.md` la funció de cada fitxer:

| Fitxer o directori | Funció |
|---|---|
| `/etc/bind/named.conf` | |
| `/etc/bind/named.conf.options` | |
| `/etc/bind/named.conf.local` | |
| Directori on desaràs les zones primàries | |
| Directori on BIND desarà les zones secundàries | Ho investigaràs a l'apartat 12 |

> **[CAPTURA 02 — Estat del servei]** Mostra la versió de BIND9 i `systemctl status` amb el servei `active (running)` i `enabled`. Incloeu també l'estat del servei SSH.

### 5. Configurar opcions i reenviador

> **Objectiu:** que el servidor resolgui consultes externes per als equips de la xarxa local i en conservi les respostes a la memòria cau (criteri 2.5).
>
> **Resultat esperat:** una consulta externa enviada **explícitament al teu DNS** retorna `NOERROR` i una resposta.

Edita `/etc/bind/named.conf.options` i configura:

- Una **ACL** amb el mateix servidor i la xarxa pont del laboratori.
- `allow-query` i `allow-recursion` limitats a aquesta ACL.
- `listen-on` amb `127.0.0.1` i la **IP pont** del servidor.
- Un **reenviador** amb el DNS indicat pel professorat.
- Transferències **tancades per defecte** (`allow-transfer { none; };`). Les obriràs zona per zona a la Fase 5.

Consulta la sintaxi al [Bloc 2 de la pràctica guiada](./03_DNS_Bind_Linux.md#bind). Decideix i justifica si utilitzes `forward only` o `forward first`.

Valida abans de reiniciar:

```bash
sudo named-checkconf
sudo systemctl restart named
dig @127.0.0.1 google.com A
dig @192.168.C.S google.com A
```

Repeteix la segona consulta i compara el temps de resposta (`Query time`) i el TTL. **Explica què demostra la diferència** en relació amb la memòria cau del servidor.

**Si falla:** `REFUSED` apunta a l'ACL o a la IP des d'on consultes; `SERVFAIL`, al reenviador o a la sortida a Internet del servidor. Llegeix els registres abans de canviar res.

> [!WARNING]
> No obris la recursió a qualsevol origen (`allow-recursion { any; };`). Un DNS recursiu obert pot ser utilitzat per altres equips per fer atacs d'amplificació.

> **[CAPTURA 03 — Consulta externa]** Mostra `named-checkconf` sense errors i una consulta `dig @IP_PONT_SERVIDOR` a un domini extern on es vegin el servidor consultat, l'estat, els flags i la resposta. Afegeix la segona consulta per evidenciar la memòria cau.

---

<a id="fase-3"></a>

## Fase 3. Zones primàries

Crea, valida i consulta les zones directa i inversa de `digicore-XX.test`.

### 6. Declarar les zones

> **Objectiu:** indicar a BIND quines zones és primari i on en troba les dades.
>
> **Resultat esperat:** `named.conf.local` declara la zona directa i la inversa com a `primary`.

A `/etc/bind/named.conf.local` declara:

| Zona | Tipus | Fitxer |
|---|---|---|
| `digicore-XX.test` | `primary` | El que decideixis dins de `/etc/bind/` |
| `C.168.192.in-addr.arpa` | `primary` | El que decideixis dins de `/etc/bind/` |

Mantén les transferències tancades fins que acordeu les IP a la Fase 5. Explica com has format el nom de la zona inversa a partir de la xarxa `/24`.

### 7. Escriure les zones directa i inversa

> **Objectiu:** publicar els noms de Digicore i la seva resolució inversa.
>
> **Resultat esperat:** dos fitxers de zona coherents entre si i amb la taula del §2.

**Zona directa.** Ha de contenir:

- `$TTL` i un registre **SOA** amb el servidor primari, el contacte administratiu, el **número de sèrie** i els temporitzadors.
- El registre **NS** i el registre **A** del servidor de noms.
- Els registres **A**, **CNAME** i **MX** de la taula de registres mínims.

**Zona inversa.** Ha de contenir el SOA, el NS i un registre **PTR** per a cada registre A del teu domini que pertanyi a la xarxa `192.168.C.0/24`.

Recomanacions:

- Utilitza un serial amb format de data, per exemple `AAAAMMDDNN`, i incrementa'l **cada vegada** que modifiquis la zona.
- Escriu els noms absoluts acabats en **punt** (`ns1.digicore-XX.test.`). Explica què passa si l'omets.
- Al PTR, el nom del registre és només el **darrer octet** de la IP.

> [!NOTE]
> Tots els servidors del grup són a la mateixa xarxa pont, de manera que cada company tindrà una zona inversa amb el **mateix nom**. Cada servidor publica només els PTR del seu domini. Per això, a la Fase 5 només es copia la **zona directa** del company.

### 8. Validar i consultar el servidor

> **Objectiu:** demostrar que la configuració és vàlida i que el servidor respon amb autoritat.
>
> **Resultat esperat:** validacions sense errors i respostes amb el flag `aa` per als noms propis.

Abans de reiniciar, consulta l'ajuda de les eines i valida:

```bash
man named-checkconf
man named-checkzone
sudo named-checkconf
sudo named-checkzone digicore-XX.test FITXER_ZONA_DIRECTA
sudo named-checkzone C.168.192.in-addr.arpa FITXER_ZONA_INVERSA
```

Només si no hi ha errors:

```bash
sudo systemctl reload named
sudo journalctl -u named -n 30 --no-pager
```

Consulta el teu servidor **explícitament** amb `@`:

```bash
dig @192.168.C.S digicore-XX.test SOA
dig @192.168.C.S ns1.digicore-XX.test A
dig @192.168.C.S intranet.digicore-XX.test CNAME
dig @192.168.C.S digicore-XX.test MX
dig @192.168.C.S -x 192.168.C.S
```

Per a cada consulta, identifica: **servidor consultat**, **nom o IP demanats**, **tipus de registre**, **estat**, **flags** i **resposta**. Comprova que les respostes de la teva zona inclouen el flag `aa` i explica per què la consulta externa del §5 no el tenia.

> **[CAPTURA 04 — Validacions]** Mostra `named-checkconf` i `named-checkzone` de les dues zones sense errors, amb el serial carregat, i els registres del servei després de recarregar.

> **[CAPTURA 05 — Consultes A, CNAME, MX i PTR]** Mostra les consultes al teu servidor amb el servidor consultat visible i les respostes de la teva zona. El CNAME ha de mostrar també el nom canònic resolt.

---

<a id="fase-4"></a>

## Fase 4. Client

Fes que el client utilitzi el teu DNS i distingeix què demostra cada prova.

### 9. Configurar el DNS del client

> **Objectiu:** que Zorin utilitzi el teu servidor com a DNS habitual.
>
> **Resultat esperat:** `resolvectl` mostra la IP pont del teu servidor com a DNS de la interfície del laboratori.

1. Configura la connexió de la xarxa pont del client amb la IP, la màscara i la porta d'enllaç indicades i, com a DNS, la **IP pont del teu servidor**. Pots fer-ho des de **Configuració > Xarxa** o amb `nmtui`.
2. Si vols que els noms curts es completin amb el teu domini, afegeix `digicore-XX.test` com a domini de cerca.
3. Comprova:

```bash
ip -br addr
ip route
resolvectl status
```

Al `README.md`, explica **pas a pas com configurar el DNS al client i fer una consulta bàsica**. Aquesta explicació s'ha de poder seguir sense haver vist la teva pantalla.

> **[CAPTURA 06 — DNS del client]** Mostra la configuració de xarxa del client i `resolvectl status` amb el teu servidor com a DNS de la interfície correcta.

### 10. Provar des del client

> **Objectiu:** comprovar el servei des d'on el faran servir els empleats de Digicore.
>
> **Resultat esperat:** el client resol noms propis, inversos i externs, i tu saps justificar quin servidor ha respost.

Fes cada prova de dues maneres i compara-les:

| Tipus de consulta | Exemple | Què demostra |
|---|---|---|
| **Explícita** al teu DNS | `dig @192.168.C.S db.digicore-XX.test A` | Que **el teu servidor** coneix el nom. |
| **Habitual** del client | `dig db.digicore-XX.test A` | Que el **client està configurat** per fer servir el teu DNS (camp `SERVER`). |

Proves mínimes:

```bash
dig db.digicore-XX.test A
dig www.digicore-XX.test
dig digicore-XX.test MX
dig -x 192.168.C.S
dig google.com A
```

A Zorin, el camp `SERVER` de la consulta habitual pot mostrar `127.0.0.53`, el resolutor local de systemd. Explica com has comprovat que, darrere seu, la consulta ha arribat al teu servidor.

> [!IMPORTANT]
> **Una pàgina oberta al navegador, per si sola, no demostra que hagi respost el teu servidor.** El navegador pot fer servir la memòria cau, un altre DNS o DNS sobre HTTPS. L'evidència és la consulta amb el servidor que ha respost.

Tampoc confonguis un `ping` fallit amb un error DNS: si el `ping` mostra la IP del nom, la resolució ja ha funcionat.

> **[CAPTURA 07 — Consulta externa des del client]** Mostra una consulta a un domini extern des del client en què es vegi quin servidor ha respost.

> **[CAPTURA 08 — Proves des del client]** Mostra les consultes A, CNAME, MX i PTR des del client, diferenciant almenys una consulta explícita (`@`) d'una consulta habitual.

---

<a id="fase-5"></a>

## Fase 5. Treball en equip

Cada servidor és **primari** del seu domini i **secundari** del domini d'un company o companya.

### 11. Acordar la transferència

> **Objectiu:** definir amb l'equip qui copia la zona de qui.
>
> **Resultat esperat:** taula de transferències acordada i la teva zona autoritzada només al secundari que correspon.

Completa la taula amb el teu equip del Projecte Intermodular:

| Domini | Primari (nom i IP pont) | Secundari (nom i IP pont) |
|---|---|---|
| `digicore-XX.test` (el teu) | El teu servidor | |
| `digicore-YY.test` | | El teu servidor |

Al teu primari:

1. Afegeix a la zona directa un registre **NS** i el registre **A** del servidor secundari, perquè consti com a servidor autoritatiu de la zona.
2. A la declaració de la zona, autoritza la transferència **només** a la IP pont del secundari i activa les notificacions.
3. **Incrementa el serial**, valida i recarrega.

Abans de demanar la còpia, comproveu entre servidors:

```bash
ping -c 3 IP_COMPANY
dig @IP_COMPANY digicore-YY.test SOA
```

Les transferències de zona fan servir **TCP 53**, mentre que la majoria de consultes fan servir UDP 53. Investiga com comprovar que el port TCP 53 és accessible (per exemple, amb `dig +tcp` o `ss -ltn`) i si hi ha cap tallafoc actiu (`sudo ufw status`).

> [!CAUTION]
> No utilitzis `allow-transfer { any; };`. Qualsevol equip podria descarregar-se la llista completa dels noms i les IP de Digicore.

### 12. Configurar la zona secundària

> **Objectiu:** allotjar una còpia de només lectura del domini del company.
>
> **Resultat esperat:** el teu servidor respon amb autoritat per `digicore-YY.test` amb el mateix serial que el primari.

1. Declara a `named.conf.local` la zona `digicore-YY.test` com a `secondary`, indicant-ne el primari.
2. **Investiga** on ha de desar BIND9 les zones secundàries a Ubuntu i **quins permisos necessita** aquest directori. Justifica-ho al `README.md`: per què no és el mateix directori que el de les zones primàries? Quin usuari escriu el fitxer?
3. Valida, recarrega i força la comprovació:

```bash
sudo named-checkconf
sudo systemctl reload named
sudo rndc retransfer digicore-YY.test
sudo journalctl -u named -n 50 --no-pager
```

4. Comprova la còpia:

```bash
dig @127.0.0.1 digicore-YY.test SOA
dig @IP_COMPANY digicore-YY.test SOA
dig @127.0.0.1 dev.digicore-YY.test A
```

Compara els dos serials i comprova que la resposta del teu servidor per al domini del company porta el flag `aa`.

Com a prova de seguretat, demana una transferència completa de **la teva zona** des del client, que no està autoritzat:

```bash
dig @192.168.C.S digicore-XX.test AXFR
```

Explica el resultat i per què és el comportament desitjat.

Al `README.md` i a `config/` has de **documentar la declaració de la zona secundària i la seva procedència**: de quin company és el domini i quina IP té el primari.

> **[CAPTURA 09 — Transferència de zona]** Mostra la declaració de la zona secundària, el registre de BIND amb la transferència completada i el fitxer creat al directori corresponent. Afegeix la consulta SOA al teu servidor i al primari amb el mateix serial.

### 13. Comprovar una actualització

> **Objectiu:** demostrar que una modificació al primari arriba al secundari.
>
> **Resultat esperat:** el secundari mostra el registre nou i el serial nou sense editar-hi res a mà.

Coordineu-vos per fer aquesta prova en **els dos sentits**:

1. **Al primari:** afegeix un registre nou (per exemple, `proves-t09`), **incrementa el serial**, valida i recarrega.
2. **Al secundari:** observa els registres de BIND (`journalctl`). Hi ha d'aparèixer la notificació i la nova transferència.
3. **Comproveu-ho** amb consultes al secundari:

```bash
dig @IP_SECUNDARI digicore-XX.test SOA
dig @IP_SECUNDARI proves-t09.digicore-XX.test A
```

4. Repeteix la prova **sense incrementar el serial** i explica per què el secundari no s'actualitza.

> **[CAPTURA 10 — Actualització de la zona secundària]** Mostra el serial i el registre nou al primari i, després, el mateix serial i el mateix registre consultats al secundari. Si cal, afegeix els registres de BIND de la notificació i la transferència.

---

<a id="fase-6"></a>

## Fase 6. Lliurament

### 14. Documentar les incidències

> **Objectiu:** mostrar un procés de diagnosi sistemàtic.
>
> **Resultat esperat:** cada incidència es pot seguir de la causa a la solució.

Si alguna cosa falla, revisa en aquest ordre:

1. **Adreçament i connectivitat** (`ip -br addr`, `ip route`, `ping`).
2. **DNS configurat al client** (`resolvectl status`).
3. **Estat del servei** (`systemctl status named`).
4. **Missatges del registre** (`journalctl -u named`).
5. **Fitxers de zona i declaracions** (`named-checkconf`, `named-checkzone`).

Documenta cada incidència amb aquesta seqüència:

| Símptoma observat | Hipòtesi | Prova realitzada | Resultat | Correcció | Comprovació final |
|---|---|---|---|---|---|
| | | | | | |

**Si no apareix cap incidència**, no n'inventis cap: explica les verificacions preventives que has fet i quina possible causa t'han permès descartar.

### 15. Publicar la carpeta tasca09

> **Objectiu:** lliurar una documentació que una altra persona pugui reproduir i entendre.
>
> **Resultat esperat:** la carpeta `tasca09` del teu repositori conté la configuració comprovada, les captures i el README, i el professorat hi té accés.

Lliura a **Moodle** l'enllaç a la teva carpeta `tasca09` dins del repositori del Projecte Intermodular. El termini és el que s'indiqui a Moodle.

#### Estructura de la carpeta

```text
tasca09/
├── README.md
├── config/
│   ├── named.conf.options
│   ├── named.conf.local
│   ├── db.digicore-XX.test        (o el nom real del teu fitxer)
│   └── db.192.168.C               (o el nom real del teu fitxer)
└── captures/
    ├── 01-maquina-adaptadors.png
    ├── 02-estat-servei.png
    └── ...
```

#### Contingut del README.md

1. **Identificació:** autor/a, equip i company/a amb qui heu fet la transferència.
2. **Objectiu** de la tasca.
3. **Esquema o taula d'adreçament** i domini (§2).
4. **Configuració aplicada:** què has canviat a cada fitxer i per què.
5. **Configuració del client** i com fer una consulta bàsica (§9).
6. **Proves** amb les captures enllaçades i una interpretació breu de cadascuna.
7. **Taula de comprovacions** (vegeu el model).
8. **Incidències** (§14).
9. **Conclusions:** què has après i què revisaries o milloraries.
10. **Fonts consultades** i **declaració d'ús de la IA**.
11. **Treball en equip:** aportació teva al treball compartit.

#### Model de taula de comprovacions

| Consulta o ordre executada | Resultat esperat | Resultat obtingut | Conclusió |
|---|---|---|---|
| `sudo named-checkzone digicore-XX.test …` | Zona carregada amb el serial actual, sense errors | | |
| `dig @192.168.C.S google.com A` | `NOERROR`, resposta sense `aa` | | |
| `dig @192.168.C.S db.digicore-XX.test A` | IP de `db`, flag `aa` | | |
| `dig www.digicore-XX.test` des del client | CNAME i nom canònic resolt | | |
| `dig -x 192.168.C.S` des del client | `ns1.digicore-XX.test.` | | |
| `dig @127.0.0.1 digicore-YY.test SOA` | Mateix serial que el primari del company | | |
| … | | | |

#### Captures obligatòries

Les imatges han de ser **llegibles**, estar **referenciades des del README** i anar acompanyades d'una **interpretació breu**. Com a mínim:

- [ ] Estat del servei.
- [ ] Validacions amb `named-checkconf` i `named-checkzone`.
- [ ] DNS configurat al client.
- [ ] Una consulta externa.
- [ ] Consultes A, CNAME i PTR (i MX).
- [ ] Prova de la transferència.
- [ ] Prova de l'actualització de la zona secundària.

#### Abans de lliurar

- [ ] Els fitxers de `config/` **coincideixen** amb la configuració comprovada al servidor.
- [ ] He documentat la declaració de la zona secundària i la seva procedència.
- [ ] Les imatges i els enllaços del `README.md` es visualitzen correctament a GitHub.
- [ ] No hi ha contrasenyes, claus privades SSH, claus TSIG ni altres secrets.
- [ ] Només hi ha els fitxers necessaris per reproduir i entendre la pràctica.
- [ ] He identificat el company o companya de la transferència i la meva aportació.
- [ ] Si he fet servir IA, he indicat per a què i com n'he comprovat el resultat.

Per copiar els fitxers del servidor al teu equip, pots fer servir `scp` per SSH. Fes-ho amb el teu usuari; no publiquis mai el contingut de `~/.ssh`.

---

## Consulta i ajuda

### Errors freqüents durant la tasca

| Símptoma | Possible causa | Comprovació i següent pas |
|---|---|---|
| `REFUSED` des del client | ACL, `allow-query` o `allow-recursion` | Comprova la IP d'origen i l'ACL; revisa també `listen-on`. |
| `SERVFAIL` en dominis externs | Reenviador inaccessible o servidor sense Internet | `dig @IP_REENVIADOR` des del servidor i registres de BIND. |
| `NXDOMAIN` d'un nom propi | Nom mal escrit, zona no carregada o punt final que falta | `named-checkzone` i consulta `SOA` de la zona. |
| El nom resol a `nom.digicore-XX.test.digicore-XX.test` | Falta el punt final en un FQDN | Revisa els noms absoluts del fitxer de zona. |
| La zona inversa no respon | Octets no invertits o nom de zona incorrecte | Compara el nom `in-addr.arpa` amb la xarxa `/24`. |
| El client resol amb un altre DNS | DNS del client mal configurat o perfil de xarxa equivocat | `resolvectl status` i camp `SERVER` de `dig`. |
| La transferència falla amb `REFUSED` | `allow-transfer` no inclou la IP del secundari | Comprova la IP **pont** autoritzada al primari. |
| La transferència no arriba | Port TCP 53 bloquejat o connectivitat | `dig +tcp @IP_PRIMARI` i estat del tallafoc. |
| Error de permisos en desar la zona secundària | Directori on BIND no pot escriure | Revisa el directori triat, el propietari i AppArmor als registres. |
| El secundari no veu els canvis | Serial no incrementat o zona no recarregada | Compara el serial als dos servidors. |
| Es fa servir la IP host-only | Interfície equivocada a `listen-on` o a les transferències | Les transferències i el client van per la **xarxa pont**. |

**Mètode:** observa → formula una hipòtesi → comprova → canvia una sola cosa → repeteix la prova.

### Material de suport i fonts

1. Apunts i presentacions de DNS de la RA2, guia d'Ubuntu Server i materials de repàs de TCP/IP disponibles a Moodle.
2. Materials del repositori: [Serveis de noms](../01_Serveis_De_Noms.md) · [Comandes DNS](../02_Comandes_DNS.md) · [Pràctica guiada BIND9](./03_DNS_Bind_Linux.md) · [Guia base d'Ubuntu Server](../../RA01/01_Ubuntu_Server.md)
3. Ajuda local de les eines: `man dig`, `man named-checkconf` i `man named-checkzone`.
4. Ubuntu Server Documentation · [Domain Name Service (DNS)](https://ubuntu.com/server/docs/how-to/networking/install-dns/)
5. BIND9 Documentation · [3. Configurations and Zone Files](https://bind9.readthedocs.io/en/stable/chapter3.html)
6. XTEC · [Mòduls professionals de SMX a partir del curs 2024–2025 [docx]](https://xtec.gencat.cat/web/.content/curriculum/professionals/fp/titolsloe/infcomunicacions/mp_IC10_sistemes_microinformatics_xarxes_20240424.docx)

**Enunciat de referència:** [Projecte 4 · Tasca09-DNS.md](https://github.com/SMX-ProjecteIntermodular/Projecte4/blob/main/activitats/Tasca09-DNS.md), SMX Projecte Intermodular. Aquest document en desplega el procediment amb fases, punts de control i concrecions docents explícites (registres mínims, ordre de les fases i model de taula de comprovacions). Les sortides i captures s'han d'obtenir a les VM de l'alumnat; els exemples no són evidències d'una execució real.

---

**Navegació:** [← Servidor BIND9](./03_DNS_Bind_Linux.md) · [↑ Índex](../../README.md#ra02-practiques)

---
