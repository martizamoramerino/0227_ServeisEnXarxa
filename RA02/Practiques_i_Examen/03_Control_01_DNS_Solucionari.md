<!-- IMATGE 00 — PROMPT: Crea una portada horitzontal original per al solucionari del control de DNS de 2n SMX. Inclou el títol «10 · Solucionari del control de DNS» i el subtítol «MP 0227 · Serveis de xarxa · RA2». Mostra una composició didàctica amb un ordinador, una consulta DNS representada com a flux entre client, resolutor i servidor, i petits símbols de registres A, MX i SOA. Utilitza una paleta blau fosc i cian coherent amb les portades del repositori, tipografia gran i llegible i disseny net. Textos en català, sense inventar resultats de consultes ni imitar captures reals. Desa-la com a source/10_SolucionariExamen_DNS/00-portada-solucionari-dns.png. -->
![Portada: solucionari del control de DNS](../Imatges/Practiques_i_Examen/03_Control_01_DNS_Solucionari/00-portada-solucionari-dns.png)

---


**Navegació:** [← Diagnosi DNS](./02_Practica_Diagnosi_DNS_Unsolved.md) · [↑ Índex](../../README.md#ra02-practiques) · [Servidor BIND9 →](./04_DNS_Bind_Linux.md)
# RA02 · Solucionari del control de DNS

> **MP 0227 · Serveis de xarxa · 2n SMX · RA2**

Aquest document recull els **enunciats i les respostes raonades** del control **RA2 – Servei de noms de domini**, corresponent al mòdul **M0227 – Serveis de xarxa**, de 2n del CFGM d'SMX.

El solucionari segueix l'ordre de l'enunciat `EX02_RA2_ServeisDeNoms.pdf` (no inclòs al repositori) i diferencia les **respostes conceptuals**, les **comandes de diagnosi** i les **evidències que s'han d'obtenir realment** durant la pràctica. Les consultes a dominis públics poden retornar valors diferents segons el moment, el servidor consultat o la configuració de xarxa. Per aquest motiu, no es presenten resultats variables com si fossin valors fixos de l'examen.

> **Nota per al docent:** el qüestionari conté algunes ambigüitats i una errada de maquetació que poden afectar-ne la correcció, especialment a les preguntes **3, 4 i 15**. Es documenten al final per evitar penalitzacions injustes. Segons el PDF, les ponderacions són **20 % (qüestionari) + 70 % (casos) + 10 % (control pràctic) = 100 %**. La Part 3 es corregeix sobre 7 punts amb el criteri **2 + 2 + 2 + 1** ([barem](#barem-part-3)).

## Índex

- [Part 1. Qüestionari teòric](#part-1)
- [Part 2. Casos teòrics](#part-2)
- [Part 3. Control pràctic](#part-3)
  - [Barem de correcció (2 + 2 + 2 + 1)](#barem-part-3)
- [Observacions docents per a la correcció](#observacions-docents)
- [Annex A. Execució anterior de la Part 3](#annex-a)

---

<a id="part-1"></a>

## Part 1. Qüestionari teòric (20 % de la nota)

### Enunciat

Marca una única resposta per pregunta. Segons el PDF, cada encert suma **0,125 punts** i cada resposta incorrecta resta **0,05 punts**.

**1. Quin tipus de registre DNS s'utilitza per associar directament un nom de domini amb una adreça IPv4?**

- a) Registre CNAME.
- b) Registre A.
- c) Registre MX.
- d) Registre PTR.

**2. Quin tipus de registre DNS permet definir un àlies per a un altre nom de domini?**

- a) Registre SOA.
- b) Registre NS.
- c) Registre CNAME.
- d) Registre AAAA.

**3. Quina comanda de Linux forma part del paquet `bind9-dnsutils` i s'utilitza de forma no interactiva per fer consultes DNS?**

- a) `nslookup`.
- b) `Resolve-DnsName`.
- c) `dig`.
- d) `ipconfig`.

**4. Quin d'aquests registres de zona NO s'utilitza per identificar un tipus de servidor o adreça IP directament?**

- a) Registre MX.
- b) Registre AAA.
- c) Registre SOA.
- d) Registre A.

**5. En executar `nslookup www.google.com` des d'un ordinador de l'escola, la resposta indica «Resposta no autoritativa». Què significa?**

- a) Que el nom sol·licitat no existeix (`NXDOMAIN`).
- b) Que el servidor consultat no és autoritatiu de la zona del domini i ha resolt la consulta mitjançant altres servidors o informació que ja coneix.
- c) Que s'ha fet servir TCP 53 en lloc d'UDP 53.
- d) Que el fitxer `hosts` ha bloquejat la resposta.

**6. Quina afirmació NO és certa sobre el comportament d'un servidor DNS quan rep una consulta externa?**

- a) Primer de tot consulta la seva memòria cau (*cache*).
- b) Si hi ha reenviadors condicionals configurats per a aquell domini, pot enviar-hi la petició.
- c) Esborra immediatament tots els registres de la memòria cau quan rep una petició externa nova.
- d) Pot fer una cerca iterativa des dels servidors arrel si la seva configuració ho permet.

**7. Un client vol accedir a `www.escolapia.cat`. Abans de consultar el DNS de xarxa, on buscarà la resolució localment?**

- a) Al servidor secundari de la xarxa.
- b) A la memòria cau local carregada des del fitxer `hosts`.
- c) Als servidors arrel d'Internet.
- d) Al registre SOA local.

**8. L'administrador vol evitar que el DNS local hagi de resoldre per si sol totes les consultes externes seguint la jerarquia. Quina configuració pot aplicar?**

- a) Crear un registre AAAA per a cada equip.
- b) Configurar reenviadors DNS.
- c) Convertir la zona primària en un registre SOA.
- d) Desactivar la memòria cau del resolutor.

**9. Quin tipus de zona DNS conserva una còpia de només lectura dels registres i no s'edita directament en el desplegament habitual?**

- a) Zona primària.
- b) Zona secundària.
- c) Zona de rutes internes.
- d) Zona incondicional.

**10. Quina afirmació NO és certa sobre una zona primària?**

- a) Conté la informació mestra de la zona.
- b) Permet administrar els seus registres a la font autoritzada.
- c) És una còpia de només lectura que no permet canvis directes.
- d) Pot contenir registres SOA, NS, A, AAAA, MX i CNAME.

**11. Quin tipus de registre DNS s'utilitza per indicar els servidors que reben correu d'un domini?**

- a) Registre NS.
- b) Registre SVR (així apareix escrit al PDF).
- c) Registre MX.
- d) Registre PTR.

**12. Quina seqüència cal seguir dins del mode interactiu de `nslookup` per consultar un registre MX?**

- a) `set protocol=MX` i després el domini.
- b) `set type=MX` i després el domini.
- c) `server type=MX` i després la IP del servidor autoritatiu.
- d) `dig MX set` i després el domini.

**13. Quina funció NO correspon a una zona secundària?**

- a) Respondre consultes amb una còpia de la zona.
- b) Permetre l'edició directa ordinària dels seus registres per part de l'administrador.
- c) Aportar tolerància a fallades si el primari no respon.
- d) Sincronitzar-se mitjançant transferències de zona.

**14. Si les consultes de `empresa-soci.cat` s'han d'enviar a un servidor DNS concret (`192.168.10.5`), què configurarem?**

- a) Una zona secundària inversa.
- b) Un reenviador incondicional per a totes les adreces IPv6.
- c) Un reenviador condicional per al domini `empresa-soci.cat`.
- d) Un registre CNAME apuntant a un servidor arrel.

**15. Quin avantatge té utilitzar reenviadors en lloc de fer sempre la cerca iterativa des del DNS local?**

Al PDF, les opcions d'aquesta pregunta **han quedat trencades**. Es mostren `b) DNS-Server.pdf`, `c) Redueix el trànsit cap a Internet i millora la velocitat de resposta aprofitant la memòria` i `d) cau del reenviador` com si fossin opcions separades. No hi ha una resposta completa i ben formada entre les alternatives impreses.

**16. Quina és la funció principal d'un reenviador (*forwarder*) DNS?**

- a) Permetre que un secundari descarregui una zona primària.
- b) Trametre les consultes que un servidor no resol directament a un altre servidor de noms, evitant que hagi de fer ell mateix tota la resolució iterativa.
- c) Guardar permanentment les entrades del fitxer `hosts`.
- d) Convertir adreces IP en noms mitjançant `in-addr.arpa`.

### Resposta

| Pregunta | Opció esperada | Justificació breu |
|---|---|---|
| **1** | **b)** | El registre **A** relaciona un nom amb una **IPv4**. |
| **2** | **c)** | Un **CNAME** defineix un àlies que apunta a **un altre nom**, no directament a una IP. |
| **3** | **c), amb reserva** | `dig` és l'eina esperada. **`nslookup` també es pot executar en mode no interactiu** i forma part del mateix conjunt d'eines en molts entorns; la formulació no diferencia completament les dues. |
| **4** | **c), amb reserva important** | El **SOA** descriu la zona i el manteniment de les còpies, però l'opció **b) `AAA` no és un tipus de registre DNS estàndard**. La pregunta no és inequívoca. |
| **5** | **b)** | El resolutor que respon **no és autoritatiu** de la zona consultada; pot haver obtingut les dades d'altres servidors o de la memòria cau. |
| **6** | **c)** | Una petició nova **no buida** tota la memòria cau. La informació es reutilitza mentre sigui vàlida segons les regles del DNS. |
| **7** | **b), amb matís** | El sistema pot utilitzar **`hosts` i memòries cau** abans de fer consultes de xarxa. L'ordre concret depèn del sistema i de l'aplicació; `hosts` no s'ha de considerar necessàriament «carregat a la cau en iniciar sessió». |
| **8** | **b)** | Un **reenviador** rep consultes perquè un altre servidor en completi la resolució. Els condicionals s'apliquen als dominis configurats. |
| **9** | **b)** | Una **zona secundària** és una còpia sincronitzada de la zona. També pot donar **respostes autoritatives**. |
| **10** | **c)** | La definició d'una còpia ordinàriament de només lectura correspon a la secundària, no a la primària. |
| **11** | **c)** | El registre **MX** identifica els servidors de recepció de correu i les preferències. El tipus correcte del registre de servei és **SRV**, no `SVR`. |
| **12** | **b)** | En `nslookup` interactiu, `set type=MX` selecciona el tipus de registre i després s'introdueix el domini. |
| **13** | **b)** | Les modificacions habituals es fan a la zona primària o a la font de dades autoritzada; la secundària se sincronitza. |
| **14** | **c)** | El reenviament **condicional** envia les consultes d'un domini determinat al servidor que s'ha indicat. |
| **15** | **Sense opció completa vàlida al PDF** | La idea correcta és **aprofitament de la memòria cau del reenviador i centralització de la resolució**, evitant que el DNS local faci totes les consultes iteratives. No és apropiat exigir una lletra concreta amb les opcions trencades. |
| **16** | **b)** | Els *forwarders* reben consultes que el DNS local deriva; no fan transferències de zona per aquesta sola funció. |

**Plantilla orientativa d'opcions:** `1 b · 2 c · 3 c* · 4 c* · 5 b · 6 c · 7 b · 8 b · 9 b · 10 c · 11 c · 12 b · 13 b · 14 c · 15 revisió* · 16 b`.

> **Criteri docent:** a les preguntes **3, 4 i 15**, és convenient revisar la qualificació abans d'aplicar la penalització per errors. La pregunta **15** s'hauria d'anul·lar o compensar; a la **4** caldria evitar penalitzar interpretacions tècnicament justificades, i a la **3** admetre el matís de `nslookup` no interactiu.

---

<a id="part-2"></a>

## Part 2. Casos teòrics (70 % de la nota)

### Cas 1. Auditoria interactiva amb `nslookup`

#### Enunciat

Un tècnic obre `nslookup` en mode interactiu per consultar els registres **MX** de `tecnocampus.cat`.

**a)** Quina seqüència de comandes ha d'utilitzar per consultar el domini i després sortir de l'eina?

- a) `type=MX`, després `tecnocampus.cat` i finalment `quit`.
- b) `set type=MX`, després `tecnocampus.cat` i finalment `exit`.
- c) `select MX tecnocampus.cat` i finalment `close`.
- d) `server MX tecnocampus.cat` i finalment `exit`.

**b)** Quina instrucció permet canviar el servidor DNS de consulta a `8.8.8.8` sense sortir del mode interactiu?

- a) `set dns=8.8.8.8`.
- b) `use 8.8.8.8`.
- c) `server 8.8.8.8`.
- d) `forward 8.8.8.8`.

#### Resposta

**a) Opció correcta: b)** (`set type=MX`, després el domini i `exit`). Seqüència completa:

```bash
nslookup
```

```text
> set type=MX
> tecnocampus.cat
> exit
```

`set type=MX` selecciona els registres de correu. El nom del domini executa la consulta i `exit` tanca la sessió interactiva.

**b) Opció correcta: c)** (`server 8.8.8.8`). Dins de `nslookup`:

```text
> server 8.8.8.8
```

A partir d'aquest moment, les consultes següents d'aquella sessió es dirigiran al **resolutor seleccionat**, sempre que sigui accessible. Canviar el servidor consultat dins de `nslookup` **no modifica per si sol** la configuració DNS general del sistema operatiu.

### Cas 2. Resolució d'incidències: `hosts` i TTL

#### Enunciat

Un ordinador resol `intranet.maresme.cat` cap a l'adreça antiga `192.168.1.50`, mentre que la resta de companys ja obtenen `192.168.1.99` del servidor DNS local.

**a)** Quin fitxer de l'equip revisaries abans de modificar el servidor DNS corporatiu?

- a) L'arxiu de configuració del registre SOA local.
- b) L'arxiu `hosts` de l'equip local.
- c) L'arxiu de transferència de zona de la xarxa `in-addr.arpa`.
- d) El fitxer de configuració dels servidors arrel.

**b)** Un cop obtinguda la IP nova des del servidor, durant quant de temps pot mantenir-se una còpia DNS a la memòria cau?

- a) Permanentment fins que es reiniciï el router de l'empresa.
- b) Durant el temps de vida especificat pel valor TTL del registre.
- c) Exactament 512 segons, equivalent al límit de bytes UDP.
- d) Fins que el secundari faci una transferència de zona completa.

#### Resposta

**a) Opció correcta: b) El fitxer `hosts` de l'equip local.**

En Linux habitualment es troba a:

```text
/etc/hosts
```

En Windows, a:

```text
C:\Windows\System32\drivers\etc\hosts
```

Una entrada local desactualitzada podria ser:

```text
192.168.1.50    intranet.maresme.cat
```

Cal revisar-la i corregir-la o eliminar-la **si es confirma que és la causa**. No s'ha de deduir només de la diferència entre equips que el fitxer `hosts` sigui necessàriament responsable: també podria intervenir la memòria cau, un DNS diferent o la configuració del navegador.

**b) Opció correcta: b) Durant el TTL del registre.**

**TTL** (*Time To Live*) és el temps màxim durant el qual una resposta DNS es pot reutilitzar des d'una memòria cau, segons les regles del sistema. Per exemple, si es rep un registre amb `TTL = 300`, el temps inicial és de **300 segons = 5 minuts**. El valor real l'ha de proporcionar la resposta consultada; **l'enunciat no dona un TTL numèric**.

Quan una entrada local de `hosts` es modifica, el seu comportament no s'ha de confondre automàticament amb el TTL d'una resposta DNS obtinguda de la xarxa.

---

<a id="part-3"></a>

## Part 3. Control pràctic: auditoria i resolució de noms DNS (10 % de la nota)

> **Execució de referència:** aquesta part s'ha tornat a executar pas a pas el **01/12/2026** des de la terminal del client **Zorin OS** (`user1-VirtualBox`), amb captures de cada ordre i de la seva sortida real. La resolució publicada anteriorment (execució del 17/11/2026) **es conserva íntegrament** a l'[Annex A](#annex-a) com a material de contrast.

### Context de l'activitat

Sou l'administrador/a de sistemes júnior de **NetMaresme Logistics S.A.**. El departament de sistemes està migrant la infraestructura web i de correu i us demana una comprovació tècnica real des d'un equip client **Zorin OS**: funcionament de dominis corporatius i públics, jerarquia de servidors autoritatius, resolució inversa i resolució local a la xarxa de l'oficina.

#### Entorn utilitzat en l'execució de referència

| Element | Valor observat | Observació |
|---|---|---|
| Client | Zorin OS · `user1-VirtualBox` | Màquina virtual a VirtualBox. |
| Interfície `enp0s3` | `10.0.2.15/24` | Adaptador **NAT**: dona accés a Internet. |
| Interfície `enp0s8` | `192.168.56.101/24` | Adaptador **només amfitrió** (*host-only*): enllaç local amb l'equip Windows amfitrió. |
| Segon equip (Bloc D) | Amfitrió Windows · `laptop-marti-zamora-merino` | Respon a la xarxa `192.168.56.0/24` amb l'adreça `192.168.56.1`. |
| Resolutor del sistema | `127.0.0.53` (stub de `systemd-resolved`) | Reenvia a `8.8.8.8`, `8.8.4.4` i `fd17:625c:f037:2::3` (DNS de l'enllaç NAT). |

> **Adaptació de l'entorn:** l'enunciat demana un adaptador **pont** (*bridged*) per a la xarxa de l'aula. En aquesta execució el segon equip és el mateix amfitrió Windows, accessible per l'adaptador **només amfitrió**. Per a mDNS el resultat és equivalent: tots dos equips comparteixen el mateix enllaç local.

#### Criteris per interpretar les evidències

- La comanda i el **tipus de registre** consultat han de ser coherents amb la pregunta.
- Les IP, els servidors NS i els valors SOA de dominis públics **no són valors invariants**: es corregeixen a partir de les sortides reals documentades per l'alumne.
- Un `timeout`, `SERVFAIL` o un `ping` sense resposta **no equivalen automàticament** a una execució incorrecta: cal comprovar la causa i valorar el procés seguit.
- `dig` s'utilitza habitualment per a consultes no interactives; **`nslookup`** és l'eina indicada quan l'exercici exigeix un **prompt interactiu**.

<a id="barem-part-3"></a>

### Barem de correcció de la Part 3 (2 + 2 + 2 + 1 = 7 punts)

La Part 3 es valora sobre **7 punts**, repartits per blocs segons el criteri **2 + 2 + 2 + 1**. La nota del bloc es converteix després al pes que té la Part 3 en el control: `nota Part 3 (sobre 10) = punts obtinguts / 7 × 10`.

| Bloc | Apartat | Què s'ha de demostrar | Valor |
|---|---|---|---:|
| **A** · Dominis i autoritatius | **1.1** Consulta bàsica | Comanda correcta (0,20) · IPv4 obtinguda (0,15) · servidor que respon (0,15) | **0,50** |
| | **1.2** Servidors NS | Comanda amb tipus `NS` (0,25) · almenys un NS identificat (0,25) | **0,50** |
| | **1.3** Flag `aa` | Consulta `dig @NS … SOA` ben formada (0,40) · identificar `aa` (0,20) · explicar-ne el significat i la diferència amb un resolutor públic (0,40) | **1,00** |
| | | **Total bloc A** | **2,00** |
| **B** · Zona i inversa | **2.1** Consultes | Consulta `SOA` de `upc.edu` (0,25) · consulta `PTR` de `8.8.8.8` (0,25) | **0,50** |
| | **2.2** Interpretació | MNAME (0,20) · serial (0,20) · refresh amb unitats (0,15) · nom PTR (0,20) | **0,75** |
| | **2.3** Raonament | Funció de `serial` i `refresh` en el secundari (0,40) · ordre invers a `in-addr.arpa` (0,35) | **0,75** |
| | | **Total bloc B** | **2,00** |
| **C** · `nslookup` interactiu | **3.1** MX | Seqüència interactiva correcta (0,30) · servidor de correu + preferència (0,30) | **0,60** |
| | **3.2** Canvi de servidor i AAAA | `server 1.1.1.1` (0,20) · `set type=AAAA` (0,20) · consulta `wikipedia.org` amb IPv6 (0,20) · sortida amb `exit` (0,20) | **0,80** |
| | **3.3** Interpretació | Diferència MX/AAAA (0,30) · efecte de `server` (0,15) · **una única captura** amb tot el procés (0,15) | **0,60** |
| | | **Total bloc C** | **2,00** |
| **D** · mDNS | **4.1** Hostnames | Nom del Zorin (0,10) · nom del segon equip (0,10) | **0,20** |
| | **4.2** Prova `.local` | Comanda (0,15) · indicar si resol i a quina IP (0,15) · resultat observat (0,10) | **0,40** |
| | **4.3** Interpretació | mDNS + UDP 5353 (0,15) · diferència amb `/etc/hosts` (0,15) · comprovació de diagnosi (0,10) | **0,40** |
| | | **Total bloc D** | **1,00** |
| | | **TOTAL PART 3** | **7,00** |

**Criteris transversals** (segons les notes del control):

- Una resposta **sense argumentació ni evidència** no puntua, encara que el valor sigui correcte.
- Un valor **inventat** o que no coincideix amb la captura aportada es puntua amb **0** en aquell ítem.
- Una prova que falla (`timeout`, `100% packet loss`) **puntua** si l'alumne la documenta i n'analitza la causa.
- Es pot descomptar fins a **0,25 punts per bloc** per falta d'estructura, desordre de les evidències o faltes d'ortografia reiterades.

---

### Bloc A. Resolució de dominis i servidors autoritatius (2 punts)

**Objectiu:** comprovar com es resol un domini i diferenciar un resolutor d'un servidor autoritatiu.

#### A.1. Consulta bàsica: `gencat.cat` (0,50 punts)

##### Enunciat

Executeu una consulta DNS per obtenir l'adreça IPv4 del domini `gencat.cat`. Anoteu la comanda utilitzada, una adreça IPv4 obtinguda i el servidor DNS que ha respost a la consulta.

##### Resposta

```bash
dig gencat.cat A
```

Per saber quin DNS real hi ha darrere del resolutor local:

```bash
resolvectl dns
```

| Dada demanada | Valor observat |
|---|---|
| Comanda | `dig gencat.cat A` |
| IPv4 obtinguda | `83.247.151.41` (registre `A`, TTL `1691` s) |
| Servidor que respon | `127.0.0.53#53` (stub local de `systemd-resolved`) |
| DNS de xarxa configurats | `8.8.8.8`, `8.8.4.4` i `fd17:625c:f037:2::3` a `enp0s3` |

**Interpretació:** el camp `SERVER` mostra el **resolutor local** del sistema (`127.0.0.53`), no un servidor autoritatiu de `gencat.cat`. Aquest resolutor reenvia la consulta als DNS configurats a la interfície NAT. Els flags `rd ra`, sense `aa`, ho confirmen: la resposta és **recursiva i no autoritativa**.

![Consulta A de gencat.cat i DNS configurats al client](../Imatges/Practiques_i_Examen/03_Control_01_DNS_Solucionari/14-a1-dig-gencat-resolvectl.png)

#### A.2. Identificació de servidors: `escolapia.cat` (0,50 punts)

##### Enunciat

Executeu una consulta per identificar els servidors de noms (registres `NS`) del domini `escolapia.cat`. Anoteu almenys un servidor de noms retornat.

##### Resposta

```bash
dig escolapia.cat NS
```

A la secció `ANSWER SECTION` apareixen dos registres `NS`:

```text
escolapia.cat.    900    IN    NS    dns1.nominalia.com.
escolapia.cat.    900    IN    NS    dns2.nominalia.com.
```

**Servidors de noms identificats:** `dns1.nominalia.com.` i `dns2.nominalia.com.`. Són els servidors publicats com a **autoritatius de la zona** `escolapia.cat`. La consulta l'ha resolta igualment el resolutor local (`127.0.0.53`).

![Consulta NS d'escolapia.cat](../Imatges/Practiques_i_Examen/03_Control_01_DNS_Solucionari/15-a2-dig-escolapia-ns.png)

#### A.3. Interpretació de la resposta: flag `aa` (1,00 punt)

##### Enunciat

Utilitzant `dig`, feu una consulta del registre `SOA` de `escolapia.cat` directament a un dels servidors autoritatius identificats. Comproveu si apareix el flag `aa` i expliqueu breument què indica i en què es diferencia de la resposta d'un resolutor públic.

##### Resposta

**Consulta al servidor autoritatiu:**

```bash
dig @dns1.nominalia.com escolapia.cat SOA
```

```text
;; flags: qr aa rd; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 1
;; WARNING: recursion requested but not available
escolapia.cat.  900  IN  SOA  dns1.nominalia.com. root.dns1.nominalia.com. 1793976590 86400 7200 2592000 300
;; SERVER: 81.88.61.3#53(dns1.nominalia.com) (UDP)
```

![Consulta SOA directa al servidor autoritatiu amb flag aa](../Imatges/Practiques_i_Examen/03_Control_01_DNS_Solucionari/16-a3-soa-autoritatiu-aa.png)

**Consulta de contrast a un resolutor públic:**

```bash
dig @8.8.8.8 escolapia.cat SOA
```

```text
;; flags: qr rd ra; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 1
;; SERVER: 8.8.8.8#53(8.8.8.8) (UDP)
```

![Consulta SOA d'escolapia.cat al resolutor públic 8.8.8.8](../Imatges/Practiques_i_Examen/03_Control_01_DNS_Solucionari/17-a3-soa-resolutor-public.png)

**Comparació de les dues respostes:**

| Aspecte | `@dns1.nominalia.com` (`81.88.61.3`) | `@8.8.8.8` |
|---|---|---|
| Flag `aa` | **Sí** (`qr aa rd`) | **No** (`qr rd ra`) |
| Flag `ra` (recursió disponible) | No. `dig` avisa: *recursion requested but not available* | Sí |
| Tipus de servidor | **Autoritatiu** de la zona | **Resolutor recursiu** públic |
| Dades SOA | `1793976590 86400 7200 2592000 300` | Les mateixes |

**Interpretació:**

- El flag **`aa`** (*Authoritative Answer*) indica que la resposta la dona un servidor que **té la zona carregada** i n'és la font oficial. No ve de la memòria cau d'un tercer.
- El resolutor públic `8.8.8.8` retorna **les mateixes dades**, però sense `aa`: les ha obtingudes consultant els autoritatius o de la seva memòria cau. Per això ofereix recursió (`ra`), cosa que l'autoritatiu no fa.
- L'avís `recursion requested but not available` és normal: `dig` demana recursió per defecte (`rd`), però un servidor purament autoritatiu no resol dominis aliens.
- El flag `aa` descriu l'**origen** de la resposta. **No garanteix** l'autenticitat criptogràfica de les dades; aquesta és una funció de DNSSEC.

### Bloc B. Informació de zona i resolució inversa (2 punts)

**Objectiu:** identificar informació administrativa del DNS i entendre la resolució d'una IP cap a un nom.

#### B.1. Consultes: SOA de `upc.edu` i PTR de `8.8.8.8` (0,50 punts)

##### Enunciat

Executeu les consultes necessàries per obtenir el registre `SOA` del domini `upc.edu` i la resolució inversa (`PTR`) de l'adreça `8.8.8.8`.

##### Resposta

```bash
dig upc.edu SOA
```

![Consulta SOA de upc.edu](../Imatges/Practiques_i_Examen/03_Control_01_DNS_Solucionari/18-b1-soa-upc.png)

```bash
dig -x 8.8.8.8
host 8.8.8.8
```

L'opció `-x` construeix automàticament el nom `8.8.8.8.in-addr.arpa.` i demana el registre `PTR`. `host` és una alternativa més breu.

![Resolució inversa PTR de 8.8.8.8 amb dig -x i host](../Imatges/Practiques_i_Examen/03_Control_01_DNS_Solucionari/19-b1-ptr-dig-host-8-8-8-8.png)

#### B.2. Interpretació dels resultats (0,75 punts)

##### Enunciat

A partir de les respostes, identifiqueu el servidor principal indicat al SOA, el número de sèrie (*serial*), el temps de refresc (*refresh*) i el nom retornat per la consulta inversa, si existeix.

##### Resposta

Registre SOA obtingut:

```text
upc.edu.  21600  IN  SOA  ns.upc.edu. hostmaster.upcnet.es. 2019142732 1800 900 1814400 7200
```

| Camp | Valor observat | Significat |
|---|---|---|
| **MNAME** (servidor principal) | `ns.upc.edu.` | Servidor primari indicat per a la zona. |
| **RNAME** (contacte) | `hostmaster.upcnet.es.` | Equival a l'adreça `hostmaster@upcnet.es`. |
| **Serial** | `2019142732` | Versió actual de la zona. |
| **Refresh** | `1800` s = **30 minuts** | Cada quant el secundari comprova si hi ha canvis. |
| Retry | `900` s = 15 minuts | Espera abans de reintentar si el primari no respon. |
| Expire | `1814400` s = 21 dies | Temps màxim que el secundari manté la còpia sense contactar amb el primari. |
| Minimum / TTL negatiu | `7200` s = 2 hores | Temps de memòria cau per a respostes negatives. |

**Consulta inversa:** `8.8.8.8.in-addr.arpa.  6160  IN  PTR  dns.google.` → el nom retornat és **`dns.google.`**.

> **Evidència del funcionament del serial:** a l'execució anterior (17/11/2026, [Annex A](#annex-a)) el serial de `upc.edu` era `2019142543`; ara és `2019142732`. L'administrador de la zona hi ha fet canvis entre les dues dates i el serial ha augmentat. És exactament el mecanisme que permet als secundaris detectar que s'han d'actualitzar.

#### B.3. Raonament tècnic (0,75 punts)

##### Enunciat

Expliqueu breument per què un servidor DNS secundari necessita els valors `serial` i `refresh`. Indiqueu també per què, en una resolució inversa IPv4, els octets apareixen en ordre invers dins de `in-addr.arpa`.

##### Resposta

- **`refresh`** fixa **cada quant** el secundari pregunta pel SOA del primari. Amb `upc.edu`, cada **1800 s**.
- **`serial`** és el **número de versió** de la zona. El secundari compara el serial rebut amb el de la seva còpia: si és més gran, demana una transferència de zona (**AXFR** completa o **IXFR** incremental); si és igual, no transfereix res. Sense serial, el secundari no podria saber si la seva còpia està obsoleta i hauria de transferir sempre la zona sencera.
- **Ordre invers a `in-addr.arpa`:** els noms DNS es llegeixen de **dreta a esquerra**, del més general al més concret (`.` → `arpa` → `in-addr` → …). Les adreces IPv4 són al revés: el primer octet és el més general (la xarxa). Invertint els octets, la jerarquia de la IP coincideix amb la del DNS. Així es pot **delegar** la resolució inversa de cada bloc d'adreces al seu propietari. Per exemple, `8.8.8.8` → `8.8.8.8.in-addr.arpa.`, i `192.168.50.20` → `20.50.168.192.in-addr.arpa.`.

**Important:** crear un registre `A` no crea automàticament el `PTR` corresponent; la zona inversa es gestiona per separat.

### Bloc C. Consultes interactives amb `nslookup` (2 punts)

**Objectiu:** treballar amb diferents tipus de registres i canviar el servidor DNS consultat.

#### C.1. Consulta de correu electrònic (0,60 punts)

##### Enunciat

Inicieu `nslookup` en mode interactiu i consulteu els registres MX de `google.com`. Anoteu les comandes utilitzades i un servidor de correu retornat amb el seu valor de preferència.

##### Resposta

```text
$ nslookup
> set type=MX
> google.com
```

Resposta obtinguda (servidor per defecte `127.0.0.53`):

```text
Non-authoritative answer:
google.com      mail exchanger = 10 smtp.google.com.
```

- **Servidor de correu:** `smtp.google.com.`
- **Preferència:** `10`. Com més baix és el valor, més prioritari és el servidor. Aquí només n'hi ha un.

La resposta és **no autoritativa** perquè l'ha donada el resolutor local, no un servidor autoritatiu de `google.com`.

#### C.2. Canvi de servidor i consulta IPv6 (0,80 punts)

##### Enunciat

Sense sortir del mode interactiu: canvieu el servidor DNS de consulta a `1.1.1.1`, configureu una consulta de tipus AAAA, consulteu `wikipedia.org`, anoteu una adreça IPv6 retornada si n'hi ha i sortiu amb `exit`.

##### Resposta

```text
> server 1.1.1.1
Default server: 1.1.1.1
Address: 1.1.1.1#53
> set type=AAAA
> wikipedia.org
Server:         1.1.1.1
Address:        1.1.1.1#53

Non-authoritative answer:
Name:   wikipedia.org
Address: 2a02:ec80:600:ed1a::1
> exit
```

**IPv6 obtinguda:** `2a02:ec80:600:ed1a::1`. Les línies `Server: 1.1.1.1` confirmen que aquesta consulta ja no ha passat pel resolutor local.

#### C.3. Interpretació i captura única (0,60 punts)

##### Enunciat

Expliqueu breument quina diferència hi ha entre els registres MX i AAAA i què heu modificat en canviar el servidor DNS dins de `nslookup`. Adjunteu una única captura que mostri les comandes i les consultes realitzades.

##### Resposta

- **MX** (*Mail eXchanger*) associa un **domini** amb el **nom** dels servidors que reben el seu correu, amb una **preferència** numèrica. No conté cap IP: el nom `smtp.google.com` s'ha de resoldre després amb A/AAAA.
- **AAAA** associa un **nom** amb una **adreça IPv6** (128 bits). És l'equivalent IPv6 del registre `A`.
- **`server 1.1.1.1`** canvia el servidor al qual `nslookup` envia les consultes **només durant aquella sessió interactiva**. No modifica la configuració DNS de Zorin OS: en sortir amb `exit`, el sistema continua utilitzant `127.0.0.53`.

**Captura única de tot el procés (C.1 + C.2):**

![Sessió interactiva de nslookup: MX de google.com, canvi a 1.1.1.1 i AAAA de wikipedia.org](../Imatges/Practiques_i_Examen/03_Control_01_DNS_Solucionari/20-c-nslookup-interactiu-mx-aaaa.png)

### Bloc D. Resolució local amb mDNS (1 punt)

> **Observació de numeració:** el PDF etiqueta aquest apartat com a «Bloc C» per segona vegada. Aquí s'identifica com a **Bloc D**, perquè és el quart bloc de la Part 3.

**Objectiu:** comprovar com es poden resoldre noms dins d'una xarxa local sense un servidor DNS centralitzat.

#### D.1. Identificació dels equips (0,20 punts)

##### Enunciat

Esbrineu el nom de màquina (*hostname*) del vostre Zorin OS i el d'un segon equip connectat a la mateixa xarxa local. Anoteu els dos noms.

##### Resposta

```bash
hostname
ip -br addr
```

| Equip | Hostname | Adreça a l'enllaç local |
|---|---|---|
| Client Zorin OS | `user1-VirtualBox` | `192.168.56.101/24` · `fe80::55e6:a5b3:6071:e7ca` (`enp0s8`) |
| Amfitrió Windows (segon equip) | `laptop-marti-zamora-merino` | `192.168.56.1` |

El nom de l'equip Windows es pot comprovar amb `hostname` a PowerShell.

#### D.2. Comprovació de la resolució `.local` (0,40 punts)

##### Enunciat

Executeu una prova utilitzant el nom del segon equip acabat en `.local`. Anoteu la comanda utilitzada, si el nom s'ha resolt correctament a una IP i el resultat observat.

##### Resposta

**Des de Zorin cap a l'amfitrió Windows:**

```bash
ping -c 3 laptop-marti-zamora-merino.local
getent hosts laptop-marti-zamora-merino.local
systemctl is-active avahi-daemon
```

| Dada demanada | Resultat observat |
|---|---|
| Comanda | `ping -c 3 laptop-marti-zamora-merino.local` |
| S'ha resolt el nom? | **Sí**, a `192.168.56.1`, confirmat també amb `getent hosts` |
| Resultat del `ping` | `3 packets transmitted, 0 received, 100% packet loss` |
| Servei mDNS al client | `avahi-daemon` → `active` |

**Interpretació:** la **resolució mDNS ha funcionat**: `ping` mostra la IP de destinació a la primera línia i `getent hosts` retorna el mateix resultat sense enviar cap paquet ICMP. La pèrdua del 100 % **no és un error de DNS**: el tallafoc de Windows, per defecte, **no respon als ICMP Echo Request**. Resoldre un nom i rebre resposta al `ping` són dues comprovacions diferents.

![hostname, ip -br addr, ping .local, getent hosts i estat d'avahi-daemon a Zorin](../Imatges/Practiques_i_Examen/03_Control_01_DNS_Solucionari/21-d-mdns-zorin-amfitrio.png)

**En sentit contrari (Windows → Zorin):** la captura de l'execució anterior mostra `ping user1-VirtualBox.local` des de PowerShell. El nom es resol a `fe80::55e6:a5b3:6071:e7ca%9`, que coincideix amb l'adreça d'enllaç local d'`enp0s8` observada ara amb `ip -br addr`, i rep 4 respostes. En aquest sentit el `ping` funciona perquè Zorin no bloqueja ICMP.

![Resolució i ping correctes del nom user1-VirtualBox.local des de Windows](../Imatges/Practiques_i_Examen/03_Control_01_DNS_Solucionari/13-d-mdns-local-correcte.png)

#### D.3. Interpretació i diagnosi (0,40 punts)

##### Enunciat

Expliqueu breument quin protocol permet resoldre noms `.local` i quin port UDP utilitza, quina diferència hi ha entre aquest mecanisme i definir manualment una entrada al fitxer `/etc/hosts`, i, si la resolució falla, quina comprovació faríeu per investigar el problema.

##### Resposta

- **Protocol:** **mDNS** (*Multicast DNS*). Port **UDP 5353**, grups multicast **`224.0.0.251`** (IPv4) i **`ff02::fb`** (IPv6). L'equip que pregunta envia la consulta a tot l'enllaç local i el propietari del nom respon ell mateix, **sense servidor DNS central**. A Zorin el servei el proporciona **Avahi** (`avahi-daemon`) i, a Windows, el mateix sistema operatiu.
- **Diferència amb `/etc/hosts`:**

| mDNS | `/etc/hosts` |
|---|---|
| Dinàmic: si l'equip canvia d'IP, la resposta s'actualitza sola. | Estàtic: s'ha d'editar a mà a **cada** equip. |
| Funciona a qualsevol equip de l'enllaç que tingui mDNS. | Només afecta l'equip on s'ha escrit l'entrada. |
| Limitat al segment local; no travessa routers. | Funciona amb qualsevol IP, encara que sigui remota. |
| Depèn que el servei estigui actiu i que el tallafoc permeti UDP 5353. | No depèn de la xarxa, però pot quedar desactualitzat. |

- **Comprovacions si falla** (n'hi ha prou amb una de ben justificada):
  1. `systemctl status avahi-daemon` per verificar que el servei mDNS està actiu al client.
  2. `ip -br addr` per confirmar que tots dos equips són al **mateix enllaç** (aquí, `192.168.56.0/24`).
  3. `getent hosts nom.local` o `avahi-resolve -n nom.local` per separar la **resolució** de la connectivitat ICMP.
  4. Revisar que el tallafoc dels dos equips permeti **UDP 5353**, sense confondre-ho amb el bloqueig d'ICMP que afecta el `ping`.

**Conclusió:** un nom `.local` es pot resoldre correctament amb mDNS encara que el `ping` no rebi resposta. És el cas observat cap a l'amfitrió Windows en aquesta execució.

### Valoració de l'execució de referència

Aplicant el barem anterior a l'execució del 01/12/2026:

| Bloc | Punts possibles | Punts assolits | Comentari |
|---|---:|---:|---|
| A | 2,00 | 2,00 | Inclou la consulta directa a `@dns1.nominalia.com` amb `aa`, que faltava a l'execució anterior. |
| B | 2,00 | 2,00 | Camps SOA identificats amb unitats; PTR verificat amb dues eines. |
| C | 2,00 | 2,00 | Una sola captura amb tota la sessió interactiva, tal com demana l'enunciat. |
| D | 1,00 | 1,00 | Resolució mDNS demostrada en tots dos sentits; la pèrdua ICMP està diagnosticada, no amagada. |
| **Total** | **7,00** | **7,00** | Equival a **10/10** en la Part 3. |

---

<a id="observacions-docents"></a>

## Observacions docents per a la correcció

1. **Pregunta 3 del test:** la resposta prevista és `dig`, però `nslookup` també admet consultes no interactives. Si s'avalua com a pregunta d'opció única, convé valorar aquesta ambigüitat abans d'aplicar cap penalització.
2. **Pregunta 4 del test:** `AAA` no és un registre DNS estàndard; el `SOA` tampoc identifica directament una IP. No hi ha una única resposta indiscutible amb aquest enunciat i aquestes opcions. Es recomana **anul·lar-la o acceptar respostes justificades**.
3. **Pregunta 7 del test:** el fitxer `hosts`, la memòria cau i els DNS poden intervenir en ordres que depenen del sistema. No és exacte afirmar universalment que el fitxer `hosts` es carrega sempre a la memòria cau en iniciar sessió.
4. **Pregunta 11 del test:** on apareix `SVR`, el nom tècnic correcte del registre de servei és `SRV`. La resposta de la pregunta continua essent `MX`.
5. **Pregunta 15 del test:** les opcions impreses estan mal maquetades: hi ha un nom de PDF com a alternativa i la resposta prevista està dividida en dues opcions. **No s'ha de penalitzar** l'alumnat per no trobar una opció ben formada. És preferible anul·lar o compensar aquest ítem.
6. **Percentatges del PDF:** el qüestionari val el **20 %**, els casos (Part 2) el **70 %** i el control pràctic (Part 3) el **10 %**, que sumen el **100 %**. *(Una versió anterior d'aquest solucionari indicava erròniament un 10 % per a la Part 2.)* La Part 3 es puntua internament sobre **7 punts** (criteri **2 + 2 + 2 + 1**) i es converteix al seu pes: `punts / 7 × 10`.
7. **Part 3, quart bloc:** el PDF el torna a anomenar «Bloc C»; en aquest solucionari s'identifica com a **Bloc D** per evitar confusions.
8. **Resultats de consultes públiques:** cal corregir `gencat.cat`, `escolapia.cat`, `upc.edu`, `google.com` i `wikipedia.org` segons les **captures i les sortides realment obtingudes**. Una IP o un serial diferents no són necessàriament incorrectes si corresponen a una consulta vàlida.
9. **mDNS i entorn de xarxa:** una fallada tècnica del laboratori no hauria de suposar automàticament un zero si l'alumne ha executat les proves, ha identificat el problema i ha documentat les evidències disponibles.

## Criteri pedagògic general

En els exercicis pràctics no s'ha de valorar únicament que aparegui una resposta «correcta», sinó també si l'alumne **ha triat una ordre adequada, ha identificat la informació rellevant i ha justificat la conclusió**. Quan existeixen diverses causes possibles, cal premiar una diagnosi fonamentada en les observacions i no en hipòtesis sense comprovar.

---

<a id="annex-a"></a>

## Annex A. Execució anterior de la Part 3 (17/11/2026)

> Es conserva sense canvis la resolució publicada abans de l'execució de referència del 01/12/2026. Serveix per contrastar valors que canvien amb el temps (per exemple, el serial de `upc.edu`) i per mantenir les captures de diagnosi originals. Quan hi hagi discrepàncies, preval la [Part 3](#part-3) actual.

### Part 3. Control pràctic: auditoria i resolució de noms DNS (al PDF figura com a 10 %)

#### Context de l'activitat

Sou tècnics júnior de **NetMaresme Logistics S.A.** i treballeu des d'un equip **Zorin OS** per revisar dominis, servidors autoritatius, registres, resolució inversa, consultes interactives i mDNS.

##### Criteris per interpretar les evidències

- La comanda i el **tipus de registre** consultat han de ser coherents amb la pregunta.
- Les IP, els servidors NS i els valors SOA de dominis públics **no s'han de memoritzar com a valors invariants**: es corregeixen a partir de les sortides reals documentades per l'alumne.
- Un `timeout`, `SERVFAIL`, un error de xarxa o una prova mDNS fallida **no equivalen automàticament** a haver executat malament l'activitat. Cal comprovar la causa i valorar el procés seguit.
- `dig` s'utilitza habitualment per a consultes no interactives; **`nslookup`** és l'eina indicada quan l'exercici exigeix un **prompt interactiu**.

#### Bloc A. Resolució de dominis i servidors autoritatius

**Objectiu:** comprovar la resolució d'un domini i distingir un resolutor d'un servidor DNS autoritatiu.

##### A.1. Consulta bàsica: `gencat.cat`

###### Enunciat

Executeu una consulta per obtenir l'IPv4 de `gencat.cat`. Anoteu la comanda, una IP retornada i el servidor DNS que ha respost.

###### Resposta

Per exemple:

```bash
dig gencat.cat A
```

O bé:

```bash
nslookup -type=A gencat.cat
```

Amb `dig`, cal mirar:

- **`ANSWER SECTION`**: un o diversos registres `A` amb les IPv4 retornades.
- **`SERVER`**: IP del resolutor que ha contestat la consulta, habitualment amb `#53` per identificar el port de servei DNS.

La resposta de `gencat.cat` **pot variar**. També pot aparèixer `127.0.0.53` com a servidor DNS consultat si el sistema utilitza un resolutor local; en aquest cas, `resolvectl status` ajuda a determinar els DNS de xarxa que utilitza el sistema.

**Conclusió esperada:** el registre `A` relaciona el nom amb una adreça IPv4, i el camp `SERVER` identifica el servidor que ha respost a aquella consulta, **no necessàriament un autoritatiu del domini**.

**Evidència de les captures:** `dig` i `nslookup` retornen `83.247.151.41` en aquesta prova. La consulta de `dig` indica `127.0.0.53#53` com a servidor consultat; aquests valors són els observats a la captura, no valors permanents.

![Consulta A de gencat.cat amb dig](../Imatges/Practiques_i_Examen/03_Control_01_DNS_Solucionari/01-a-dig-gencat.png)

![Consulta A de gencat.cat amb nslookup](../Imatges/Practiques_i_Examen/03_Control_01_DNS_Solucionari/02-a-nslookup-gencat.png)

##### A.2. Identificació de servidors: `escolapia.cat`

###### Enunciat

Consulteu els registres `NS` de `escolapia.cat` i anoteu almenys un servidor de noms retornat.

###### Resposta

```bash
dig escolapia.cat NS
```

O bé:

```bash
nslookup -type=NS escolapia.cat
```

A la secció de resposta cal identificar els registres `NS` disponibles. Aquests registres indiquen els **servidors de noms publicats per a la zona**. El nom concret dels servidors que apareixen en una consulta real s'ha de documentar; **no es fixa cap valor com a resposta universal**.

En les captures d'aquesta prova apareixen `dns1.nominalia.com.` i `dns2.nominalia.com.`.

![Consulta NS d'escolapia.cat amb dig](../Imatges/Practiques_i_Examen/03_Control_01_DNS_Solucionari/03-a-dig-escolapia-ns.png)

![Consulta NS d'escolapia.cat amb nslookup](../Imatges/Practiques_i_Examen/03_Control_01_DNS_Solucionari/04-a-nslookup-escolapia-ns.png)

##### A.3. Autoritat de la resposta i flag `aa`

###### Enunciat

Amb `dig`, consulteu el registre `SOA` de `escolapia.cat` directament a un dels servidors autoritatius identificats. Comproveu el flag `aa` i compareu-lo amb una consulta a un resolutor públic.

###### Resposta

Primer s'ha d'identificar un servidor `NS` real amb la consulta anterior. Un cop seleccionat, la forma general és:

```bash
dig @NOM_SERVIDOR_NS escolapia.cat SOA
```

Per comparar-lo amb un resolutor públic:

```bash
dig @8.8.8.8 escolapia.cat SOA
```

La captura de la consulta ordinària (`dig escolapia.cat SOA`) mostra una resposta del resolutor local `127.0.0.53` amb els flags `rd ra`, **sense `aa`**. És una resposta útil per comparar, però no és una consulta directa al servidor autoritatiu. Per obtenir aquesta evidència, cal executar la consulta amb `@dns1.nominalia.com` i comprovar si la resposta inclou `aa`.

**Interpretació:**

- Si la resposta del servidor autoritatiu conté el flag **`aa`** (*Authoritative Answer*), indica que està responent autoritativament per la informació sol·licitada.
- Un **resolutor recursiu públic** habitualment proporciona una resposta **no autoritativa**, obtinguda d'altres servidors o de la memòria cau. Poder respondre no el converteix en autoritatiu de la zona.
- El flag `aa` indica la naturalesa de la resposta; **no garanteix per si sol** l'autenticitat criptogràfica de les dades. Aquesta és una qüestió diferent, relacionada amb DNSSEC.

Si un servidor identificat com a NS no és accessible des de la xarxa de l'alumne, cal documentar l'error i contrastar-ne l'accessibilitat; no s'ha d'inventar una resposta amb `aa`.

![Resposta SOA d'escolapia.cat obtinguda del resolutor local](../Imatges/Practiques_i_Examen/03_Control_01_DNS_Solucionari/05-a-soa-resolutor-local.png)

> **Nota sobre les captures de diagnosi:** dues proves inicials no són consultes vàlides al servidor indicat: en una s'ha omès `@` davant de `8.8.8.8` i en una altra s'ha escrit el nom de l'equip com a primer argument. Per això, no s'utilitzen com a evidència d'una resposta autoritativa. La sintaxi correcta és `dig @8.8.8.8 escolapia.cat SOA` o `dig @dns1.nominalia.com escolapia.cat SOA`.

#### Bloc B. Informació de zona i resolució inversa

**Objectiu:** interpretar el SOA i fer una consulta d'IP a nom.

##### B.1. Consultes sobre `upc.edu` i `8.8.8.8`

###### Enunciat

Feu una consulta del registre `SOA` de `upc.edu` i una resolució inversa (`PTR`) de la IP `8.8.8.8`.

###### Resposta

```bash
dig upc.edu SOA
```

```bash
dig -x 8.8.8.8
```

Una alternativa vàlida per a la consulta inversa és:

```bash
host 8.8.8.8
```

![Consulta SOA de upc.edu](../Imatges/Practiques_i_Examen/03_Control_01_DNS_Solucionari/06-b-soa-upc.png)

![Consulta PTR de 8.8.8.8 amb dig](../Imatges/Practiques_i_Examen/03_Control_01_DNS_Solucionari/07-b-ptr-dig-8-8-8-8.png)

![Consulta PTR de 8.8.8.8 amb host](../Imatges/Practiques_i_Examen/03_Control_01_DNS_Solucionari/08-b-ptr-host-8-8-8-8.png)

##### B.2. Interpretació del SOA i del PTR

###### Enunciat

Identifiqueu el servidor principal indicat al SOA, el número de sèrie (*serial*), el temps de refresc (*refresh*) i el nom retornat a la consulta inversa.

###### Resposta

La sortida del **SOA** inclou, en aquest ordre conceptual:

| Camp | Què significa? |
|---|---|
| **MNAME** (servidor del SOA) | Servidor principal indicat al registre d'autoritat de la zona. |
| **RNAME** (contacte) | Nom que representa el contacte de la zona; habitualment es pot interpretar com una adreça de correu. |
| **Serial** | Número de versió de la zona que permet detectar-ne canvis. |
| **Refresh** | Interval, en segons, perquè el secundari comprovi si hi ha actualitzacions. |
| **Retry** | Temps de reintent en cas de fallada de la comprovació. |
| **Expire** | Temps límit de vigència de la còpia autoritativa sense actualització. |

**Per corregir:** els valors concrets de `upc.edu` s'han d'extreure de la sortida real de l'alumne, no d'un exemple històric o d'un valor suposat.

A la consulta inversa, la resposta és un registre **PTR** associat al nom `8.8.8.8` dins de l'espai de resolució inversa. És habitual que aquesta IP es resolgui com a `dns.google.`, però **cal acceptar i verificar la resposta observada realment**, i documentar si no s'ha obtingut cap nom.

En les captures d'aquesta prova, el SOA de `upc.edu` mostra `ns.upc.edu.` com a MNAME, el serial `2019142543` i un refresh de `1800` segons. La consulta PTR retorna `dns.google.`. Són valors observats en aquesta execució.

##### B.3. Per què s'utilitzen `serial`, `refresh` i `in-addr.arpa`?

###### Enunciat

Expliqueu breument per què un servidor DNS secundari necessita `serial` i `refresh`, i per què els octets d'una IPv4 s'escriuen en ordre invers en una consulta sota `in-addr.arpa`.

###### Resposta

- **`serial`**: identifica la versió de la zona. Quan el primari actualitza les dades i incrementa el serial, el secundari pot detectar que necessita actualitzar la seva còpia.
- **`refresh`**: estableix l'interval de comprovació periòdica. El secundari consulta el SOA segons la configuració i, si detecta una versió nova, pot iniciar una transferència de zona autoritzada, completa (**AXFR**) o incremental (**IXFR**) quan estigui disponible. També hi pot haver notificacions de canvi.
- **`in-addr.arpa`**: estructura la resolució inversa IPv4 de manera jeràrquica. En una adreça com `8.8.8.8`, els octets es col·loquen en ordre invers dins del nom consultat, per exemple `8.8.8.8.in-addr.arpa.`; amb una IP de quatre octets diferents, com `192.168.50.20`, el nom seria `20.50.168.192.in-addr.arpa.`.

**Important:** crear un registre `A` no crea automàticament el seu registre `PTR`; la resolució inversa s'ha de gestionar per separat o mitjançant un mecanisme d'actualització que ho coordini.

#### Bloc C. Consultes interactives amb `nslookup`

**Objectiu:** consultar registres MX i AAAA i seleccionar el servidor que rep la consulta.

##### C.1. Registres MX de `google.com`

###### Enunciat

Inicieu `nslookup` en mode interactiu, consulteu els registres MX de `google.com` i anoteu un servidor de correu amb el seu valor de preferència.

###### Resposta

```bash
nslookup
```

```text
> set type=MX
> google.com
```

S'ha d'anotar un registre de correu retornat i el número de **preferència**. **La llista actual i els valors numèrics s'han de llegir del resultat real**: no cal memoritzar una relació fixa de servidors.

Un registre MX assenyala un **nom de servidor de correu** (no directament una IP), i la seva preferència ajuda a establir-ne l'ordre: entre els servidors publicats, habitualment es prioritza el que tingui el **número més petit**.

En aquesta captura, `google.com` retorna `smtp.google.com.` amb preferència `10`.

![Consulta interactiva dels registres MX de google.com](../Imatges/Practiques_i_Examen/03_Control_01_DNS_Solucionari/09-c-nslookup-mx-google.png)

##### C.2. Canvi de servidor i consulta AAAA de `wikipedia.org`

###### Enunciat

Sense sortir de `nslookup`, canvieu el DNS consultat a `1.1.1.1`, seleccioneu el tipus AAAA, consulteu `wikipedia.org`, anoteu una IPv6 si n'hi ha i finalment sortiu amb `exit`.

###### Resposta

```text
> server 1.1.1.1
> set type=AAAA
> wikipedia.org
> exit
```

S'ha de buscar una resposta de tipus **AAAA**, amb una **adreça IPv6**. La IP pot variar segons el moment o la infraestructura consultada. Si no se'n retorna cap, cal consignar el resultat i distingir una resposta sense registres AAAA d'un error de connectivitat o de consulta.

En la captura, la consulta retorna `2a02:ec80:600:ed1a::1` després de canviar el servidor a `1.1.1.1`.

![Consultes interactives MX i AAAA amb nslookup](../Imatges/Practiques_i_Examen/03_Control_01_DNS_Solucionari/10-c-nslookup-mx-aaaa.png)

##### C.3. Diferència entre MX i AAAA i evidències

###### Enunciat

Expliqueu la diferència entre els registres MX i AAAA i què canvia quan es modifica el servidor dins de `nslookup`. Adjunteu una única captura del procés.

###### Resposta

- **MX**: relaciona un domini amb els noms dels servidors que reben correu electrònic i inclou les seves preferències.
- **AAAA**: relaciona un nom amb una **adreça IPv6**.
- **`server 1.1.1.1`**: fa que les consultes següents dins de la sessió de `nslookup` es dirigeixin al resolutor `1.1.1.1`. **No canvia** automàticament la configuració DNS global de Zorin OS.

La captura vàlida hauria de mostrar **comandes executades i respostes reals**. No ha de fabricar-se cap sortida: quan una consulta falla, la captura de l'error i l'anàlisi del problema són evidències útils.

#### Bloc D. Resolució local amb mDNS

> **Observació de numeració:** el PDF etiqueta aquest apartat com a «Bloc C» per segona vegada. Aquí s'identifica com a **Bloc D**, perquè és el quart bloc de la Part 3.

**Objectiu:** provar resolució de noms `.local` dins d'un mateix enllaç local.

##### D.1. Identificació dels equips

###### Enunciat

Esbrineu el `hostname` de Zorin OS i el d'un segon equip de la mateixa xarxa i anoteu-los.

###### Resposta

A cada equip es pot executar:

```bash
hostname
```

També es pot consultar el nom configurat amb:

```bash
hostnamectl
```

**No hi ha una resposta única**: cal identificar els noms reals dels dos equips participants. Els noms no han de ser inventats ni copiats d'un exemple.

La captura del client Zorin mostra `user1-VirtualBox` com a resultat de `hostname`.

![Hostname del client Zorin](../Imatges/Practiques_i_Examen/03_Control_01_DNS_Solucionari/11-d-hostname-zorin.png)

##### D.2. Prova de resolució `.local`

###### Enunciat

Proveu la resolució del nom del segon equip acabat en `.local`. Anoteu l'ordre, si s'ha pogut resoldre a una IP i quin resultat s'ha observat.

###### Resposta

Una prova possible és:

```bash
ping -c 3 nom-del-company.local
```

Cal substituir `nom-del-company` pel nom real. La prova ha de realitzar-se entre equips del **mateix enllaç local** i amb els mecanismes de mDNS adequats habilitats.

Si el nom es resol, a la sortida del `ping` habitualment es pot veure l'**adreça IP de destinació**. Tanmateix, **resoldre el nom no garanteix rebre respostes ICMP**: el ping pot fallar per un tallafoc tot i que el nom s'hagi resolt correctament.

En una prova posterior, `user1-VirtualBox.local` es resol a una adreça IPv6 d'enllaç local i rep respostes. Una comprovació prèvia des de Windows no va resoldre el nom; això documenta una fallada inicial, no una prova que mDNS no funcioni. A més, `-c` és una opció de `ping` de Linux, no de Windows.

![Comprovació de connectivitat entre equips per adreça IP](../Imatges/Practiques_i_Examen/03_Control_01_DNS_Solucionari/12-d-connectivitat-ip.png)

![Resolució i ping correctes del nom user1-VirtualBox.local](../Imatges/Practiques_i_Examen/03_Control_01_DNS_Solucionari/13-d-mdns-local-correcte.png)

##### D.3. Funcionament de mDNS i diferència amb `hosts`

###### Enunciat

Expliqueu quin protocol resol els noms `.local`, quin port UDP utilitza, la diferència amb `/etc/hosts` i què comprovaríeu si no funciona.

###### Resposta

**mDNS** (*Multicast DNS*) permet descobrir i resoldre noms dins d'un enllaç local **sense necessitat d'un servidor DNS convencional centralitzat**. Utilitza habitualment:

- **UDP 5353**.
- Multicast IPv4 **`224.0.0.251`** (i, en IPv6, **`ff02::fb`**).
- Noms acabats en **`.local`**, com `impressora.local`.

El trànsit mDNS no travessa routers de manera ordinària: habitualment s'utilitza entre equips del mateix segment local.

En canvi, una línia al fitxer local `/etc/hosts` relaciona manualment una IP amb un nom **només en aquell equip**. Per exemple:

```text
192.168.50.30    impressora.test
```

Aquesta línia no crea cap registre en un servidor DNS ni fa que altres ordinadors l'aprenguin automàticament. La resolució mitjançant `hosts` és estàtica fins que es canvia l'entrada; mDNS depèn del suport del protocol i dels anuncis o respostes dels dispositius.

**Comprovacions acceptables si falla:**

1. Confirmar que els dos equips comparteixen realment la **mateixa xarxa d'enllaç** i que les interfícies estan connectades.
2. Verificar l'adreça IP i la interfície activa amb `ip -br addr` o `nmcli device show`.
3. Revisar que el servei de mDNS/Avahi estigui habilitat als equips corresponents, per exemple `systemctl status avahi-daemon` si s'ha instal·lat.
4. Comprovar que el nom `.local` és correcte i que el tallafoc no bloqueja **UDP 5353**, sense confondre-ho amb les respostes ICMP del `ping`.

**Conclusió:** és possible resoldre correctament un nom `.local` amb mDNS mentre falla DNS convencional d'Internet. Igualment, trobar trànsit mDNS no demostra que DHCP hagi funcionat.

> Les captures amb el prefix `extra-` es conserven a la carpeta com a material de diagnosi: inclouen ordres mal formades, sortides parcials o comprovacions de xarxa que no són necessàries per justificar les respostes principals. No s'han d'interpretar com a evidències d'una resolució correcta.

---

**Final del solucionari · RA02 Servei de noms de domini (DNS)**





---

**Navegació:** [← Diagnosi DNS](./02_Practica_Diagnosi_DNS_Unsolved.md) · [↑ Índex](../../README.md#ra02-practiques) · [Servidor BIND9 →](./04_DNS_Bind_Linux.md)

---

