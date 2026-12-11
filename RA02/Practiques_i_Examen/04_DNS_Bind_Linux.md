<!-- IMATGE 00 — PROMPT: Crea una portada horitzontal original per a una pràctica de 2n SMX sobre el desplegament d'un servidor DNS amb BIND9 a Ubuntu Server. Inclou el títol «AA3 · Servidor Linux DNS BIND» i el subtítol «MP 0227 · Serveis de xarxa · RA2». Representa un servidor, un client i fluxos de consultes entre zones directa, inversa i secundària. Utilitza una paleta blau fosc i cian coherent amb les altres portades del repositori. No incloguis adreces IP, sortides de terminal ni configuracions concretes. Desa-la com a ../Imatges/Practiques_i_Examen/04_DNS_Bind_Linux/00-portada-dns-bind.png. -->
![Portada: activitat de servidor Linux DNS BIND](../Imatges/Practiques_i_Examen/04_DNS_Bind_Linux/00-portada-dns-bind.png)

---

**Navegació:** [← Control DNS](./03_Control_01_DNS_Solucionari.md) · [↑ Índex](../../README.md#ra02-practiques)
# AA3 · Desplegament d'un servidor Linux DNS amb BIND9

> **MP 0227 · Serveis de xarxa · 2n SMX · RA2**

Aquesta guia adapta i amplia la presentació **UD3.AA3. Servidor Linux DNS BIND** per convertir-la en una pràctica consultable. Configuraràs un servidor Ubuntu amb BIND9, crearàs zones DNS pròpies i comprovaràs el servei des d'un client.

## Objectius

En acabar la pràctica, hauràs de poder:

1. Preparar una màquina Ubuntu Server amb una adreça estàtica i un nom complet.
2. Instal·lar BIND9 i configurar consultes recursives limitades a la xarxa del laboratori.
3. Configurar reenviadors per resoldre dominis externs.
4. Crear i validar una zona primària directa i una zona inversa.
5. Configurar i comprovar una zona secundària i una transferència de zona autoritzada.
6. Definir un reenviador condicional i verificar-lo des d'un client.

## Ruta de treball

| Bloc | Contingut | Resultat esperat |
|---|---|---|
| **[0. Entorn i màquines virtuals](#maquines-virtuals)** | Recursos, topologia i dades del laboratori. | Servidor i client preparats a la mateixa xarxa de pràctiques. |
| **[1. Preparar Ubuntu Server](#servidor)** | Nom complet, interfícies i adreçament estàtic. | El servidor té una identitat i una configuració IP verificables. |
| **[2. Instal·lar i protegir BIND9](#bind)** | Servei, recursió restringida i reenviador absolut. | BIND funciona i resol dominis externs per mitjà del reenviador. |
| **[3. Configurar les zones directa i inversa](#zones)** | Zona primària, registres i comprovacions. | Els noms locals i les consultes PTR retornen les dades assignades. |
| **[4. Zona secundària i transferències](#secundaria)** | Còpia de `waytoit.test` i transferència autoritzada. | La zona secundària es descarrega i el secundari rep la zona pròpia. |
| **[5. Reenviador condicional](#condicional)** | Consultes de `escolapia.cat`. | El domini es consulta al servidor DNS indicat. |
| **[6. Client i proves](#client)** | Configuració DNS i resolució des del client. | El client comprova els casos locals i externs. |
| **[7. Validació i diagnosi d'errors](#diagnosi)** | Validació i resolució d'incidències. | Detectes errors i justifiques les solucions. |
| **[8. Memòria, evidències i lliurament](#evidencies)** | Memòria, captures i resultats. | Les proves es poden reproduir i avaluar. |
| **[9. Rúbrica](#rubrica)** | Criteris i nivells d'assoliment. | Coneixes com s'avalua la pràctica. |

## Índex

- **Bloc 0 — Preparació:** [Màquines virtuals](#maquines-virtuals) · [Dades del laboratori](#escenari) · [Llegenda de marcadors](#marcadors) · [Conceptes de treball](#conceptes)
- **[Bloc 1 — Ubuntu Server](#servidor):** nom, interfícies i IP estàtica
- **[Bloc 2 — BIND9](#bind):** instal·lació, reenviador absolut i seguretat
- **[Bloc 3 — Zones](#zones):** declaració, zona directa, zona inversa i validació
- **[Bloc 4 — Zona secundària](#secundaria):** `waytoit.test` i transferències autoritzades
- **[Bloc 5 — Reenviador condicional](#condicional)**
- **[Bloc 6 — Client](#client)**
- **[Bloc 7 — Diagnosi d'errors](#diagnosi)**
- **[Bloc 8 — Evidències i lliurament](#evidencies)**
- **[Bloc 9 — Rúbrica d'avaluació](#rubrica)**
- **Consulta i autoria:** [Fonts](#fonts)

---

## Bloc 0. Entorn i màquines virtuals

<a id="maquines-virtuals"></a>

### Característiques recomanades de les VM

Fes servir dues màquines virtuals separades: un servidor Ubuntu Server i un client Linux o Windows. Com a orientació, es recomanen **16 GB de RAM** a l'amfitrió per executar el servidor i un client Linux de 4 GB alhora. Si assignes 8 GB al client Windows 11, és preferible disposar de **24 GB de RAM** a l'amfitrió.

| Màquina | Mínim o base | Recomanació per a la pràctica |
|---|---|---|
| **Ubuntu Server** | OVA base de RA01: `4 GB` de RAM i disc virtual de `25 GB`. | Conserva els recursos de l'OVA; assigna `2 vCPU` si l'amfitrió ho permet. |
| **Client Linux (Zorin OS Core)** | 2 nuclis a 1 GHz, `2 GB` de RAM i `15 GB` de disc. | `2 vCPU`, `4 GB` de RAM i disc dinàmic de `30 GB`, tal com recomana la guia de Zorin del repositori. |
| **Client Windows 11** | Processador compatible de 64 bits, 1 GHz o superior i 2 nuclis; `4 GB` de RAM i `64 GB` d'emmagatzematge; UEFI amb Secure Boot i TPM 2.0. | `2 vCPU`, `8 GB` de RAM i disc dinàmic de `80 GB`, si l'amfitrió disposa de recursos suficients. |

Els valors mínims de Zorin OS Core i la configuració de laboratori es detallen a la [guia d'instal·lació de Zorin OS](../../RA01/02_Installacio_Zorin_OS.md). Les especificacions mínimes de Windows 11 són les publicades per [Microsoft](https://www.microsoft.com/en-us/windows/windows-11-specifications). Windows 10 va deixar de rebre suport general el 14 d'octubre de 2025; per tant, no el triïs per a una VM nova tret que el centre n'hagi autoritzat explícitament l'ús.

> [!NOTE]
> Un disc dinàmic no ocupa immediatament tota la capacitat màxima, però pot créixer fins a aquesta mida. Deixa espai lliure a l'amfitrió per als discos, les actualitzacions i les instantànies. Si l'equip no pot executar bé Windows 11, escull un client Linux lleuger.

### Utilitzar l'OVA d'Ubuntu Server

Pots utilitzar l'OVA preparada a la [guia base d'Ubuntu Server](../../RA01/01_Ubuntu_Server.md). Importa-la o clona-la com a VM de treball; conserva la base original apagada, assigna una MAC nova i personalitza el hostname i les adreces IP abans de connectar-la a la xarxa.

> [!IMPORTANT]
> La topologia d'aquesta pràctica és **mode Pont** per a les dues VM: Ubuntu Server i client Zorin. Connecta-les al mateix segment del laboratori mitjançant l'adaptador físic actiu de l'amfitrió. Els tercers octets són:
> - **2n A:** `C = 2` → `192.168.2.0/24`
> - **2n B:** `C = 4` → `192.168.4.0/24`
>
> Confirma amb el docent el tercet correcte de la teva classe abans de configurar.

### Configuració de xarxa de les màquines virtuals

#### Adaptadors a VirtualBox (Punt 0)

Segons les diapositives d' AA3, les dues màquines s'han de connectar en **mode Pont** a l'adaptador de xarxa actiu de l'ordinador físic amfitrió. Aquest adaptador les connecta al segment del laboratori; l'amfitrió no és necessàriament el servidor DNS ni la passarel·la.

**Configuració per a cada VM:**

| Màquina | Adaptador | Mode | Paràmetre | Classe | Tercet C |
|---|---|---|---|---|---|
| **Ubuntu Server** | 1 | **Pont** | Adaptador físic amfitrió | 2n A | C = 2 |
| **Ubuntu Server** | 1 | **Pont** | Adaptador físic amfitrió | 2n B | C = 4 |
| **Client Linux (Zorin)** | 1 | **Pont** | Adaptador físic amfitrió | 2n A | C = 2 |
| **Client Linux (Zorin)** | 1 | **Pont** | Adaptador físic amfitrió | 2n B | C = 4 |

**Passos per configurar cada adaptador:**
1. Clica **Configuració** de la VM → **Xarxa**
2. Pestanya **Adaptador 1**
3. Marca **Activar adaptador de xarxa**
4. **Connectat a:** selecciona **Adaptador pont**
5. **Nom:** selecciona l'adaptador físic de l'amfitrió (normalment `Ethernet` o el nom del vostre adaptador)
6. Clica **Acceptar**

#### Netplan a Ubuntu Server

Identifica la interfície real i localitza el fitxer de configuració de Netplan:

```bash
ip -br link
ls -l /etc/netplan
sudo netplan get
```

Edita el fitxer YAML existent amb `sudo nano /etc/netplan/NOM_REAL_DEL_FITXER.yaml`, substituint el nom pel que hagis trobat. No afegeixis una segona configuració contradictòria per a la mateixa interfície. El mode Pont es tria a VirtualBox; a Netplan es configura la interfície que Ubuntu veu dins de la VM.

Els exemples següents recuperen la configuració inicial per a cada classe. `enp0s3` és un exemple: substitueix-lo si la interfície real té un altre nom. Substitueix `X` per l'últim octet assignat al servidor i `G` per l'últim octet de la passarel·la del laboratori confirmada pel docent. Conserva el renderer i la resta de configuració necessària del teu equip.

**2n A (C = 2):**

```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    enp0s3:
      dhcp4: false
      addresses:
        - 192.168.2.X/24
      routes:
        - to: 0.0.0.0/0
          via: 192.168.2.G
      nameservers:
        addresses: [8.8.8.8, 8.8.4.4]
```

**2n B (C = 4):**

```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    enp0s3:
      dhcp4: false
      addresses:
        - 192.168.4.X/24
      routes:
        - to: 0.0.0.0/0
          via: 192.168.4.G
      nameservers:
        addresses: [8.8.8.8, 8.8.4.4]
```

La passarel·la real pot acabar en `.1`, `.254` o un altre valor; no copiïs cap exemple sense confirmar-la. Valida i prova el fitxer:

```bash
sudo netplan generate
sudo netplan try
```

Confirma el canvi si és correcte i comprova l'adreça i la ruta:

```bash
ip -br -4 addr
ip -4 route
ip -4 route get 8.8.8.8
```

El [punt 1.2](#ip-estatica) detalla les comprovacions i el canvi posterior de DNS. Es tracta de la **mateixa configuració**, no d'un segon fitxer: quan BIND funcioni, només hauràs de canviar el DNS del servidor.

#### Configuració del client

**Client Linux (Zorin OS):** primer identifica `Y` al Windows físic tal com s'explica a la [llegenda](#marcadors). A Zorin, utilitza `nmtui` per editar el perfil de la interfície connectada en pont:

```bash
nmtui
```

Configura:
- **IPv4:** Mode Manual
- **Adreça:** `192.168.C.Y/24`, construïda amb l'últim octet IPv4 de l'adaptador actiu del Windows físic.
- **Gateway:** la passarel·la real del segment `192.168.C.0/24`, confirmada pel docent.
- **DNS:** inicialment pots utilitzar `8.8.8.8` per a la preparació. Quan BIND funcioni, substitueix-lo per `192.168.C.X`, la IP d'Ubuntu. No mantinguis un DNS públic com a alternativa per a les proves de la zona pròpia.

Desa i reactiva el perfil. Per comprovar-ne el nom i els valors aplicats, consulta `nmcli device status` i `nmcli -f IP4.ADDRESS,IP4.GATEWAY,IP4.DNS device show INTERFICIE_REAL`, substituint el marcador per la interfície de Zorin. El nom del perfil pot ser, per exemple, `Wired connection 1`; no pressuposis que coincideix amb el de la interfície.

**Client Windows 11:** accedeix a **Configuración > Red e Internet > Ethernet** i configura:
- **IPv4:** Mode Manual
- **Adreça IP:** `192.168.C.Y` (mateixa subxarxa que el servidor)
- **Màscara de subxarxa:** `255.255.255.0`
- **Gateway predeterminat:** la passarel·la real del segment confirmada pel docent (`192.168.C.1`).
- **DNS preferit:** inicialment `8.8.8.8`; quan BIND funcioni, `192.168.C.X`.

### Entorn i requisits previs

- VirtualBox instal·lat a l'ordinador amfitrió.
- Una VM Ubuntu Server i una VM client Linux o Windows, amb els adaptadors configurats tal com s'ha descrit anteriorment.
- El servidor i el client connectats en mode pont al mateix segment de laboratori, amb adreces IP compatibles i diferents.
- Accés a Internet des del servidor per provar el reenviament absolut.
- Adreçament, gateway i IP del company que farà de servidor secundari, segons les dades del docent.
- Coneixements bàsics de zones i registres DNS. Pots repassar la [guia de serveis de noms](../01_Serveis_De_Noms.md) i la [referència de comandes DNS](../02_Comandes_DNS.md).

<a id="escenari"></a>

### Escenari i dades del laboratori

<a id="marcadors"></a>

#### Llegenda dels marcadors

Els marcadors en majúscules dels exemples són instruccions de substitució, **no valors per copiar literalment**. Abans d'executar ordres o desar fitxers, completa'ls amb les dades assignades:

| Marcador o etiqueta | Què significa | Com s'utilitza |
|---|---|---|
| `XX` | Identificador del domini que t'ha assignat el docent, habitualment un número o codi de grup. No pressuposis que coincideix amb `C`. | Si t'assignen `17`, `serveisXX.test` es converteix en `serveis17.test` i `nsl.serveisXX.test` en `nsl.serveis17.test`. |
| `nsl` | Nom curt del servidor DNS. És una etiqueta fixa dels exemples, no un marcador. | `nsl.serveis17.test` vol dir l'equip `nsl` dins la zona `serveis17.test`. |
| `C` | Tercer octet de la xarxa del laboratori `192.168.C.0/24`. | 2 per a 2n A, 4 per a 2n B. |
| `X` | Darrer octet de la IP assignada al servidor. | A `192.168.C.X`, substitueix `X` pel darrer nombre de la IP del servidor. Al camp del registre `PTR`, escriu només aquest nombre, sense punts. |
| `Y` | Darrer octet de la IPv4 de l'adaptador actiu del **Windows físic que allotja les VM**. Es reutilitza per construir la IP del client Zorin. | A `192.168.C.Y`, substitueix `Y` pel nombre obtingut al Windows. Al registre `PTR`, escriu només aquest nombre, sense punts. |
| `G` | Darrer octet de la passarel·la real de la xarxa `192.168.C.0/24`. | Confirma-la amb el docent; utilitza `192.168.C.G` a la ruta i al registre `A` de `gw`, i `G` al seu `PTR`. |
| `gw` / `client` | Noms curts dels registres del gateway i del client a la zona directa. | Es mantenen com a etiquetes dels exemples, tret que el docent n'assigni unes altres. |
| `server` | Àlies (`CNAME`) del servidor; apunta a `nsl.serveisXX.test`. | Es manté com a nom alternatiu del servidor a la zona directa. |
| `INTERFICIE_REAL` | Nom de la interfície de xarxa de la VM on executes l'ordre o edites la configuració. | Consulta-la amb `ip -br link` a Ubuntu o Zorin segons el cas; escriu el nom que hi apareix, no el marcador. |
| `IP_SECUNDARI_AUTORITZAT` | IP del servidor secundari del company que podrà transferir-se la teva zona. | Substitueix el marcador per la IP completa assignada pel docent. |
| `IP_DEL_SERVIDOR_PRIMARI` | IP del servidor mestre de `waytoit.test` que el docent t'indica. | Escriu la IP real del primari, no la IP del teu servidor tret que el docent ho indiqui. |
| `IP_SECUNDARI` | IP del DNS secundari al qual envies la consulta de comprovació. | Utilitza la IP completa del secundari autoritzat per a la transferència. |

**Com obtenir `Y`:** al Windows físic des d'on arrenques VirtualBox, executa `ipconfig` i identifica l'adaptador actiu connectat a la xarxa de l'aula; no triïs un adaptador virtual de VirtualBox per error. Agafa només l'últim número de la seva «Adreça IPv4». Per exemple, si és `172.0.2.216`, `Y = 216` i el Zorin de 2n A utilitza `192.168.2.216/24`. **No copiïs la IPv4 completa del Windows:** les dues adreces de l'exemple són de xarxes diferents.

Si canvies d'ordinador físic, torna a obtenir `Y` i actualitza la IP de Zorin i els registres `A` i `PTR` del client. Abans d'activar-la, comprova amb el docent que no coincideixi amb `X`, `G` ni amb cap altra adreça del segment. Si NetworkManager indica un conflicte, no triïs un valor arbitrari: consulta el [cas 2 de la guia d'incidències](./04_Guia_incidencies_DNS_BIND9.md#2-zorin-rebutja-la-ip-manual).

En resum: `serveisXX.test` és el **nom de zona** personalitzat; `C`, `X`, `Y` i `G` són parts numèriques de les **adreces IP**. La zona `.test` és d'ús de laboratori i no és un domini públic que s'hagi de poder resoldre a Internet.

> **Exemple inventat, només per entendre la substitució:** si és 2n A amb servidor acabat en `X=10` i client acabat en `Y=20`, escriuries `192.168.2.10/24`, `192.168.2.20/24` i les zones `serveisXX.test`. No copiïs aquests valors: utilitza els que t'hagin assignat.

<a id="conceptes"></a>

### Conceptes de treball

Els conceptes principals que configuràs en aquesta pràctica es descriuen al PDF AA3. Com a referència ràpida:

- **Zona directa:** mapa de noms a adreces IP (registres `A`)
- **Zona inversa:** mapa de adreces IP a noms (registres `PTR`)
- **Zona primària:** còpia editable de les dades
- **Zona secundària:** còpia de només lectura descarregada del primari
- **Reenviador absolut:** reenv servei externs a un DNS específic
- **Reenviador condicional:** reenv dominis específics a un DNS diferent

La configuració es fa a `named.conf.options` (opcions), `named.conf.local` (declaració de zones) i fitxers individuals de zona.

---

<a id="servidor"></a>

## Bloc 1. Preparar Ubuntu Server

### 1.1 Assignar el nom i comprovar les interfícies

Fes servir el nom complet assignat al servidor i comprova les interfícies i la ruta per defecte:

```bash
sudo hostnamectl set-hostname nsl
sudo nano /etc/hosts
```

Conserva l'entrada de `localhost` i adapta la línia local del servidor. Aquí `XX` és l'identificador de domini de la llegenda; per exemple, si és `17`, escriu `nsl.serveis17.test`:

```text
127.0.1.1 nsl.serveisXX.test nsl
```

Comprova el nom, les interfícies i la ruta per defecte:

```bash
hostname
hostname -f
ip -br address
ip route
```

`hostname -f` ha de mostrar el nom complet. Identifica el nom real de la interfície de xarxa (`enp0s3`, `ens33` o un altre); no donis per fet que es diu `eth0`.

<a id="ip-estatica"></a>

### 1.2 Configurar una IP estàtica

Els exemples per a cada classe es troben al punt 0. Aquesta és la mateixa configuració inicial, abans de tenir BIND operatiu, expressada amb marcadors generals. Edita el fitxer Netplan existent dins de `/etc/netplan/` i conserva'n la resta de la configuració necessària. Substitueix `INTERFICIE_REAL` pel nom trobat amb `ip -br link`, `C` pel tercer octet assignat, `X` pel darrer octet del servidor i `G` pel darrer octet de la passarel·la confirmada:

```yaml
network:
  version: 2
  ethernets:
    INTERFICIE_REAL:
      dhcp4: false
      addresses:
        - 192.168.C.X/24
      routes:
        - to: default
          via: 192.168.C.G
      nameservers:
        addresses:
          - 8.8.8.8
          - 8.8.4.4
```

No escriguis els marcadors literalment: una interfície anomenada `INTERFICIE_REAL` al YAML no configura la targeta real. La passarel·la ha de ser la del segment del laboratori; els exemples `.1` i `.254` apareixen en materials diferents i cap no s'ha de donar per correcte sense confirmar-lo. No dedueixis la passarel·la `192.168.C.G` de la passarel·la del Windows si aquest és en una altra xarxa.

Abans d'instal·lar i provar BIND, el servidor pot utilitzar els DNS externs indicats als exemples del punt 0. **Quan BIND ja funcioni i hagi superat la prova del bloc 2**, edita el mateix YAML i substitueix la llista de `nameservers` per `192.168.C.X`; conserva la IP estàtica i la ruta:

```yaml
      nameservers:
        addresses:
          - 192.168.C.X
```

Aquest canvi és manual i afecta el resolutor d'Ubuntu; configurar Zorin no modifica Netplan. El reenviador `8.8.8.8` de BIND es manté a `named.conf.options` i és independent del DNS configurat a Netplan. Per evitar una dependència circular, no posis el mateix BIND com a reenviador de si mateix.

Valida i aplica la configuració:

```bash
sudo netplan generate
sudo netplan try
```

Confirma `netplan try` si la configuració és correcta. Fes aquestes comprovacions tant després de la configuració inicial com després del canvi posterior de DNS:

```bash
ip -br -4 addr
ip -4 route
ip -4 route get 8.8.8.8
resolvectl status
```

Verifica que la interfície té `192.168.C.X/24`, que la ruta de sortida utilitza la passarel·la real i que el DNS actiu és el corresponent a la fase. Una ruta existent no garanteix que el reenviador respongui: comprova també `dig @8.8.8.8 google.com A` quan les eines DNS estiguin instal·lades. Després de configurar el DNS propi, comprova el resolutor del servidor amb `resolvectl query google.com`. Si no hi ha IPv4 o ruta, revisa la interfície i el YAML abans de diagnosticar BIND.

---

<a id="bind"></a>

## Bloc 2. Instal·lar i protegir BIND9

### 2.1 Instal·lació

Instal·la el servei i les eines de diagnosi:

```bash
sudo apt update
sudo apt install bind9 bind9-utils dnsutils
```

Els fitxers principals que utilitzaràs són:

| Fitxer | Contingut |
|---|---|
| `/etc/bind/named.conf` | Configuració principal i inclusió dels altres fitxers. |
| `/etc/bind/named.conf.options` | Opcions generals, ACL, recursió i reenviadors. |
| `/etc/bind/named.conf.local` | Declaracions de les zones del laboratori. |
| `/etc/bind/zones/` | Ubicació proposada per als fitxers de les zones primària directa i inversa; també poden ser a `/etc/bind/`. |

### 2.2 Limitar les consultes i establir el reenviador absolut

Edita `/etc/bind/named.conf.options`. En aquest exemple, `C` és el tercer octet de la xarxa i `X` és el darrer octet de la IP del servidor. Substitueix-los abans de desar el fitxer:

```conf
acl "xarxa_local" {
    127.0.0.1;
    192.168.C.0/24;
};

options {
    directory "/var/cache/bind";

    recursion yes;
    allow-query { xarxa_local; };
    allow-recursion { xarxa_local; };
    allow-transfer { none; };
    listen-on { 127.0.0.1; 192.168.C.X; };

    forwarders {
        8.8.8.8;
    };
    forward only;
};
```

La llista `xarxa_local` limita les consultes i la recursió al mateix servidor i als equips del laboratori. `forward only;` fa que les consultes externes s'enviïn al reenviador, en lloc de començar una cerca iterativa des del servidor. No habilitis la recursió per a qualsevol origen ni obris les transferències de zona globalment.

Comprova la sintaxi, reinicia el servei i consulta un domini extern:

```bash
sudo named-checkconf
sudo systemctl restart bind9
sudo systemctl status bind9
dig @127.0.0.1 google.com A
```

La resposta ha de tenir `status: NOERROR` i una adreça a la secció `ANSWER`. Si no és així, no continuïs amb les zones fins a resoldre la configuració o la connectivitat.

Un cop funcioni, torna al [punt 1.2](#ip-estatica) per canviar i comprovar el DNS de Netplan. Aquesta modificació no canvia els reenviadors de BIND.

> **[CAPTURA 1 — Identitat, xarxa i reenviament absolut]** Inclou `hostname -f`, les interfícies i la ruta del servidor, i la consulta `dig @127.0.0.1 google.com A`. Ha de quedar clar que la consulta s'ha fet al BIND local i que ha retornat una resposta vàlida; no presentis sortides d'exemple com si fossin de la teva màquina.

---

<a id="zones"></a>

## Bloc 3. Crear les zones directa i inversa

### 3.1 Declarar les zones

Crea el directori dels fitxers de zona:

```bash
sudo mkdir -p /etc/bind/zones
```

Edita `/etc/bind/named.conf.local` i declara la zona pròpia i la zona inversa del segment `/24`. Substitueix `XX` pel codi de la zona, `C` pel tercer octet de la xarxa i `IP_SECUNDARI_AUTORITZAT` per la IP real del secundari del company:

```conf
zone "serveisXX.test" {
    type primary;
    file "/etc/bind/zones/db.serveisXX.test";
    allow-transfer { IP_SECUNDARI_AUTORITZAT; };
    notify yes;
};

zone "C.168.192.in-addr.arpa" {
    type primary;
    file "/etc/bind/zones/db.192.168.C";
    allow-transfer { IP_SECUNDARI_AUTORITZAT; };
    notify yes;
};
```

`primary` és el terme actual de BIND per al servidor que manté la zona editable; en configuracions antigues també es pot trobar `master`. La zona inversa d'una xarxa `192.168.C.0/24` es forma invertint els tres primers octets: `C.168.192.in-addr.arpa`.

Escriu les declaracions directament a `named.conf.local`, com en aquest guió. Si utilitzes un fitxer separat, inclou-lo des de `named.conf.local` amb `include "/etc/bind/NOM_REAL_DEL_FITXER";`, fora dels blocs de zona, i no declaris la mateixa zona dues vegades. Cada ruta `file` ha de coincidir exactament amb el fitxer que crearàs; crear una carpeta no hi mou automàticament els fitxers.

#### Alternativa: fitxers directament a `/etc/bind/`

Si BIND no troba o no pot llegir els fitxers a `/etc/bind/zones/`, comprova primer la ruta real, els permisos i el missatge del servei. Per exemple, `file not found` pot indicar que els fitxers són a `/etc/bind/` i no a `/etc/bind/zones/`. En aquest cas, pots conservar o crear **els fitxers primaris directament a `/etc/bind/`**.

Substitueix les directrius `file` dels dos blocs anteriors per aquestes, mantenint la resta de cada declaració:

```conf
// Dins del bloc de la zona directa
file "/etc/bind/db.serveisXX.test";

// Dins del bloc de la zona inversa
file "/etc/bind/db.192.168.C";
```

Substitueix `XX` i `C` també en els noms dels fitxers. Si ja els tens a `/etc/bind/`, no cal moure'ls. Si els tens en una altra ubicació, comprova'n el contingut i la destinació abans de copiar-los; no sobreescriguis fitxers existents sense revisar-los. En els punts següents, crea o edita els fitxers a la ubicació que hagis triat i adapta les rutes de les ordres `named-checkzone` a aquesta mateixa ubicació. La còpia de la zona **secundària** continua a `/var/cache/bind/`, com s'indica al bloc 4.

Canviar de directori no resol necessàriament un problema de permisos: comprova que BIND pugui llegir els fitxers i consulta `sudo journalctl -u bind9 -n 50 --no-pager` si continua fallant. El [cas documentat a classe](./04_Guia_incidencies_DNS_BIND9.md#6-les-rutes-apunten-a-zones-però-la-carpeta-està-buida) mostra aquesta alternativa.

### 3.2 Crear el fitxer de zona directa

Pots partir de `/etc/bind/db.local`, però elimina o adapta els registres de loopback que no corresponguin al teu domini. El fitxer ha de contenir:

- Un registre `SOA` amb el servidor primari, el contacte administratiu i els temporitzadors.
- Un registre `NS` per al servidor autoritatiu.
- Registres `A` per al servidor (`nsl`), el gateway (`gw`) i el client.
- Un àlies `server` que apunti al nom canònic del servidor.

Desa l'estructura següent a `/etc/bind/zones/db.serveisXX.test` o, si has triat l'alternativa, a `/etc/bind/db.serveisXX.test`. Substitueix també `XX` al nom del fitxer. Substitueix `XX` pel codi de la zona, `C` pel tercer octet, `X` per l'últim octet del servidor, `Y` pel del client i `G` pel de la passarel·la confirmada:

```dns
$TTL 604800
@   IN  SOA nsl.serveisXX.test. admin.serveisXX.test. (
        2026113001 ; serial: incrementa'l cada vegada que edites la zona
        3600       ; refresh
        900        ; retry
        2419200    ; expire
        86400 )    ; negative cache TTL

@       IN  NS      nsl.serveisXX.test.
nsl     IN  A       192.168.C.X
gw      IN  A       192.168.C.G
client  IN  A       192.168.C.Y
server  IN  CNAME   nsl.serveisXX.test.
```

Canvia les adreces pels valors reals assignats. El punt final dels FQDN dins d'un fitxer de zona indica que són noms absoluts; ometre'l pot fer que BIND hi afegeixi el domini de la zona.

### 3.3 Crear el fitxer de zona inversa

La zona inversa ha d'incloure els registres `PTR` corresponents als noms que has publicat a la zona directa:

```dns
$TTL 604800
@   IN  SOA nsl.serveisXX.test. admin.serveisXX.test. (
        2026113001
        3600
        900
        2419200
        86400 )

@       IN  NS      nsl.serveisXX.test.
X       IN  PTR     nsl.serveisXX.test.
G       IN  PTR     gw.serveisXX.test.
Y       IN  PTR     client.serveisXX.test.
```

En aquest fitxer, `X`, `Y` i `G` són només els últims octets de les adreces del servidor, del client i de la passarel·la (no escriguis la IP completa al camp `PTR`). `C` continua sent el tercer octet de la xarxa. Desa el fitxer com `/etc/bind/zones/db.192.168.C` o, si has triat l'alternativa, com `/etc/bind/db.192.168.C`. Substitueix `C` al nom i incrementa el número de sèrie del `SOA` cada vegada que canviïs les dades de la zona.

### 3.4 Validar i provar les zones

Abans de reiniciar BIND, substitueix `XX` i `C` pels valors assignats i valida la configuració general i cadascun dels fitxers. Aquestes ordres utilitzen `/etc/bind/zones/`; si has triat l'alternativa, elimina `zones/` de les dues rutes:

```bash
sudo named-checkconf
sudo named-checkzone serveisXX.test /etc/bind/zones/db.serveisXX.test
sudo named-checkzone C.168.192.in-addr.arpa /etc/bind/zones/db.192.168.C
sudo named-checkconf -z
```

Si les comprovacions no mostren errors, reinicia el servei i consulta el DNS local:

```bash
sudo systemctl restart bind9
sudo systemctl status bind9
dig @192.168.C.X nsl.serveisXX.test A
dig @192.168.C.X server.serveisXX.test A
dig @192.168.C.X gw.serveisXX.test A
dig @192.168.C.X client.serveisXX.test A
dig @192.168.C.X -x 192.168.C.X
dig @192.168.C.X -x 192.168.C.Y
dig @192.168.C.X serveisXX.test SOA +norecurse
```

Comprova que els noms resolen a les adreces assignades, que la consulta inversa retorna el FQDN esperat i que el SOA de la zona pròpia apareix a `ANSWER SECTION` amb la marca `aa`. `named-checkzone` valida el fitxer indicat, però no demostra que BIND tingui declarada i carregada la zona. `named-checkconf -z` comprova la configuració en disc i carrega les zones primàries per validar-les; després cal aplicar la configuració i consultar el servei actiu. Si falta la zona, revisa les inclusions i les rutes. Una resposta `NXDOMAIN` no demostra per si sola que la zona pròpia s'hagi carregat.

> **[CAPTURA 2 — Zones directa i inversa]** Mostra els registres dels dos fitxers de zona i les sortides de `named-checkconf` i `named-checkzone` per a cada zona. Afegeix consultes `dig` de la zona directa (inclòs l'àlies) i una consulta inversa; han de correspondre a les IP i als noms assignats al teu laboratori.

---

<a id="secundaria"></a>

## Bloc 4. Configurar la zona secundària i les transferències

En aquesta pràctica hi ha dues tasques relacionades però diferents:

1. Configurar el teu servidor com a **secundari** de `waytoit.test`, descarregant la zona del seu servidor primari.
2. Autoritzar el servidor secundari del teu company perquè pugui obtenir una còpia de la teva zona `serveisXX.test`.

Una transferència només funcionarà si hi ha connectivitat entre els servidors i el primari autoritza explícitament la IP del secundari. Coordina les dades amb el company i el docent.

### 4.1 El teu servidor com a secundari de `waytoit.test`

Afegeix a `/etc/bind/named.conf.local` una declaració de zona secundària. Substitueix `IP_DEL_SERVIDOR_PRIMARI` per l'adreça del servidor mestre de `waytoit.test` que t'hagi indicat el docent:

```conf
zone "waytoit.test" {
    type secondary;
    file "/var/cache/bind/db.waytoit.test";
    primaries { IP_DEL_SERVIDOR_PRIMARI; };
};
```

En versions o exemples antics de BIND es pot trobar `slave` en lloc de `secondary`, i `masters` en lloc de `primaries`. Fes servir una sola sintaxi coherent amb la versió instal·lada. El servidor primari de `waytoit.test` ha de permetre la transferència cap a la IP del teu secundari.

Valida i carrega la nova declaració abans de demanar-ne l'actualització:

```bash
sudo named-checkconf -z && sudo rndc reload
```

Si la validació o la recàrrega fallen, corregeix l'error abans de continuar. Substitueix el marcador per la IP real del primari i comprova'n el SOA:

```bash
ip -4 route get IP_DEL_SERVIDOR_PRIMARI
dig @IP_DEL_SERVIDOR_PRIMARI waytoit.test SOA +norecurse
dig @IP_DEL_SERVIDOR_PRIMARI waytoit.test SOA +norecurse +tcp
```

Quan el primari respongui, demana al secundari que comprovi si hi ha actualitzacions:

```bash
sudo rndc refresh waytoit.test
sudo journalctl -u bind9 -n 50 --no-pager
dig @127.0.0.1 waytoit.test SOA +norecurse
```

La còpia secundària es desa a `/var/cache/bind` i no s'edita manualment. Compara els serials dels SOA del primari i del secundari i comprova que aquest últim respon amb `aa`. Si `rndc refresh` diu `no matching zone`, revisa el nom, la declaració, les inclusions i la configuració carregada abans de diagnosticar la transferència. Si no es descarrega o no respon, comprova la IP del primari, la connectivitat i l'autorització `allow-transfer` al primari; les transferències necessiten DNS per TCP/53. Una resposta SOA per TCP comprova la comunicació, però no demostra que la transferència estigui autoritzada. Un `connection refused` o un `timed out` tampoc no identifiquen, per si sols, un problema d'autorització. `rndc refresh` demana una comprovació d'actualització; no és el mateix que editar el fitxer d'una zona primària.

### 4.2 Autoritzar el secundari perquè copiï la teva zona

A les declaracions de les teves zones primàries, limita `allow-transfer` a la IP del servidor secundari del company. `notify yes;` activa les notificacions als secundaris identificats per BIND, però `allow-transfer` per si sol no afegeix el company a la llista de destinataris de notificacions. El secundari també pot comprovar actualitzacions amb `rndc refresh` o segons el temporitzador SOA. No utilitzis `allow-transfer { any; };`.

Després de validar i reiniciar el servei, demana al company que configuri la seva zona secundària i comprova la transferència des dels dos extrems. Substitueix `IP_SECUNDARI` per l'adreça real del servidor secundari, no pel text del marcador:

```bash
dig @192.168.C.X serveisXX.test SOA +norecurse
dig @IP_SECUNDARI serveisXX.test SOA +norecurse
dig @IP_SECUNDARI serveisXX.test NS +norecurse
```

La resposta del secundari ha de ser autoritativa (`aa`) i tenir el mateix serial que el primari. Si edites la zona, incrementa el serial i torna a validar-la abans de recarregar BIND; després comprova que el secundari s'ha actualitzat.

> **[CAPTURA 3 — Zona secundària i transferència]** Documenta les dues parts: `waytoit.test` descarregada al teu servidor secundari i la teva zona pròpia consultable des del secundari del company. Identifica quin equip fa de primari i quin de secundari en cada cas, i mostra les consultes i els serials que permeten comprovar les dades transferides.

---

<a id="condicional"></a>

## Bloc 5. Configurar el reenviador condicional

Per enviar les consultes de `escolapia.cat` al servidor DNS concret indicat pel PDF (`81.88.57.102`), afegeix aquesta zona a `/etc/bind/named.conf.local`. Si el docent et proporciona una altra IP, utilitza la que t'indiqui:

```conf
zone "escolapia.cat" {
    type forward;
    forwarders { 81.88.57.102; };
    forward only;
};
```

Abans d'executar les proves, substitueix `C` pel tercer octet de la teva xarxa i `X` pel darrer octet de la IP del servidor DNS. Després, valida la configuració, reinicia BIND i consulta un nom del domini indicat:

```bash
sudo named-checkconf
sudo systemctl restart bind9
dig @192.168.C.X escolapia.cat NS
```

També pots comprovar-ho amb `nslookup`:

```text
nslookup
> server 192.168.C.X
> set type=NS
> escolapia.cat
> exit
```

La resposta dependrà de la connectivitat i de les dades vigents del domini. Registra el que has observat; no copiïs una resposta d'exemple ni donis per fet que un domini extern sempre retorna els mateixos valors.

---

<a id="client"></a>

## Bloc 6. Configurar i provar el client

Configura el client amb `192.168.C.Y/24`, amb la `Y` obtinguda del Windows físic segons la [llegenda](#marcadors), la passarel·la confirmada `192.168.C.G` i el DNS `192.168.C.X` (la IP d'Ubuntu). El client i el servidor han d'estar al mateix segment de xarxa. Si el perfil encara té DNS públics, substitueix-los pel servidor del laboratori i reactiva'l.

En les consultes següents, substitueix `XX` pel mateix identificador de domini indicat a la llegenda, i `C.X` per la IP real del servidor DNS.

Des del client, comprova:

1. La connectivitat IP amb el servidor DNS.
2. La resolució del servidor i dels noms de la zona pròpia.
3. La resolució inversa de la IP del servidor.
4. La resolució d'un domini extern mitjançant el reenviador absolut.
5. La resolució de `escolapia.cat` mitjançant el reenviador condicional.

Exemples de comprovació des d'un client Linux:

```bash
ip address
ip route
resolvectl status
dig @192.168.C.X nsl.serveisXX.test A
dig @192.168.C.X -x 192.168.C.X
dig @192.168.C.X google.com A
dig @192.168.C.X escolapia.cat NS
dig nsl.serveisXX.test A
```

Les consultes amb `@` trien el servidor només per a aquella ordre; l'última, sense `@`, comprova també el resolutor habitual del client. Confirma la configuració efectiva amb `resolvectl status` i, si cal, amb `nmcli device status` i `nmcli -f IP4.ADDRESS,IP4.DNS device show INTERFICIE_REAL`. Si fas servir Windows, pots comprovar el servidor configurat amb `ipconfig /all` i consultar noms amb `nslookup`. No confonguis un error de `ping` amb un error DNS: ICMP pot estar filtrat encara que la resolució del nom funcioni.

> **[CAPTURA 4 — Client i proves de resolució]** Mostra que el client utilitza la IP del servidor DNS del laboratori i les consultes a un nom propi, la IP del servidor amb `-x`, `google.com` i `escolapia.cat`. Deixa visibles el servidor consultat i els resultats; si fas servir Windows, pots aportar la sortida equivalent de `nslookup`.

---

<a id="diagnosi"></a>

## Bloc 7. Validació i diagnosi d'errors

Consulta la [guia d'incidències DNS i BIND9](./04_Guia_incidencies_DNS_BIND9.md) per als casos observats a classe, les proves realitzades i els resultats que encara van quedar pendents.

| Símptoma | Què cal revisar |
|---|---|
| `SERVFAIL` en una consulta externa | IPv4 i ruta del servidor, consulta directa al reenviador, `forward only;` i registres del servei. |
| Zorin no pot reservar la IP | Registre de NetworkManager, `Y` obtinguda del Windows físic i possibles adreces duplicades. |
| `NXDOMAIN` o `ANSWER: 0` per a la zona pròpia | Nom consultat, SOA i marca `aa`, inclusions, declaració, ruta del fitxer i registre corresponent. |
| `file not found` en validar les zones | Que les rutes `file` coincideixin amb els fitxers reals i que BIND els pugui llegir. |
| `REFUSED` | ACL, `allow-query`, `allow-recursion` i que el client consulti el servidor correcte. |
| No hi ha resposta de la zona inversa | Declaració `in-addr.arpa`, octets invertits i registre `PTR` amb el darrer octet correcte. |
| Error a `named-checkzone` | Nom de zona, punt final dels FQDN, parèntesis del `SOA` i serial. |
| La zona secundària no es descarrega | IP i disponibilitat del primari, autorització `allow-transfer`, port TCP/53 i registres de BIND als dos servidors. |
| `rndc refresh` retorna `no matching zone` | Nom, declaració secundària, inclusions i configuració carregada; després comprova la transferència. |
| El secundari conserva dades antigues | Serial no incrementat al primari o actualització encara pendent. |
| El client no resol noms propis | DNS del client, connectivitat amb el servidor i ACL que permet les consultes des de la xarxa local. |

Per revisar l'estat i els registres del servei, adapta les rutes dels fitxers de zona a la ubicació triada (`/etc/bind/zones/` o `/etc/bind/`):

```bash
sudo named-checkconf
sudo named-checkzone serveisXX.test /etc/bind/zones/db.serveisXX.test
sudo named-checkzone C.168.192.in-addr.arpa /etc/bind/zones/db.192.168.C
sudo systemctl status bind9
sudo journalctl -u bind9 -n 50 --no-pager
```

---

<a id="evidencies"></a>

## Bloc 8. Memòria, evidències i lliurament

Prepara una memòria amb captures pròpies i llegibles que permetin verificar:

- El nom del servidor (`hostname` i `hostname -f`) i la seva configuració de xarxa.
- El DNS del servidor apuntant a la seva pròpia IP quan BIND ja funciona.
- Les opcions de `named.conf.options` i una consulta externa resolta mitjançant el reenviador.
- Els registres de les zones directa i inversa, les validacions i les consultes de comprovació.
- Les zones declarades a `named.conf.local`, inclosa `waytoit.test` com a secundària.
- La transferència de la zona pròpia cap al secundari autoritzat i la disponibilitat de la zona secundària.
- El reenviador condicional per a `escolapia.cat` i la seva comprovació amb `nslookup` o `dig`.
- La configuració DNS del client i la resolució des del client.
- Les fonts consultades i una declaració clara sobre si has utilitzat IA i per a quines parts de la feina.

Inclou les comandes utilitzades, els resultats observats i una conclusió breu per a cada prova. Les captures han de sortir de les màquines del laboratori; no inventis resultats ni presentis exemples com si fossin evidències pròpies.

El format, el nom del fitxer i la plataforma de lliurament són els que indiqui el docent.

---

<a id="rubrica"></a>

## Bloc 9. Rúbrica d'avaluació

La pràctica s'avalua sobre **10 punts**. Els nivells descriuen el grau d'assoliment de cada criteri.

| Criteri | Inicial | Bàsic | Assolit | Avançat |
|---|---|---|---|---|
| **1. Preparació del servidor i configuració de xarxa (1 p.)** | No configura el servidor o no es pot comprovar la seva connectivitat. **0 punts** | Configuració incompleta o amb errors d'adreçament, nom o ruta. **0,25 punts** | Configura la IP estàtica i el nom del servidor, però deixa alguna comprovació pendent. **0,5 punts** | Configura correctament IP, ruta, hostname i FQDN, i comprova les interfícies i la connectivitat. **1 punt** |
| **2. Instal·lació de BIND9, reenviament absolut i seguretat (1 p.)** | BIND9 no funciona o no configura els reenviadors. **0 punts** | Instal·la el servei, però la configuració és incompleta o presenta errors importants. **0,25 punts** | Configura els reenviadors i el servei funciona, però les consultes o les restriccions d'accés són incompletes. **0,5 punts** | Instal·la BIND9, configura el reenviador absolut i limita consultes i recursió a la xarxa del laboratori; valida i comprova el servei. **1 punt** |
| **3. Zona primària directa (1,25 p.)** | No crea la zona o no resol cap nom propi. **0 punts** | La zona o el fitxer tenen errors i només resolen parcialment. **0,3125 punts** | La zona funciona i conté els registres principals, però hi ha mancances o validacions pendents. **0,625 punts** | Configura i valida el SOA, NS, registres A i àlies CNAME; les consultes retornen els noms i les IP assignades. **1,25 punts** |
| **4. Zona inversa i registres PTR (1 p.)** | No configura la zona inversa o no obté cap resolució PTR. **0 punts** | La zona està declarada, però conté errors d'adreçament, de nom o de sintaxi. **0,25 punts** | La zona inversa funciona parcialment o no s'han validat tots els PTR demanats. **0,5 punts** | Configura i valida la zona inversa amb els PTR corresponents, i comprova que les IP resolen als FQDN esperats. **1 punt** |
| **5. Zona secundària i transferències (1,25 p.)** | No configura la zona secundària ni autoritza una transferència. **0 punts** | Fa una part de la tasca, però la zona no es descarrega o la transferència no està ben autoritzada. **0,3125 punts** | Configura la zona secundària o autoritza la transferència de la zona pròpia, però no demostra correctament totes dues parts. **0,625 punts** | Configura `waytoit.test` com a zona secundària i autoritza només el secundari assignat a transferir la zona pròpia; comprova les dades i el serial. **1,25 punts** |
| **6. Reenviador condicional per a `escolapia.cat` (0,75 p.)** | No configura el reenviador condicional ni comprova el domini. **0 punts** | Declara la zona, però amb errors o sense una consulta de comprovació. **0,1875 punts** | Configura el reenviador i fa una consulta, però no interpreta el resultat o no valida la configuració. **0,375 punts** | Configura el reenviament condicional al servidor indicat, valida BIND i comprova la resolució amb `dig` o `nslookup`. **0,75 punts** |
| **7. Configuració del client i proves de resolució (1 p.)** | No configura el client per utilitzar el servidor DNS del laboratori. **0 punts** | Configura parcialment el client o les proves no arriben al servidor correcte. **0,25 punts** | El client consulta el servidor i resol alguns noms, però no comprova tots els casos demanats. **0,5 punts** | Configura el DNS del client i comprova la zona pròpia, la resolució inversa, un domini extern i el reenviador condicional. **1 punt** |
| **8. Validació, diagnosi i resolució d'incidències (1 p.)** | No valida la configuració ni documenta els errors. **0 punts** | Fa poques comprovacions i no relaciona els errors amb possibles causes. **0,25 punts** | Utilitza algunes eines de diagnosi i corregeix part dels problemes, però explica poc el procés. **0,5 punts** | Utilitza `named-checkconf`, `named-checkzone`, l'estat i els registres de BIND per detectar errors, comprovar les hipòtesis i justificar les solucions. **1 punt** |
| **9. Memòria, evidències i lliurament (1,25 p.)** | No lliura la memòria o les evidències no permeten comprovar la pràctica. **0 punts** | Lliurament desordenat o incomplet, amb captures insuficients o poc llegibles. **0,3125 punts** | Memòria comprensible amb la majoria de captures, però amb alguna prova, explicació o dada pendent. **0,625 punts** | Lliura el fitxer en el format i amb la nomenclatura indicats; la memòria està ordenada i inclou captures pròpies, comandes, resultats i conclusions de les proves principals. **1,25 punts** |
| **10. Fonts i declaració d'ús d'IA (0,5 p.)** | No indica les fonts ni declara si ha utilitzat IA. **0 punts** | Esmenta fonts o l'ús d'IA, però de manera incompleta. **0,125 punts** | Inclou les fonts principals i declara l'ús o no ús d'IA, amb algun detall pendent. **0,25 punts** | Identifica les fonts consultades i declara clarament si ha utilitzat IA i per a quines parts de la feina. **0,5 punts** |
| **Total** |  |  |  | **10 punts** |

<a id="fonts"></a>

## Fonts i autoria

### Material docent de partida

Aquesta guia adapta les diapositives 7–35 de **UD3.AA3. Servidor Linux DNS BIND**, Carlos Alonso Martínez, versió `v20250808`. El material original indica llicència **CC BY-NC-ND 4.0**; aquesta adaptació s'ha preparat amb autorització expressa de l'autor. Es manté la referència a l'autoria i al fitxer original `AA3_DNS_Linux.pdf`, que no s'inclou en aquest repositori.

Les diapositives 4–5 i 28–33 contenen valors d'adreçament que no coincideixen completament. Els punts afectats s'han assenyalat a l'apartat [Escenari i dades del laboratori](#escenari); prevalen les dades que assigni el docent.

### Documentació tècnica

- [Ubuntu Server — DNS](https://ubuntu.com/server/docs/how-to/networking/install-dns/)
- [BIND 9 Administrator Reference Manual](https://bind9.readthedocs.io/en/latest/)
- [BIND 9 — pàgina oficial d'ISC](https://www.isc.org/bind/)
- [Microsoft — requisits del sistema per a Windows 11](https://www.microsoft.com/en-us/windows/windows-11-specifications)
- [Microsoft — final del suport de Windows 10](https://learn.microsoft.com/en-us/lifecycle/announcements/windows-10-end-of-support)
- [Guia de serveis de noms DNS del repositori](../01_Serveis_De_Noms.md)
- [Comandes bàsiques de diagnosi DNS del repositori](../02_Comandes_DNS.md)

---

**Navegació:** [← Control DNS](./03_Control_01_DNS_Solucionari.md) · [↑ Índex](../../README.md#ra02-practiques)

---
