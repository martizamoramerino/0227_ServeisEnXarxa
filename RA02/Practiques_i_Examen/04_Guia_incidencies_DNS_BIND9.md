# AA3 · Guia de diagnosi i correcció d’incidències DNS amb BIND9

**MP 0227 · Serveis de xarxa · RA2 · 2n CFGM de Sistemes Microinformàtics i Xarxes**

Quan una consulta falla, anota en quina màquina l’has feta, a quina IP l’has enviada i quin missatge has rebut. Una mateixa consulta pot fallar perquè el client té una IP duplicada, perquè el servidor no té ruta de sortida o perquè BIND desconeix la zona. Cadascuna d’aquestes causes demana una prova diferent.

## Abans de copiar una ordre · Què són X i Y?

| Marcador del guió | Què has d’esbrinar | Exemple verificat a classe |
|---|---|---|
| `C` | Tercer octet de la xarxa de pràctiques. Per a 2n A és 2 i per a 2n B és 4. | `C = 2` → xarxa `192.168.2.0/24` |
| `X` | Últim octet de la IP de **l’Ubuntu Server**. Comprova la interfície del laboratori amb `ip -br -4 addr`. | `X = 11` → Ubuntu té `192.168.2.11` |
| `Y` | Últim octet de la IPv4 de l’adaptador de xarxa actiu del **Windows físic que allotja les VM**. En aquesta pràctica el reutilitzem per construir la IP del client Zorin. | `Y = 216` → Zorin té `192.168.2.216` |
| `XX` | Identificador assignat al domini. Consulta la declaració `zone` del teu servidor. | `XX = 11` → zona `serveis11.test` |

### Com trobar la teva Y abans de configurar Zorin

1. A l’ordinador **Windows físic des d’on arrenques VirtualBox**, obre PowerShell o el símbol del sistema i executa `ipconfig`.
2. Identifica l’adaptador actiu que connecta el Windows a la xarxa de l’aula. En el lloc verificat era **Ethernet 2**, amb IPv4 `172.0.2.216` i passarel·la `172.0.2.2`. L’adaptador amb `192.168.56.1` pertanyia a una altra xarxa.
3. Llegeix **l’últim número de la línia «Adreça IPv4»** d’aquest adaptador. A `172.0.2.216`, aquest número és **216**. Per tant, **Y = 216**.
4. A Zorin, combina el prefix de la classe amb aquest valor: **«Direcciones» = `192.168.C.Y/24`**. Per a 2n A, l’exemple dona `192.168.2.216/24`. A **«Servidores DNS»** posa la IP de l’Ubuntu Server (`192.168.C.X`); en aquest lloc era `192.168.2.11`.
5. Verifica a Zorin l’adreça aplicada amb `ip -br -4 addr`. Si NetworkManager detecta una IP duplicada, revisa l’adaptador de Windows escollit i consulta el cas 2.

**Si canvies d’ordinador físic**, torna a executar `ipconfig` en aquell Windows. Si tens un registre A anomenat `client` i un PTR per al client, comprova que reflecteixen la Y del lloc on fas la pràctica.

### Quatre situacions observades en equips diferents

| Situació | X · Ubuntu Server | Y · Zorin | Què vam poder demostrar? |
|---|---|---|---|
| Netplan amb el marcador sense substituir | 5, **previst** al fitxer | Desconeguda | La IP `.5` estava escrita al YAML però faltava a la interfície. |
| Conflicte d’adreça al Zorin | Desconeguda | Valor 13 introduït; **Y pendent de verificar a Windows** | Un altre equip reclamava `.13`. Faltava identificar-lo. |
| Zona pròpia i transferències al servidor `.14` | 14 | Desconeguda | La zona pròpia consultada era `serveis14.test`. La IP `.11` es va provar com a possible secundari. |
| Zones directa i inversa verificades | 11 | 216 | Zorin va obtenir el SOA i el PTR autoritatius del servidor `.11`. |

## Índex per símptoma

| Què observes? | On comença la diagnosi? |
|---|---|
| `SERVFAIL` per a un domini extern i `Network is unreachable` | §1 · Interfície i ruta d’Ubuntu |
| «La configuración IP no se pudo reservar» | §2 · Conflicte d’IP al Zorin |
| Windows i Zorin acaben amb el mateix número | §3 · Adreçament i mode pont |
| `unknown connection`, `invalid field` o DNS de Google al client | §4 · Perfil de NetworkManager |
| `NXDOMAIN` o `ANSWER: 0` en consultar la zona pròpia | §5 · Declaració de la zona |
| `file not found` en carregar les zones | §6 · Rutes dels fitxers |
| Vols utilitzar la carpeta `/etc/bind/zones/` del guió | §7 · Organització opcional |
| `waytoit.test` retorna `SERVFAIL` o el company no respon | §8 · Primari, secundari i transferència |
| `rndc refresh` indica `no matching zone` | §8.1 · Zona absent de la configuració activa |

## 1. Ubuntu respon localment, però no pot arribar al reenviador

**Equip:** X = 5 previst; Y desconeguda. Treballem a Ubuntu Server.

La consulta `dig @127.0.0.1 google.com A` retornava `SERVFAIL`. BIND responia al mateix servidor. En consultar directament `8.8.8.8`, Ubuntu retornava `Network is unreachable`. Aquesta segona prova situava la incidència a la xarxa del servidor.

```bash
ip -br addr
ip -4 route
ip -4 route get 8.8.8.8
sudo netplan get ethernets
```

---

**Lectura de les proves.** La interfície real era `enp0s3`: apareixia `UP`, amb una IPv6 local `fe80::…`, però sense IPv4. La taula de rutes IPv4 era buida. Netplan assignava `192.168.2.5/24` a una interfície escrita literalment com a `INTERFICIE_REAL`. El guió utilitzava aquest text com a marcador.

**Correcció.** Localitza el YAML amb `sudo grep -nH 'INTERFICIE_REAL' /etc/netplan/*.yaml`. Substitueix el marcador pel nom de la targeta, respecta la indentació i confirma la passarel·la del laboratori. El guió conté exemples amb `.1` i `.254`; preval el valor real del segment.

**Verificació des de la consola d’Ubuntu:**

```bash
sudo netplan generate && sudo netplan apply
ip -br -4 addr
ip -4 route get 8.8.8.8
dig @8.8.8.8 google.com A +time=3 +tries=1
dig @127.0.0.1 google.com A
```

La ruta indica per on sortiria Ubuntu. La resposta del reenviador demostra si el paquet hi arriba i torna. La darrera consulta comprova el procés complet a través del BIND local. **Vam identificar la causa; la verificació final d’aquest lloc va quedar pendent.**

---

## 2. Zorin rebutja la IP manual

**Equip:** el perfil de Zorin intentava utilitzar .13. Cal obtenir la Y correcta amb ipconfig al Windows d’aquest lloc. X i el propietari de la .13 també van quedar pendents de confirmar.

NetworkManager mostrava «La configuración IP no se pudo reservar». Per saber què havia passat, vam consultar el registre immediatament després de l’intent d’activació:

```bash
sudo journalctl -u NetworkManager -b -n 60 --no-pager
```

El registre indicava que **192.168.2.13 ja estava en ús** i identificava amb una MAC l’equip que reclamava l’adreça. Això confirmava el conflicte. El text genèric de la finestra també podia aparèixer per altres motius.

| A qui està assignada la .13? | Correcció |
|---|---|
| A Ubuntu Server | En aquest supòsit X = 13. Posa `192.168.2.13` al camp DNS de Zorin i assigna al camp «Direcciones» l’adreça 192.168.C.Y/24 construïda amb la Y del Windows físic. |
| A Zorin | Si el Windows del lloc confirma Y = 13, compara la MAC del registre amb les MAC de les VM de l’aula, corregeix l’assignació duplicada i indica com a DNS la IP real d’Ubuntu. |

Reactiva el perfil correcte amb `nmtui` i comprova l’adreça efectiva amb `ip -br -4 addr`. **Vam confirmar el duplicat. La captura final de l’equip .11/.216 correspon a un altre alumne.**

---

## 3. Windows i Zorin comparteixen l’últim octet

**Equip verificat:** C = 2, X = 11, Y = 216, XX = 11.

| Màquina | Interfície observada | IPv4 | Funció |
|---|---|---|---|
| Windows físic | Ethernet 2 | `172.0.2.216/24` | Amfitrió de VirtualBox |
| Ubuntu Server | enp0s3 | `192.168.2.11/24` | DNS del laboratori |
| Zorin | enp0s3 | `192.168.2.216/24` | Client del laboratori |

Les dues adreces acabades en .216 pertanyen a xarxes diferents. Copiar l’adreça **completa** del Windows en una VM connectada en pont al mateix segment provoca un duplicat. El criteri del laboratori reutilitza només l’últim octet. **Segon exemple:** al Windows d’un altre lloc apareixia `172.0.2.227`. Per tant, Y = 227 i, per a 2n A, la IP prevista del seu Zorin és `192.168.2.227/24`. Aquesta captura identificava Y; l’activació de la .227 al Zorin va quedar sense verificar.

**Configuració del lloc verificat.** Seguint el muntatge en pont, connecta les dues VM a l’adaptador físic actiu. A Zorin, obre `nmtui` i edita el perfil del laboratori. Indica IPv4 manual, `192.168.2.216/24` a «Direcciones» i `192.168.2.11` a «Servidores DNS». Per comunicar-se dins del mateix /24, les dues VM utilitzen la ruta local. Per sortir del segment, comprova la passarel·la real. L’altra interfície d’Ubuntu, `192.168.56.108/24`, corresponia a una altra xarxa.

---

## 4. El perfil de Zorin té un altre nom o encara utilitza els DNS públics

**Equip:** X = 11 és el DNS desitjat; Y = 216 ja estava configurada al client.

`nmcli` retornava `unknown connection` perquè el perfil de la VM es deia **Wired connection 1**. També vam observar errors de transcripció: `GENERALCONNECTION` en lloc de `GENERAL.CONNECTION`, `conection` en lloc de `connection` i `devise` en lloc de `device`. Una ordre fallida deixava buida la variable que havia de contenir el nom del perfil.

**Comprova el nom abans de canviar el perfil:**

```bash
nmcli device status
nmcli -g GENERAL.CONNECTION device show enp0s3
```

La consulta directa amb `dig @192.168.2.11` ja arribava a Ubuntu, però el perfil encara mostrava `8.8.8.8` i `8.8.4.4`. Quan escrius `@IP`, selecciones el servidor només per a aquella consulta. Per completar les proves del client amb BIND com a DNS habitual, vam fer:

```bash
sudo nmcli connection modify "Wired connection 1" ipv4.dns "192.168.2.11" ipv4.ignore-auto-dns yes
sudo nmcli connection up "Wired connection 1"
nmcli -f IP4.ADDRESS,IP4.DNS device show enp0s3
```

**Resultat verificat:** `IP4.ADDRESS[1]: 192.168.2.216/24` i `IP4.DNS[1]: 192.168.2.11`. Si el perfil té un altre nom, substitueix-lo a les dues ordres.

---

## 5. BIND respon però falta el SOA de la zona pròpia

El **SOA** identifica la zona i inclou el seu número de sèrie. Quan consultes el SOA al servidor que l’administra, busca el registre a `ANSWER SECTION` i la marca `aa` (*authoritative answer*).

| Equip i consulta | Què vam observar? |
|---|---|
| X = 14; Y desconeguda. SOA de `serveis14.test` a `127.0.0.1` | `NXDOMAIN`, sense `aa`, amb el SOA de l’arrel. El fitxer `db.serveis14.test` passava la validació individual, però faltava la declaració de la primària a la configuració mostrada. La resposta final va quedar pendent. |
| X = 11; Y = 216. SOA de `serveis11.test` des de Zorin | `NOERROR`, però `ANSWER: 0` i una llista de servidors arrel. Havíem arribat al DNS correcte; faltava que BIND servís la zona. |

**Diagnosi a Ubuntu.** `named-checkzone` valida un fitxer per a un nom de zona. Per comprovar quines zones primàries inclou realment la configuració en disc, executa `sudo named-checkconf -z`. En el lloc .11 només sortien les predeterminades. Vam revisar:

```bash
cat /etc/bind/named.conf
cat /etc/bind/named.conf.local
cat /etc/bind/named.conf.serveis11.test
ls -l /etc/bind /etc/bind/zones
```

En aquest muntatge, `named.conf` incloïa `named.conf.local`. Aquest segon fitxer només declarava la secundària `waytoit.test`. El fitxer separat `named.conf.serveis11.test` contenia les declaracions que calia carregar. Vam afegir al final de `named.conf.local`, **fora de qualsevol bloc de zona**:

```conf
include "/etc/bind/named.conf.serveis11.test";
```

Si ja has escrit les declaracions directament a `named.conf.local`, comprova-les allà per evitar duplicar-les. Després de la inclusió, la validació de l’equip .11 ja anomenava les dues zones pròpies, però informava de `file not found`. Aquest canvi de missatge ens va portar a la incidència següent.

---

## 6. Les rutes apunten a zones/, però la carpeta està buida

**Equip:** X = 11; Y = 216. La correcció es fa a Ubuntu i la prova final, a Zorin.

| Zona | Ruta configurada inicialment | Fitxer que existia al disc |
|---|---|---|
| Directa · `serveis11.test` | `/etc/bind/zones/db.serveis11.test` | `/etc/bind/db.serveis11.test` |
| Inversa · `2.168.192.in-addr.arpa` | `/etc/bind/zones/db.192.168.2` | `/etc/bind/db.192.168.2` |

**Solució aplicada a classe.** A `/etc/bind/named.conf.serveis11.test` vam editar la directiva `file` dins de cada declaració de zona perquè coincidís amb la columna dreta. Els altres paràmetres del bloc es conserven.

```conf
// Dins del bloc de la zona directa
file "/etc/bind/db.serveis11.test";

// Dins del bloc de la zona inversa
file "/etc/bind/db.192.168.2";
```

A Ubuntu, valida i recarrega. Amb `&&`, la recàrrega s’executa si la validació ha acabat correctament:

```bash
sudo named-checkconf -z && sudo rndc reload
```

**Proves verificades des de Zorin:**

```bash
dig @192.168.2.11 serveis11.test SOA +norecurse
dig @192.168.2.11 -x 192.168.2.11 +norecurse
```

La primera consulta va retornar `NOERROR`, `aa`, `ANSWER: 1` i el SOA amb serial **2026113001**. La segona va retornar el PTR **nsl.serveis11.test.** per a **192.168.2.11**. En l’ordre inversa, el primer .11 és el DNS consultat i el segon .11 és la IP de la qual volem conèixer el nom. Per verificar també el resolutor habitual de Zorin, prova `dig nsl.serveis11.test A +short` sense indicar servidor; el valor esperat és `192.168.2.11`.

---

## 7. Opcional · Com organitzar els fitxers primaris dins de /etc/bind/zones/

**Exemple:** X = 11; Y = 216. És una alternativa a la solució verificada del §6. Utilitza les rutes i els noms de zona del teu equip.

| Ubicació | Contingut |
|---|---|
| `/etc/bind/named.conf.local` | Inclusió del fitxer de declaracions i altres zones locals |
| `/etc/bind/named.conf.serveis11.test` | Declaracions de les dues primàries de l’exemple |
| `/etc/bind/zones/` | Fitxers de dades de les zones primàries que edites tu |
| `/var/cache/bind/` | Còpia secundària de `waytoit.test` que BIND descarrega i actualitza |

**1. Copia els fitxers de dades des d’Ubuntu.** Conserva els originals durant la comprovació. Si el destí ja existeix, compara’n el contingut abans d’acceptar la substitució.

```bash
sudo mkdir -p /etc/bind/zones
sudo cp -ip /etc/bind/db.serveis11.test /etc/bind/zones/
sudo cp -ip /etc/bind/db.192.168.2 /etc/bind/zones/
ls -l /etc/bind/zones/
```

**2. Edita les declaracions.** A `/etc/bind/named.conf.serveis11.test`, actualitza cadascun dels dos camps `file`:

```conf
// Zona directa
file "/etc/bind/zones/db.serveis11.test";

// Zona inversa
file "/etc/bind/zones/db.192.168.2";
```

**3. Valida els dos fitxers i el conjunt.** Comprova que les dues primeres ordres acaben amb `OK` i que la tercera mostra les dues zones amb el seu serial.

```bash
sudo named-checkzone serveis11.test /etc/bind/zones/db.serveis11.test
sudo named-checkzone 2.168.192.in-addr.arpa /etc/bind/zones/db.192.168.2
sudo named-checkconf -z && sudo rndc reload
```

**4. Repeteix les consultes SOA i PTR del §6 des de Zorin.** Si funcionen, documenta les noves rutes: a partir d’ara, els fitxers actius són els de `zones/`. Quan canviïs registres, incrementa el serial de la zona afectada, valida i recarrega. Si apareix un error durant la reorganització, pots recuperar les rutes del §6 mentre els originals continuïn al seu lloc.

---

## 8. La secundària retorna SERVFAIL o el servidor del company no respon

**Equip observat:** X = 14; Y desconeguda. La IP d’un DNS remot té un camp propi al guió. Y continua designant el client Zorin.

| Tasca | Direcció de la còpia | Evidència disponible |
|---|---|---|
| 4.1 · Rebre `waytoit.test` | Del primari indicat pel docent cap a l’Ubuntu de l’alumne | La consulta al secundari local retornava `SERVFAIL`. La consulta SOA a `192.168.2.254` va rebre `connection refused` al port 53/UDP. |
| 4.2 · Compartir `serveis14.test` | De l’Ubuntu .14 cap al secundari autoritzat del company | La consulta SOA a `192.168.2.11` va expirar amb `timed out`. |

**Com interpretar les pistes.** Un `connection refused` en enviar una consulta al port 53 indica un rebuig de comunicació abans d’obtenir una resposta DNS. Un `timed out` indica que no s’ha rebut resposta dins del termini. Cap d’aquestes proves determina per si sola si el primari permet la transferència. El missatge `couldn't get address for IP_SECUNDARI` tenia una causa anterior: s’havia escrit el marcador del guió literalment.

**Full de ruta:**

1. Identifica el nom de la zona, el primari que l’allotja i la IP del secundari autoritzat. Confirma la IP amb el docent o el company; la passarel·la pot ser un altre equip.
2. Des del secundari, comprova la ruta cap al primari amb `ip -4 route get IP_DEL_PRIMARI` i pregunta-li pel SOA amb `dig @IP_DEL_PRIMARI waytoit.test SOA +norecurse`. Substitueix el marcador per l’adreça acordada. Busca el SOA i la marca `aa`.
3. Si el primari no respon, comprova **a la consola del primari** l’adreça i el servei que escolta, amb `ip -br -4 addr` i `sudo ss -lunp 'sport = :53'`. Si executes `ss` al secundari, només veuràs els ports locals del secundari.
4. Si el SOA és correcte, revisa al primari que `allow-transfer` autoritzi la IP del secundari dins del bloc de la zona. Comprova també la comunicació per **53/TCP** amb una consulta SOA afegint-hi `+tcp`.
5. Al secundari de `waytoit.test`, demana l’actualització i revisa el resultat:

```bash
sudo rndc refresh waytoit.test
sudo journalctl -u named -b -n 50 --no-pager
dig @127.0.0.1 waytoit.test SOA +norecurse
```

Per tancar la incidència, comprova **resposta autoritativa del secundari i coincidència del serial amb el primari**. Per al punt 4.2, repeteix el raonament amb la zona pròpia i els rols intercanviats. **A les sessions documentades, la transferència va quedar pendent de verificació.**

---

### 8.1 `rndc refresh` no troba la zona

En un altre equip, en executar `sudo rndc refresh waytoit.test`, es va obtenir:

```text
rndc: 'refresh' failed: not found
no matching zone 'waytoit.test' in any view
```

El missatge indica que l'instància de BIND consultada per `rndc` no troba aquesta zona a la configuració activa. **No demostra, per si sol, que la transferència hagi fallat** ni identifica quina n'és la causa. La zona pot no estar declarada, tenir un altre nom o estar en un fitxer que no s'ha inclòs o que encara no s'ha carregat.

**Diagnosi a l'Ubuntu on s'ha executat l'ordre:**

1. Revisa `/etc/bind/named.conf.local` i la cadena d'inclusions descrita al §5. Busca la declaració exacta de `waytoit.test` i comprova que no estigui duplicada. Si el servidor utilitza vistes, revisa també a quina vista pertany la zona.
2. Comprova el rol de la zona. A l'apartat 4.1 de la pràctica, l'Ubuntu de l'alumne ha de ser **secundari** de `waytoit.test`, no primari. Si falta la declaració, afegeix-la segons el guió de la pràctica, amb la IP real del primari indicada pel docent i el fitxer de còpia a `/var/cache/bind/`.
3. Valida la configuració en disc i, si no hi ha errors, recarrega-la:

```bash
sudo named-checkconf -z && sudo rndc reload
```

La validació comprova la configuració en disc i les zones primàries; no garanteix que una secundària s'hagi transferit. Si falla, corregeix l'error que mostra abans de recarregar. Consulta `sudo journalctl -u named -b -n 50 --no-pager` si la recàrrega informa d'un problema.

4. Quan la declaració secundària ja estigui carregada, torna a executar `sudo rndc refresh waytoit.test` i segueix les comprovacions del §8: registre del servei, SOA autoritatiu i comparació dels serials amb el primari. La transferència també depèn de la connectivitat i de l'autorització al primari.

**No confonguis les ordres:** `rndc refresh` demana al secundari que comprovi si hi ha una versió més recent. Per aplicar canvis a una zona **primària**, incrementa el serial, valida el fitxer i utilitza `rndc reload` (o `rndc reload NOM_DE_LA_ZONA` si la declaració ja està carregada). No canviïs una zona secundària a primària només per evitar l'error.

---

## Com documentar la teva incidència

| Pregunta | Què ha de contenir la teva evidència? |
|---|---|
| On ha fallat? | Màquina, interfície, X, Y i zona, segons les dades del teu lloc. |
| Què has observat? | Ordre exacta i línia que explica el problema. |
| Quina causa has comprovat? | Una prova que permeti justificar el canvi. |
| Què has modificat? | Fitxer o perfil, valor anterior i valor aplicat. |
| Com ho has verificat? | Repeteix la prova inicial. Identifica el registre, l’adreça o el missatge que demostra el resultat. |

En el cas X = 11, Y = 216, la mateixa consulta SOA des del mateix client va passar de `ANSWER: 0` a una resposta amb `aa`, `ANSWER: 1` i el serial de la zona. Aquesta comparació és l’evidència que permet donar la incidència per resolta.
