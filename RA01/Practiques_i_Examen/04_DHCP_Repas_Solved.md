![Portada: activitat resolta de DHCP Kea](../Imatges/Practiques_i_Examen/04_DHCP_Repas_Solved/00-avaluacio-kea-dhcp-portada.png)

---

**Navegació:** [← Activitat d'avaluació](./03_DHCP_Repas_Unsolved.md) · [↑ Índex](../../README.md#ra01-practiques) · [Control DHCP →](./05_Control_DHCP_Solucionari.md)
# Activitat resolta: Desplegament, configuració i anàlisi de Kea DHCP

> **Model de resolució i guia d'evidències.** Aquesta versió serveix per estudiar i preparar la pràctica. Personalitza les explicacions amb les teves paraules i substitueix els marcadors de captura per evidències reals de la teva màquina. No lliuris captures simulades ni exemples com si fossin execucions pròpies.

## Objectiu

Demostrar el domini teòric i pràctic de la gestió d'adreçament IP dinàmic amb Kea DHCP4 en Linux: entendre DORA i el trànsit DHCP, configurar subxarxes, pools i reserves, validar i diagnosticar el servei, provar els clients i representar-ne els components amb un mapa conceptual.

## Escenari i convencions

L'empresa *TechMataró SL* necessita un servidor DHCP per a una xarxa d'oficina `192.168.X.0/24`.

- **`X` representa el tercer octet assignat a l'alumne/a.** Substitueix-lo per un nombre vàlid entre 0 i 255 abans d'executar comandes o desar la configuració.
- Els exemples de configuració d'aquesta guia fan servir **`X = 14`**. Canvia totes les aparicions de `14` pel valor que et correspongui.
- L'enunciat demana la interfície `eth0`. Si el sistema li ha assignat un altre nom, identifica'l amb `ip -br link`, fes servir la interfície real a la configuració i explica aquesta adaptació.
- El nom de servei, el camí del fitxer de configuració i el nom de la interfície poden variar segons la distribució i la instal·lació. Comprova'ls al teu sistema.

## Bloc 1. Fonaments del protocol i anàlisi de tràfic

### 1.1 Procés de negociació DHCP (DORA)

| Fase | Qui l'envia | Funció |
|---|---|---|
| **Discover** | Client → servidor(s) DHCP | El client encara no té una adreça configurada i cerca servidors DHCP disponibles. |
| **Offer** | Servidor → client | El servidor ofereix una adreça i els paràmetres de xarxa que proposa concedir. |
| **Request** | Client → servidor(s) DHCP | El client indica quina oferta accepta. En la selecció inicial s'envia normalment en broadcast perquè els servidors que han ofert una adreça sàpiguen quina s'ha triat. |
| **Acknowledge (ACK)** | Servidor → client | El servidor confirma la concessió i comunica la configuració DHCP acordada. |

#### Broadcast i unicast

En l'intercanvi inicial, el **Discover** i el **Request** són habitualment broadcast. El client encara no té una configuració IP normal i, en la fase de selecció, el Request també informa els altres servidors de quina oferta s'ha acceptat.

L'**Offer** i l'**ACK** poden arribar en broadcast o unicast. La tria depèn, entre altres factors, del *broadcast flag* del missatge DHCP i de si el client pot rebre un paquet unicast abans de configurar la seva adreça. Per tant, no és correcte afirmar que totes quatre fases són sempre broadcast o assignar un únic tipus a Offer i ACK sense mirar les condicions i la captura. La captura mostra què ha passat en aquella xarxa concreta.

<!-- CAPTURA 1: Col·loca aquí una captura pròpia de Wireshark o tcpdump amb la negociació d'un mateix client. Cal que s'hi identifiquin Discover, Offer, Request i ACK, les adreces d'origen/destinació i, si són visibles, els ports. Si no es captura alguna fase, explica-ho al peu. -->
> **[CAPTURA 1 — Negociació DORA]** Insereix una captura pròpia de Wireshark o `tcpdump` amb els missatges del mateix client. Identifica Discover, Offer, Request i ACK; si una fase no apareix, explica per què. La captura ha de permetre llegir les adreces d'origen/destinació i, si és possible, els ports.

### 1.2 Ports, capçalera DHCP i opcions

- **Client DHCP:** UDP font `68` → UDP destinació `67`.
- **Servidor DHCP:** UDP font `67` → UDP destinació `68`.
- **`chaddr` (*client hardware address*):** camp de la capçalera BOOTP/DHCP que conté l'adreça de maquinari del client, habitualment la MAC de la interfície. L'opció DHCP 61, *Client Identifier*, també pot identificar el client; no s'ha de confondre amb `chaddr`.
- **Opció 3 — Router:** porta d'enllaç per defecte.
- **Opció 6 — Domain Name Server:** llista de servidors DNS.
- **Opció 15 — Domain Name:** nom de domini.

<!-- CAPTURA 2: Insereix aquí una captura real del detall d'un paquet DHCP. Mostra UDP 67/68, el camp chaddr (o l'opció Client Identifier) i les opcions 3 Router, 6 DNS i 15 Domain Name. -->
> **[CAPTURA 2 — Detall de paquet DHCP]** Afegeix una captura real amb els ports UDP i el detall dels camps `chaddr` o Client Identifier. Si uses Wireshark, desplega també les opcions 3, 6 i 15 en un paquet Offer o ACK.

## Bloc 2. Configuració del servidor Kea DHCP4

### 2.1 Exemple complet de `kea-dhcp4.conf`

El fragment següent és un exemple per a `X = 14`. Cal desar-lo a la ruta de configuració corresponent a la instal·lació. La reserva `.20` queda fora del pool dinàmic `.50–.200`.

```json
{
  "Dhcp4": {
    "interfaces-config": {
      "interfaces": [ "eth0" ]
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
        "subnet": "192.168.14.0/24",
        "pools": [
          {
            "pool": "192.168.14.50 - 192.168.14.200"
          }
        ],
        "option-data": [
          {
            "name": "routers",
            "data": "192.168.14.1"
          },
          {
            "name": "domain-name-servers",
            "data": "1.1.1.1, 8.8.8.8"
          },
          {
            "name": "domain-name",
            "data": "oficina.local"
          }
        ],
        "reservations": [
          {
            "hw-address": "aa:bb:cc:11:22:33",
            "ip-address": "192.168.14.20",
            "hostname": "impresora-dir"
          }
        ]
      }
    ]
  }
}
```

**Abans d'iniciar el servei:**

1. Canvia `14` pel teu número de xarxa tant a la subxarxa com al pool, al router i a la reserva.
2. Comprova el nom real de la interfície. Si no és `eth0`, substitueix-lo i documenta per què.
3. La porta d'enllaç anunciada (`192.168.X.1`) ha de correspondre a un encaminador o dispositiu que pugui fer de gateway a la xarxa real. DHCP pot lliurar aquesta opció encara que no hi hagi encaminament funcional.
4. Assegura't que el pool no inclou adreces d'infraestructura ni la IP reservada.

<!-- CAPTURA 3: Col·loca aquí una captura llegible del teu kea-dhcp4.conf real. Han de veure's el valor de X, la interfície, memfile/persist, temps, subxarxa/pool, option-data i reservation. Inclou el camí del fitxer i el prompt o editor. -->
> **[CAPTURA 3 — Configuració Kea]** Mostra el fitxer real, amb el teu valor de `X`, la interfície correcta, el pool, les opcions i la reserva. La captura ha de ser llegible i incloure el prompt o l'editor amb el camí del fitxer.

### 2.2 Validació del fitxer

La comprovació més útil és la validació de configuració pròpia de Kea, que comprova també elements que un validador JSON genèric no coneix:

```bash
sudo kea-dhcp4 -t /etc/kea/kea-dhcp4.conf
```

Un resultat correcte indica que la configuració es pot analitzar sense errors. Si la ruta difereix, consulta la configuració real del servei. També es pot comprovar la sintaxi JSON, per separat:

```bash
python3 -m json.tool /etc/kea/kea-dhcp4.conf
```

`json.tool` només valida la sintaxi JSON; no substitueix `kea-dhcp4 -t` per validar la configuració de Kea.

<!-- CAPTURA 4: Col·loca aquí el terminal amb kea-dhcp4 -t i la ruta del fitxer de configuració real. Mostra la sortida completa sense errors; json.tool és una comprovació addicional, no substitueix la validació Kea. -->
> **[CAPTURA 4 — Validació]** Inclou l'ordre `kea-dhcp4 -t` executada contra el fitxer que realment utilitza el servei i la sortida completa sense errors. Si també mostres `json.tool`, indica que és només una comprovació JSON.

## Bloc 3. Reserva estàtica per MAC

La reserva de l'exemple associa `aa:bb:cc:11:22:33` amb `192.168.14.20` i el nom `impresora-dir`. En una xarxa real, la MAC ha de correspondre a la interfície de la impressora; en aquesta activitat s'utilitza la MAC fictícia indicada a l'enunciat.

Comprova aquests punts:

- La reserva és dins de l'objecte de la subxarxa (`subnet4`).
- L'adreça reservada pertany a la subxarxa.
- La reserva no se solapa amb el pool dinàmic.
- Després d'aplicar-la, un client amb aquella MAC rep l'adreça prevista.

<!-- CAPTURA 5: Afegeix una captura de la reserva i una comprovació posterior al servidor/client que relacioni la MAC aa:bb:cc:11:22:33, la IP reservada i hostname impresora-dir. Utilitza només les dades de laboratori de l'activitat. -->
> **[CAPTURA 5 — Reserva i concessió]** Mostra la reserva configurada i una comprovació posterior de la concessió associada a la MAC i al nom d'host. No exposis dades personals o adreces de xarxes alienes a la pràctica.

## Bloc 4. Comprovació, diagnòstic i resolució d'incidències

### 4.1 Estat i control del servei al servidor

En instal·lacions Ubuntu que utilitzen la unitat `kea-dhcp4-server`:

```bash
sudo systemctl status kea-dhcp4-server
sudo systemctl restart kea-dhcp4-server
sudo systemctl stop kea-dhcp4-server
```

Per iniciar-lo i activar-ne l'arrencada automàtica:

```bash
sudo systemctl enable --now kea-dhcp4-server
```

Si la unitat no existeix, cerca el nom instal·lat al sistema amb `systemctl list-unit-files '*kea*'` i fes servir la unitat correcta.

### 4.2 Logs i cessions

Per consultar els registres del servei:

```bash
sudo journalctl -u kea-dhcp4-server --since today --no-pager
sudo journalctl -fu kea-dhcp4-server
```

La segona ordre segueix els logs en temps real; acaba-la amb `Ctrl+C`. Kea també pot tenir un fitxer de log configurat específicament, així que cal comprovar la configuració i no confondre aquest log amb el fitxer de cessions.

Amb el motor `memfile`, el fitxer de concessions és el valor de `lease-database.name`. En l'exemple d'aquesta guia:

```text
/var/lib/kea/kea-leases4.csv
```

La ruta pot canviar si s'ha configurat un nom diferent. El CSV conté dades de concessió; els logs, en canvi, registren esdeveniments i incidències.

<!-- CAPTURA 6: Insereix captures del resultat de systemctl status, de journalctl -u kea-dhcp4-server amb missatges pertinents, i del fitxer CSV configurat a lease-database.name. Distingeix visualment el log del fitxer de leases i oculta dades no relacionades. -->
> **[CAPTURA 6 — Servei, logs i leases]** Afegeix captures reals de `systemctl status`, de `journalctl` amb missatges rellevants i de la consulta del CSV de leases. Evita mostrar registres complets amb informació de dispositius no relacionats.

### 4.3 Proves des d'un client Linux

Primer identifica la interfície de client:

```bash
ip -br link
ip -br address
```

Amb `dhclient`, substitueix `enp0s3` per la interfície real:

```bash
sudo dhclient -r enp0s3
sudo dhclient enp0s3
ip address show dev enp0s3
ip route
```

En un equip gestionat per NetworkManager, es pot renovar la connexió amb `nmcli`. Consulta primer el nom del perfil:

```bash
nmcli connection show
sudo nmcli connection down "Connexió cablejada 1"
sudo nmcli connection up "Connexió cablejada 1"
```

Substitueix el nom d'exemple pel perfil real. `ip addr flush` esborra adreces de la interfície, però no és equivalent a alliberar correctament una concessió DHCP; és preferible fer servir `dhclient -r` o renovar el perfil de NetworkManager.

### 4.4 Proves des d'un client Windows

Obre el símbol del sistema i executa:

```text
ipconfig /release
ipconfig /renew
ipconfig /all
```

`/release` allibera la configuració DHCP actual, `/renew` en sol·licita una de nova i `/all` permet comprovar l'adreça, la màscara, el gateway, els DNS i el servidor DHCP.

<!-- CAPTURA 7: Col·loca una captura Linux amb l'alliberament/renovació i comprovació ip address/ip route, i una captura Windows amb ipconfig /release, /renew i /all. Mostra el prompt o el terminal real i l'adreça/opcions rebudes. -->
> **[CAPTURA 7 — Renovació dels clients]** Inclou captures pròpies de la renovació en Linux i Windows i de la comprovació de la configuració resultant. El prompt ha de ser visible a les ordres de terminal; a Windows, mostra la finestra i el resultat d'`ipconfig /all`.

### 4.5 Captura de tràfic amb tcpdump o Wireshark

Al servidor, inicia una captura a la interfície de servei:

```bash
sudo tcpdump -ni eth0 -vvv 'udp port 67 or udp port 68'
```

Substitueix `eth0` si el servei escolta a una altra interfície. També pots capturar amb Wireshark i aplicar el filtre DHCP; segons la versió, el protocol pot aparèixer com `DHCP` o `BOOTP`. Relaciona els quatre missatges amb el mateix client i no dedueixis broadcast/unicast només pel nom del missatge: comprova les adreces de destinació i el broadcast flag.

<!-- CAPTURA 8: Insereix una captura real de tcpdump o Wireshark amb paquets DHCP observats al laboratori. Anota el tipus broadcast/unicast a partir de les adreces de destinació i, si és rellevant, el broadcast flag; no ho dedueixis només del nom DORA. -->
> **[CAPTURA 8 — Tràfic DHCP]** Insereix una captura real de `tcpdump` o Wireshark que mostri els paquets DHCP observats i anota quins són broadcast i quins unicast en aquesta execució.

## Bloc 5. Mapa conceptual del servei DHCP

El mapa final ha de connectar visualment aquests nodes, sense afegir-ne definicions extenses:

- **Transport:** UDP 67 i 68; broadcast i unicast.
- **DORA:** Discover → Offer → Request → Acknowledge.
- **Configuració `kea-dhcp4.conf`:** `interfaces-config`, `lease-database`, `valid-lifetime`, `renew-timer`, `subnet4`, `pools`, `option-data` i `reservations`.
- **Identificació:** MAC (`hw-address`) i nom d'host (`hostname`).
- **Gestió:** dimoni `kea-dhcp4-server`, fitxer de concessions `kea-leases4.csv` i logs consultables amb `journalctl`.
- **Diagnòstic:** captura amb `tcpdump`/Wireshark i proves de client amb `ipconfig`/`dhclient`.

Una possible estructura de relacions és:

```mermaid
flowchart TD
    DHCP["Servei DHCP (Kea)"]
    DHCP --> TR["Transport: UDP 67/68"]
    TR --> BU["Broadcast"]
    TR --> UC["Unicast"]
    DHCP --> DORA["Cicle DORA"]
    DORA --> DIS["Discover"]
    DIS --> OFF["Offer"]
    OFF --> REQ["Request"]
    REQ --> ACK["Acknowledge"]
    DHCP --> CFG["kea-dhcp4.conf"]
    CFG --> IFACE["interfaces-config"]
    CFG --> DB["lease-database"]
    CFG --> VL["valid-lifetime"]
    CFG --> RT["renew-timer"]
    CFG --> SUB["subnet4"]
    SUB --> POOL["pools"]
    SUB --> OPT["option-data"]
    SUB --> RES["reservations"]
    RES --> MAC["hw-address"]
    RES --> HOST["hostname"]
    DHCP --> SVC["kea-dhcp4-server"]
    SVC --> LEASE["kea-leases4.csv"]
    SVC --> LOG["journalctl"]
    DHCP --> DIAG["Diagnòstic"]
    DIAG --> CAP["tcpdump / Wireshark"]
    DIAG --> CLI["ipconfig / dhclient"]
```

<!-- CAPTURA 9: Insereix aquí la imatge final del mapa conceptual (o una captura nítida de l'esquema renderitzat). Ha d'incloure tots els nodes obligatoris i relacions, text llegible a mida PDF i fletxes sense solapaments. -->
> **[CAPTURA 9 — Mapa conceptual final]** Integra al PDF el mapa final en una imatge nítida i llegible. Comprova que tots els termes obligatoris hi apareguin i que les fletxes expressin relacions clares. El diagrama Mermaid anterior és una base textual que pots renderitzar i adaptar.

### Prompt per generar una imatge del mapa conceptual

```text
Crea un mapa conceptual didàctic, net i llegible, en català, en format horitzontal A4 (proporció aproximada 16:9), amb fons blanc i estil vectorial. Tema central: «Servei DHCP (Kea)». Organitza els conceptes en grups de colors suaus i connecta'ls amb fletxes fines i etiquetes breus de relació. Inclou EXACTAMENT aquests textos, amb aquesta ortografia i sense inventar-ne d'altres:

1) «Transport»: «UDP 67», «UDP 68», «Broadcast», «Unicast».
2) «Cicle DORA»: «Discover» → «Offer» → «Request» → «Acknowledge».
3) «kea-dhcp4.conf»: «interfaces-config», «lease-database», «valid-lifetime», «renew-timer», «subnet4», «pools», «option-data», «reservations».
4) «Identificaci»: «hw-address (MAC)», «hostname».
5) «Gesti»: «kea-dhcp4-server», «kea-leases4.csv», «journalctl».
6) «Diagnòstic»: «tcpdump», «Wireshark», «ipconfig», «dhclient».

Mostra que «reservations» es relaciona amb «hw-address (MAC)» i «hostname», que «subnet4» conté «pools», «option-data» i «reservations», i que «kea-dhcp4-server» es relaciona amb els logs «journalctl» i les cessions «kea-leases4.csv». Connecta també el servei amb DORA, transport i diagnòstic. No incloguis adreces IP, MAC concretes, explicacions en paràgrafs, captures de pantalla ni interfícies de programari. Prioritza l'ortografia exacta i la llegibilitat; deixa espai entre nodes i evita que les fletxes travessin els textos. El resultat ha de ser una infografia original, sense logotips ni marques.
```

> **Revisió manual de la imatge:** els generadors d'imatges poden alterar o deformar textos tècnics. Abans d'integrar-la al PDF, comprova tots els noms i, si cal, corregeix les etiquetes manualment o utilitza el diagrama Mermaid per obtenir una versió precisa.

## Requisits de lliurament

1. PDF únic: `M0227_RA1_Nom_Cognom.pdf`.
2. Lliura també el Markdown font i l'enllaç al repositori GitHub on estigui publicat, amb totes les imatges i recursos consultables.
3. Redacta les explicacions amb paraules pròpies; aquest document resolt és material de suport, no una memòria personal que es pugui lliurar sense adaptar.
4. Inclou captures reals de la teva terminal o client, amb el prompt visible quan sigui aplicable. No utilitzis imatges generades per simular evidències.
5. Integra el mapa conceptual al mateix PDF.

## Rúbrica d'avaluació (10 punts)

Cada criteri es valora en quatre nivells. Es poden assignar valors intermedis quan l'assoliment queda entre dos nivells.

| Criteri | No assolit | Bàsic | Assolit | Excel·lent |
|---|---|---|---|---|
| **1. Fonaments DHCP, DORA i anàlisi de paquets (1,5 p.)** | No descriu correctament les fases DORA ni identifica els ports o camps demanats. **0 p.** | Descriu algunes fases o dades, però hi ha confusions importants sobre ports, broadcast/unicast o opcions DHCP. **0,375 p.** | Identifica correctament la majoria dels missatges, ports i opcions, amb alguna explicació incompleta. **0,75 p.** | Explica amb precisió la funció de les quatre fases, el tipus de comunicació sense relay, els ports, el camp d'identificació del client i les opcions DHCP demanades. **1,5 p.** |
| **2. Configuració JSON de Kea DHCP4 (2 p.)** | No presenta una configuració o conté errors que n'impedeixen l'ús. **0 p.** | Configuració parcial; falten diversos paràmetres o hi ha errors en la interfície, subxarxa, pool, temps o opcions. **0,5 p.** | Configuració gairebé completa i coherent, amb alguna omissió o error menor. **1 p.** | Presenta una estructura JSON coherent amb `eth0`, `memfile` persistent, temps de cessió i renovació, subxarxa, pool i totes les opcions de xarxa requerides. **2 p.** |
| **3. Reserva estàtica i validació de sintaxi (1 p.)** | No inclou la reserva ni indica com validar la configuració. **0 p.** | Inclou una reserva incompleta o proposa una comprovació insuficient o incorrecta. **0,25 p.** | Reserva i mètode de validació correctes, però falta algun valor o detall explicatiu. **0,5 p.** | Inclou correctament `hw-address`, IP i `hostname`, i indica una eina o comanda adequada per validar el fitxer abans d'iniciar el servei. **1 p.** |
| **4. Comprovació i diagnòstic del servidor (1 p.)** | No indica com comprovar el servei, consultar els logs ni localitzar les cessions. **0 p.** | Dona algunes comandes o rutes, però són incompletes o confuses. **0,25 p.** | Inclou les comprovacions principals amb alguna mancança menor. **0,5 p.** | Indica com verificar, reiniciar i aturar el servei, consultar els registres i localitzar el fitxer de cessions `memfile`. **1 p.** |
| **5. Procediments des dels clients Linux i Windows (1 p.)** | No presenta procediments útils per renovar la configuració DHCP. **0 p.** | Les comandes d'un dels sistemes són incompletes o incorrectes. **0,25 p.** | Inclou comandes funcionals per a Linux i Windows, però amb algun pas o explicació absent. **0,5 p.** | Especifica com alliberar i obtenir una adreça nova tant en Linux com en Windows, amb comandes adequades i identificació de la interfície quan calgui. **1 p.** |
| **6. Mapa conceptual DHCP (1,5 p.)** | No lliura el mapa o no es pot llegir. **0 p.** | El mapa és parcial i omet molts conceptes o relacions obligatoris. **0,375 p.** | Inclou la majoria dels conceptes requerits, però hi ha omissions o relacions poc clares. **0,75 p.** | Presenta un esquema llegible i ben connectat amb tots els conceptes obligatoris: protocols, DORA, configuració Kea, identificació, cessions, servei, logs i diagnòstic. **1,5 p.** |
| **7. Qualitat tècnica, evidències i redacció pròpia (1 p.)** | Document insuficient, sense evidències verificables o amb contingut copiat. **0 p.** | Explicacions superficials o captures absents, incompletes o sense prompt identificable. **0,25 p.** | Documentació adequada, però amb algunes explicacions, evidències o reflexions poc desenvolupades. **0,5 p.** | Document ben estructurat, amb captures pròpies, explicacions tècniques, justificació de decisions, comprovacions i reflexió sobre incidències. **1 p.** |
| **8. Markdown i publicació a GitHub (1 p.)** | No lliura el `.md` ni un enllaç funcional al repositori. **0 p.** | Lliura el Markdown o l'enllaç, però el document és incomplet, difícil de consultar o el repositori no permet accedir als recursos. **0,25 p.** | Publica el `.md` i el lliura amb un enllaç consultable, amb petites mancances de format, organització o presentació. **0,5 p.** | Lliura un Markdown complet, ben estructurat i llegible, amb codi i imatges ben enllaçats, i un repositori GitHub accessible amb el PDF i els recursos necessaris. **1 p.** |

**Total: 10 punts.**





---

**Navegació:** [← Activitat d'avaluació](./03_DHCP_Repas_Unsolved.md) · [↑ Índex](../../README.md#ra01-practiques) · [Control DHCP →](./05_Control_DHCP_Solucionari.md)

---

