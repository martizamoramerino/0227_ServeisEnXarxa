![Solucionari Examen](../Imatges/Practiques_i_Examen/06_Control_DHCP_Recuperacio/00-portada-solucionari-dhcp.png)

---


**Navegació:** [? Control DHCP](./05_Control_DHCP_Solucionari.md) · [? Índex](../../README.md#pràctiques-i-examen) · 
# RA01 · Solucionari del control de recuperació de DHCP

Aquest document recull els enunciats del **control de recuperació de la RA1** sobre DHCP i Kea, amb les respostes raonades. Les adreces IP, les ordres i els paràmetres es corresponen amb l'examen de recuperació. Quan una incidència admet diverses causes, s'indica quina informació es pot concloure i què cal comprovar abans d'aplicar una solució.

## 1. Coneixements fonamentals sobre DHCP (2 punts)

### Enunciat

Marca una única resposta correcta a cada pregunta. **Cada encert val 0,25 punts i cada error resta 0,10 punts**, d'acord amb les instruccions de l'examen.

**1.1. Quina és la funció principal d'un servidor DHCP?**

- a) Traduir noms de domini a adreces IP.
- b) Proporcionar automàticament la configuració de xarxa als clients.
- c) Controlar l'accés a les pàgines web.
- d) Connectar físicament els ordinadors d'una xarxa.

**1.2. Què representa el pool d'un servidor DHCP?**

- a) La llista de servidors DNS disponibles.
- b) Les adreces MAC dels ordinadors connectats.
- c) El rang d'adreces IP que es poden assignar dinàmicament.
- d) Les adreces IP dels routers de la xarxa.

**1.3. Si un administrador modifica la porta d'enllaç configurada al servidor DHCP, quan rebran normalment els clients aquesta nova informació?**

- a) Quan obtinguin o renovin la concessió DHCP.
- b) Immediatament, sense cap comunicació amb el servidor.
- c) Únicament quan es formategi l'ordinador.
- d) Mai, perquè DHCP només distribueix adreces IP.

**1.4. Quin és l'ordre correcte dels missatges del procés DORA?**

- a) Discover ? Request ? Offer ? Acknowledge.
- b) Request ? Discover ? Offer ? Acknowledge.
- c) Discover ? Offer ? Acknowledge ? Request.
- d) Discover ? Offer ? Request ? Acknowledge.

**1.5. Quin protocol de transport i quins ports utilitza habitualment DHCPv4?**

- a) TCP 80 i 443.
- b) UDP 53 per al servidor i 54 per al client.
- c) UDP 67 per al servidor i 68 per al client.
- d) TCP 67 per al client i 68 per al servidor.

**1.6. Un ordinador configurat per DHCP obté l'adreça `169.254.18.40`. Què indica habitualment?**

- a) Que disposa d'una configuració correcta per accedir a Internet.
- b) Que el servidor DHCP li ha assignat una IP pública.
- c) Que s'ha autoconfigurat una IP d'enllaç local perquè no ha obtingut una concessió DHCP.
- d) Que el router ha assignat una IP reservada.

**1.7. Quin servei permet resoldre noms de domini, com `www.exemple.cat`, a adreces IP?**

- a) DHCP.
- b) DNS.
- c) FTP.
- d) SSH.

**1.8. Quina de les ordres següents permet consultar les rutes de xarxa, inclosa la porta d'enllaç per defecte, en un client Linux?**

- a) `sudo apt update`
- b) `systemctl status`
- c) `hostname`
- d) `ip route`

### Resposta

| Pregunta | Opció correcta | Justificació |
|---|---|---|
| **1.1** | **b)** | DHCP proporciona als clients la configuració de xarxa, com la IP, la màscara, la porta d'enllaç i els DNS. |
| **1.2** | **c)** | El *pool* és el conjunt o interval d'adreces des del qual el servidor pot concedir IP dinàmicament. |
| **1.3** | **a)** | Els canvis en les opcions de DHCP arriben habitualment quan el client obté una nova concessió o renova l'actual; no es propaguen de manera instantània per si sols. |
| **1.4** | **d)** | La seqüència és **Discover ? Offer ? Request ? Acknowledge**. |
| **1.5** | **c)** | DHCPv4 utilitza **UDP 67** al servidor i **UDP 68** al client. |
| **1.6** | **c)** | `169.254.18.40` pertany al rang d'enllaç local `169.254.0.0/16` (APIPA). Sol aparèixer quan no s'ha obtingut una concessió DHCP. |
| **1.7** | **b)** | DNS permet consultar dades associades als noms de domini, com les seves adreces IP. |
| **1.8** | **d)** | `ip route` mostra la taula d'encaminament, inclosa la ruta per defecte quan existeix. |

**Plantilla de respostes:** `1.1 b · 1.2 c · 1.3 a · 1.4 d · 1.5 c · 1.6 c · 1.7 b · 1.8 d`.

## 2. Procés DORA — Assignació inicial d'una IP (1,5 punts)

### Enunciat

Un ordinador amb Zorin OS es connecta per primera vegada a una xarxa configurada per obtenir una adreça IP automàticament.

**a)** Esquematitza els quatre missatges del procés. Per a cada missatge, indica qui l'envia (client o servidor), si s'envia per *broadcast* o *unicast* i quina és la seva funció. (1 punt)

**b)** Per què el missatge `DHCPREQUEST` de la selecció inicial s'envia per *broadcast*, encara que el client ja hagi rebut una oferta d'un servidor? (0,5 punts)

### Resposta

**a) Missatges de DORA**

| Ordre | Missatge | Qui l'envia? | Mode d'enviament durant la selecció inicial | Funció |
|---|---|---|---|---|
| **1** | `DHCPDISCOVER` | Client ? servidors DHCP | **Broadcast** | El client busca servidors DHCP perquè encara no disposa d'una configuració IP vàlida. |
| **2** | `DHCPOFFER` | Servidor ? client | **Broadcast o unicast**, segons les condicions i les indicacions del client | El servidor ofereix una adreça IP i altres paràmetres de xarxa. |
| **3** | `DHCPREQUEST` | Client ? servidors DHCP | **Broadcast** | El client anuncia l'oferta escollida i sol·licita formalment aquella concessió. |
| **4** | `DHCPACK` | Servidor seleccionat ? client | **Broadcast o unicast**, segons les condicions i les indicacions del client | El servidor confirma la concessió i comunica la configuració que pot utilitzar el client. |

Esquema simplificat:

```text
CLIENT ZORIN                          SERVIDOR DHCP (KEA)
     |                                        |
     | ------ DHCPDISCOVER (broadcast) -----> |
     | <----------- DHCPOFFER -------------- |
     | ------ DHCPREQUEST (broadcast) -----> |
     | <------------ DHCPACK --------------- |
     |                                        |
   Configura la IP i les opcions rebudes
```

**b) Per què el `DHCPREQUEST` inicial és broadcast?**

Perquè **tots els servidors DHCP que hagin presentat una oferta** puguin saber quina ha acceptat el client. El servidor escollit pot confirmar la concessió i la resta poden retirar les seves ofertes i tornar a deixar disponibles les adreces proposades.

Cal diferenciar aquest `DHCPREQUEST` de selecció inicial dels missatges utilitzats en algunes **renovacions posteriors**, que poden enviar-se directament al servidor corresponent (*unicast*).

> **Precisió tècnica:** no s'ha de considerar universal que `DHCPOFFER` i `DHCPACK` siguin sempre *broadcast* ni sempre *unicast*. El comportament depèn de les circumstàncies del client i del servidor. És correcte reconèixer aquesta possibilitat a l'examen.

## 3. Assignació d'adreces IP i reserves (1 punt)

### Enunciat

En una escola, els ordinadors de l'alumnat obtenen automàticament la configuració de xarxa. En canvi, la impressora compartida necessita mantenir sempre la mateixa adreça IP.

**a)** Explica breument la diferència entre l'assignació dinàmica, l'assignació automàtica o permanent i l'assignació mitjançant reserva. (0,5 punts)

**b)** Quines dues dades principals necessitaria l'administrador per crear una reserva DHCP per a la impressora? Per què seria útil fer-ho? (0,5 punts)

### Resposta

**a) Tipus d'assignació DHCP**

- **Dinàmica:** el servidor concedeix una IP disponible d'un *pool* durant un temps determinat. El client pot renovar-la, però aquesta IP no queda necessàriament vinculada al mateix equip per sempre.
- **Automàtica o permanent:** el servidor selecciona una adreça i la manté associada al client de manera permanent o indefinida, segons la implementació.
- **Mitjançant reserva:** l'administrador determina quina IP correspon a un client concret, identificat normalment per la seva adreça MAC o per un identificador de client. L'equip continua utilitzant DHCP, però rep l'adreça reservada.

**b) Dades necessàries per a una reserva**

1. **Adreça MAC** de la impressora (o l'identificador de client que utilitzi el servei).
2. **Adreça IP** que es vol reservar dins de la subxarxa corresponent.

És útil perquè la impressora conservi una adreça coneguda i estable. D'aquesta manera, els ordinadors que la tenen configurada per IP no han de canviar la seva destinació cada vegada que es renoven les concessions. També facilita la seva administració i diagnosi.

## 4. Comprovació del servei DHCP amb Ubuntu i Zorin (1 punt)

### Enunciat

En una pràctica disposem d'un servidor **Ubuntu Server 24.04 LTS amb Kea DHCP** i d'un client **Zorin OS** configurat per obtenir automàticament una adreça IP.

**a)** Indica una ordre o un procediment que utilitzaries a Ubuntu Server per comprovar que el servei Kea DHCP està en execució. Quin resultat esperaries trobar? (0,5 punts)

**b)** Indica com comprovaries a Zorin OS la configuració de xarxa obtinguda. Quines dades revisaries per determinar si la configuració és correcta? (0,5 punts)

### Resposta

**a) A Ubuntu Server**, es pot comprovar l'estat del servei amb:

```bash
sudo systemctl status kea-dhcp4-server
```

El resultat esperat és que el servei aparegui com a **`active (running)`**, sense errors rellevants. Per aprofundir en la comprovació, també es poden consultar els registres:

```bash
sudo journalctl -u kea-dhcp4-server -n 50 --no-pager
```

I validar la sintaxi de la configuració amb:

```bash
sudo kea-dhcp4 -t /etc/kea/kea-dhcp4.conf
```

**Important:** que el servei estigui actiu no demostra per si sol que el client hagi rebut una concessió. Cal comprovar també la interfície configurada, l'arribada de peticions i la configuració efectiva del client.

**b) A Zorin OS**, es poden consultar les adreces i les rutes:

```bash
ip -4 addr
ip route
nmcli device show
```

S'hauria de revisar:

- La **IP** de la interfície activa i la seva **màscara o prefix**.
- Que la IP pertanyi a la **subxarxa i al pool** configurats, excepte si l'equip té una reserva.
- La **porta d'enllaç** i la ruta per defecte.
- Els **servidors DNS** rebuts i, si s'hi mostra, l'origen DHCP de la configuració.

Si s'aplica la configuració de la pregunta següent a un **client sense reserva**, s'esperaria una IP entre `192.168.40.100` i `192.168.40.149`, una màscara `/24`, la porta d'enllaç `192.168.40.1` i els DNS `8.8.8.8` i `1.1.1.1`.

## 5. Interpretació de la configuració de Kea DHCP (2 punts)

### Enunciat

En una xarxa de pràctiques s'ha configurat el servidor Kea DHCP amb el següent fragment del fitxer `kea-dhcp4.conf`. Analitza la configuració i respon les preguntes.

```json
{
  "Dhcp4": {
    "interfaces-config": {
      "interfaces": ["enp0s8"]
    },
    "valid-lifetime": 3600,
    "renew-timer": 900,
    "subnet4": [
      {
        "subnet": "192.168.40.0/24",
        "pools": [
          {
            "pool": "192.168.40.100 - 192.168.40.149"
          }
        ],
        "option-data": [
          {
            "name": "routers",
            "data": "192.168.40.1"
          },
          {
            "name": "domain-name-servers",
            "data": "8.8.8.8, 1.1.1.1"
          }
        ],
        "reservations": [
          {
            "hw-address": "02:11:22:33:44:55",
            "ip-address": "192.168.40.20"
          }
        ]
      }
    ]
  }
}
```

**a)** Identifica la subxarxa configurada i el rang d'adreces IP que Kea pot assignar dinàmicament als clients. (0,5 punts)

**b)** Quina porta d'enllaç i quins servidors DNS rebran els clients? (0,5 punts)

**c)** Un ordinador amb la MAC `02:11:22:33:44:55` es connecta a la xarxa. Quina IP rebrà habitualment i per què, encara que aquesta adreça estigui fora del *pool* dinàmic? (0,5 punts)

**d)** A partir dels paràmetres `renew-timer` i `valid-lifetime`, indica al cap de quant temps intentarà renovar la concessió el client i quant temps serà vàlida si no aconsegueix renovar-la. Expressa els resultats en minuts. (0,5 punts)

### Resposta

**a) Subxarxa i pool dinàmic**

- **Subxarxa:** `192.168.40.0/24` (màscara `255.255.255.0`).
- **Pool:** de `192.168.40.100` a `192.168.40.149`, ambdós extrems inclosos.
- **Capacitat del pool:** `149 - 100 + 1 = 50` adreces possibles.

El servidor està configurat per escoltar a la interfície **`enp0s8`**.

**b) Porta d'enllaç i DNS**

- **Porta d'enllaç:** `192.168.40.1` (opció `routers`).
- **Servidors DNS:** `8.8.8.8` i `1.1.1.1` (opció `domain-name-servers`).

El fet que Kea anunciï aquests DNS no significa que el mateix Ubuntu Server estigui prestant el servei DNS.

**c) Reserva DHCP**

L'equip amb MAC `02:11:22:33:44:55` rebrà habitualment la IP **`192.168.40.20`**, perquè la configuració associa explícitament aquella MAC amb aquesta adreça.

La IP reservada és **fora del pool dinàmic**, però **dins de la subxarxa `192.168.40.0/24`**. Les reserves poden administrar-se de manera diferenciada del conjunt d'adreces assignades dinàmicament.

**d) Temporitzadors de concessió**

| Paràmetre | Valor | Conversió | Significat |
|---|---:|---|---|
| `renew-timer` | `900` segons | **15 minuts** | Moment en què el client intentarà renovar la concessió (T1). |
| `valid-lifetime` | `3600` segons | **60 minuts (1 hora)** | Temps total de validesa de la concessió si no s'aconsegueix renovar. |

Per tant, el client **intentarà renovar al cap de 15 minuts**. Si no aconsegueix renovar la concessió abans que s'esgoti el temps de validesa, **al cap de 60 minuts des de l'inici de la concessió** haurà de deixar d'utilitzar aquella IP. No s'ha de confondre el primer intent de renovació amb la caducitat de l'adreça.

## 6. Diagnosi de problemes de connectivitat (1,5 punts)

### Enunciat

En una xarxa amb la configuració de la pregunta anterior s'han detectat dues incidències.

**Cas A — Ordinador sense configuració DHCP**

Un ordinador Zorin OS presenta la configuració següent:

- IP: `169.254.25.80`
- Màscara: `255.255.0.0`
- No pot comunicar-se amb els equips de la xarxa `192.168.40.0/24`.

**Cas B — Problema amb la porta d'enllaç**

Un segon ordinador presenta:

- IP: `192.168.40.117`
- Màscara: `255.255.255.0`
- Porta d'enllaç configurada: `192.168.40.254`
- Porta d'enllaç real de la xarxa: `192.168.40.1`

L'equip no pot accedir a altres xarxes. Encara no s'ha verificat si la porta d'enllaç incorrecta prové d'una configuració manual o d'una configuració DHCP anterior o diferent.

**Per a cada cas, respon:**

1. Quin és el problema detectat i quina podria ser una causa?
2. Quina comprovació tècnica faries per investigar-lo?
3. Quina acció correctiva proposaries segons el resultat de la comprovació?

**Puntuació:** 0,75 punts per cas.

### Resposta

**Cas A — IP APIPA (`169.254.25.80/16`)**

- **Problema detectat:** el client s'ha autoconfigurat una adreça IPv4 d'enllaç local (**APIPA**) perquè no ha obtingut una concessió DHCP adequada. Aquesta IP no forma part de la xarxa `192.168.40.0/24` esperada.
- **Possible causa:** el servei Kea està aturat, escolta per una interfície incorrecta, el client no és al mateix segment de xarxa, hi ha un problema de connectivitat entre les màquines o el pool no té adreces disponibles. Amb les dades facilitades no es pot afirmar quina és la causa exacta.
- **Comprovació:** verificar la IP i la interfície del client amb `ip -4 addr` o `nmcli device show`; comprovar que Zorin és a la mateixa xarxa interna que el servidor; revisar `sudo systemctl status kea-dhcp4-server` i els missatges del servei amb `journalctl` a Ubuntu.
- **Acció correctiva:** corregir la causa trobada (xarxa de la màquina virtual, interfície, servei o pool) i després provocar una nova sol·licitud de configuració DHCP al client. Verificar que rep una IP del rang previst i les opcions correctes.

**Cas B — Porta d'enllaç incorrecta (`192.168.40.254`)**

- **Problema detectat:** la IP `192.168.40.117/24` pertany a la subxarxa prevista i està dins del pool, però la porta d'enllaç configurada (`192.168.40.254`) **no coincideix** amb la del router real (`192.168.40.1`). Per això el trànsit cap a altres xarxes no s'encamina correctament.
- **Possible causa:** una porta d'enllaç configurada manualment, una concessió DHCP antiga o una resposta d'un servidor DHCP diferent o mal configurat. La causa exacta no es pot determinar només amb les dades indicades.
- **Comprovació:** consultar la ruta per defecte amb `ip route` i la configuració de xarxa amb `nmcli device show`. Comparar els valors efectius amb la configuració de Kea de la pregunta 5 i comprovar si l'equip utilitza DHCP o valors manuals.
- **Acció correctiva:** si l'error és manual, configurar la porta d'enllaç correcta o tornar al mode DHCP segons la política del centre; si prové d'un DHCP incorrecte, corregir el servidor responsable i renovar la concessió. Finalment, verificar que la ruta per defecte apunta a **`192.168.40.1`** i comprovar la connectivitat amb altres xarxes.

> **Criteri de diagnosi:** es poden considerar vàlides altres comprovacions i solucions justificades. Especialment en el cas B, **no s'ha d'assumir que Kea està mal configurat**: el fitxer proporcionat anuncia la porta d'enllaç correcta (`192.168.40.1`).

## 7. Ampliació i administració del servei DHCP (1 punt)

### Enunciat

El servidor Kea de la pregunta 5 utilitza inicialment el pool `192.168.40.100 - 192.168.40.149`.

L'escola amplia les instal·lacions i ara necessita donar servei a **70 ordinadors clients simultàniament**, sense comptar els dispositius que tenen una IP reservada.

**a)** El pool actual és suficient per assignar una IP a tots els ordinadors? Justifica la resposta indicant quantes adreces conté. (0,4 punts)

**b)** Proposa un nou rang d'adreces dinàmiques que permeti donar servei als 70 ordinadors, mantenint la subxarxa `192.168.40.0/24` i sense incloure la porta d'enllaç `192.168.40.1` ni la IP reservada `192.168.40.20`. Justifica breument la teva proposta. (0,6 punts)

### Resposta

**a) Capacitat del pool actual**

El rang va de `192.168.40.100` a `192.168.40.149`, ambdós extrems inclosos. Per tant:

```text
149 - 100 + 1 = 50 adreces disponibles
```

**No és suficient** per assignar simultàniament una IP a 70 ordinadors diferents. En falten **20** com a mínim.

**b) Exemple de nou pool vàlid**

```json
"pool": "192.168.40.100 - 192.168.40.179"
```

Aquest rang proporciona:

```text
179 - 100 + 1 = 80 adreces disponibles
```

És una proposta adequada perquè:

- Permet assignar IP a **70 clients simultanis**, amb **10 adreces addicionals** de marge.
- Totes les IP pertanyen a la subxarxa `192.168.40.0/24`.
- No inclou la porta d'enllaç `192.168.40.1` ni la IP reservada `192.168.40.20`.
- Manté les adreces d'equips reservats separades del pool dinàmic.

**Altres solucions són possibles.** Per exemple, el rang `192.168.40.100 - 192.168.40.169` conté exactament 70 adreces i també compleix l'enunciat, tot i que no deixa marge per a nous clients. S'ha de valorar la coherència de la subxarxa, les exclusions i el recompte, no només una única proposta numèrica.

---

**Final del solucionari · RA01 Recuperació DHCP**





---

**Navegació:** [? Control DHCP](./05_Control_DHCP_Solucionari.md) · [? Índex](../../README.md#pràctiques-i-examen) · 

---

