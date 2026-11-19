<!-- IMATGE 00 — PROMPT: Crea una portada horitzontal original per al solucionari del control de DNS de 2n SMX. Inclou el títol «10 · Solucionari del control de DNS» i el subtítol «MP 0227 · Serveis de xarxa · RA2». Mostra una composició didàctica amb un ordinador, una consulta DNS representada com a flux entre client, resolutor i servidor, i petits símbols de registres A, MX i SOA. Utilitza una paleta blau fosc i cian coherent amb les portades del repositori, tipografia gran i llegible i disseny net. Textos en català, sense inventar resultats de consultes ni imitar captures reals. Desa-la com a source/10_SolucionariExamen_DNS/00-portada-solucionari-dns.png. -->
![Portada: solucionari del control de DNS](../../../../../Imatges/Practiques_i_Examen/02_Control_DNS/Practiques_i_Examen/02_Control_DNS/00-portada-solucionari-dns.png)

---


**Navegació:** [← Diagnosi DNS](./01_Practica_Diagnosi_DNS_Unsolved.md) · [↑ Índex](../../README.md#pràctiques-i-examen) · 
# RA02 · Solucionari del control de DNS

> **MP 0227 · Serveis de xarxa · 2n SMX · RA2**

Aquest document recull els **enunciats i les respostes raonades** del control **RA2 – Servei de noms de domini**, corresponent al mòdul **M0227 – Serveis de xarxa**, de 2n del CFGM d'SMX.

El solucionari segueix l'ordre del document [EX02_RA2_ServeisDeNoms.pdf](./Imatges/EX02_RA2_ServeisDeNoms.pdf) i diferencia les **respostes conceptuals**, les **comandes de diagnosi** i les **evidències que s'han d'obtenir realment** durant la pràctica. Les consultes a dominis públics poden retornar valors diferents segons el moment, el servidor consultat o la configuració de xarxa. Per aquest motiu, no es presenten resultats variables com si fossin valors fixos de l'examen.

> **Nota per al docent:** el qüestionari conté algunes ambigüitats i una errada de maquetació que poden afectar-ne la correcció, especialment a les preguntes **3, 4 i 15**. Es documenten al final per evitar penalitzacions injustes. En el PDF, les ponderacions de les parts **20 % + 10 % + 10 %** només sumen el **40 %**; cal concretar el pes real de la part pràctica abans de calcular la nota global.

## Índex

- [Part 1. Qüestionari teòric](#part-1)
- [Part 2. Casos teòrics](#part-2)
- [Part 3. Control pràctic](#part-3)
- [Observacions docents per a la correcció](#observacions-docents)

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

## Part 2. Casos teòrics (10 % de la nota)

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

## Part 3. Control pràctic: auditoria i resolució de noms DNS (al PDF figura com a 10 %)

### Context de l'activitat

Sou tècnics júnior de **NetMaresme Logistics S.A.** i treballeu des d'un equip **Zorin OS** per revisar dominis, servidors autoritatius, registres, resolució inversa, consultes interactives i mDNS.

#### Criteris per interpretar les evidències

- La comanda i el **tipus de registre** consultat han de ser coherents amb la pregunta.
- Les IP, els servidors NS i els valors SOA de dominis públics **no s'han de memoritzar com a valors invariants**: es corregeixen a partir de les sortides reals documentades per l'alumne.
- Un `timeout`, `SERVFAIL`, un error de xarxa o una prova mDNS fallida **no equivalen automàticament** a haver executat malament l'activitat. Cal comprovar la causa i valorar el procés seguit.
- `dig` s'utilitza habitualment per a consultes no interactives; **`nslookup`** és l'eina indicada quan l'exercici exigeix un **prompt interactiu**.

### Bloc A. Resolució de dominis i servidors autoritatius

**Objectiu:** comprovar la resolució d'un domini i distingir un resolutor d'un servidor DNS autoritatiu.

#### A.1. Consulta bàsica: `gencat.cat`

##### Enunciat

Executeu una consulta per obtenir l'IPv4 de `gencat.cat`. Anoteu la comanda, una IP retornada i el servidor DNS que ha respost.

##### Resposta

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

![Consulta A de gencat.cat amb dig](../../../../../Imatges/Practiques_i_Examen/02_Control_DNS/Practiques_i_Examen/02_Control_DNS/01-a-dig-gencat.png)

![Consulta A de gencat.cat amb nslookup](../../../../../Imatges/Practiques_i_Examen/02_Control_DNS/Practiques_i_Examen/02_Control_DNS/02-a-nslookup-gencat.png)

#### A.2. Identificació de servidors: `escolapia.cat`

##### Enunciat

Consulteu els registres `NS` de `escolapia.cat` i anoteu almenys un servidor de noms retornat.

##### Resposta

```bash
dig escolapia.cat NS
```

O bé:

```bash
nslookup -type=NS escolapia.cat
```

A la secció de resposta cal identificar els registres `NS` disponibles. Aquests registres indiquen els **servidors de noms publicats per a la zona**. El nom concret dels servidors que apareixen en una consulta real s'ha de documentar; **no es fixa cap valor com a resposta universal**.

En les captures d'aquesta prova apareixen `dns1.nominalia.com.` i `dns2.nominalia.com.`.

![Consulta NS d'escolapia.cat amb dig](../../../../../Imatges/Practiques_i_Examen/02_Control_DNS/Practiques_i_Examen/02_Control_DNS/03-a-dig-escolapia-ns.png)

![Consulta NS d'escolapia.cat amb nslookup](../../../../../Imatges/Practiques_i_Examen/02_Control_DNS/Practiques_i_Examen/02_Control_DNS/04-a-nslookup-escolapia-ns.png)

#### A.3. Autoritat de la resposta i flag `aa`

##### Enunciat

Amb `dig`, consulteu el registre `SOA` de `escolapia.cat` directament a un dels servidors autoritatius identificats. Comproveu el flag `aa` i compareu-lo amb una consulta a un resolutor públic.

##### Resposta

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

![Resposta SOA d'escolapia.cat obtinguda del resolutor local](../../../../../Imatges/Practiques_i_Examen/02_Control_DNS/Practiques_i_Examen/02_Control_DNS/05-a-soa-resolutor-local.png)

> **Nota sobre les captures de diagnosi:** dues proves inicials no són consultes vàlides al servidor indicat: en una s'ha omès `@` davant de `8.8.8.8` i en una altra s'ha escrit el nom de l'equip com a primer argument. Per això, no s'utilitzen com a evidència d'una resposta autoritativa. La sintaxi correcta és `dig @8.8.8.8 escolapia.cat SOA` o `dig @dns1.nominalia.com escolapia.cat SOA`.

### Bloc B. Informació de zona i resolució inversa

**Objectiu:** interpretar el SOA i fer una consulta d'IP a nom.

#### B.1. Consultes sobre `upc.edu` i `8.8.8.8`

##### Enunciat

Feu una consulta del registre `SOA` de `upc.edu` i una resolució inversa (`PTR`) de la IP `8.8.8.8`.

##### Resposta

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

![Consulta SOA de upc.edu](../../../../../Imatges/Practiques_i_Examen/02_Control_DNS/Practiques_i_Examen/02_Control_DNS/06-b-soa-upc.png)

![Consulta PTR de 8.8.8.8 amb dig](../../../../../Imatges/Practiques_i_Examen/02_Control_DNS/Practiques_i_Examen/02_Control_DNS/07-b-ptr-dig-8-8-8-8.png)

![Consulta PTR de 8.8.8.8 amb host](../../../../../Imatges/Practiques_i_Examen/02_Control_DNS/Practiques_i_Examen/02_Control_DNS/08-b-ptr-host-8-8-8-8.png)

#### B.2. Interpretació del SOA i del PTR

##### Enunciat

Identifiqueu el servidor principal indicat al SOA, el número de sèrie (*serial*), el temps de refresc (*refresh*) i el nom retornat a la consulta inversa.

##### Resposta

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

#### B.3. Per què s'utilitzen `serial`, `refresh` i `in-addr.arpa`?

##### Enunciat

Expliqueu breument per què un servidor DNS secundari necessita `serial` i `refresh`, i per què els octets d'una IPv4 s'escriuen en ordre invers en una consulta sota `in-addr.arpa`.

##### Resposta

- **`serial`**: identifica la versió de la zona. Quan el primari actualitza les dades i incrementa el serial, el secundari pot detectar que necessita actualitzar la seva còpia.
- **`refresh`**: estableix l'interval de comprovació periòdica. El secundari consulta el SOA segons la configuració i, si detecta una versió nova, pot iniciar una transferència de zona autoritzada, completa (**AXFR**) o incremental (**IXFR**) quan estigui disponible. També hi pot haver notificacions de canvi.
- **`in-addr.arpa`**: estructura la resolució inversa IPv4 de manera jeràrquica. En una adreça com `8.8.8.8`, els octets es col·loquen en ordre invers dins del nom consultat, per exemple `8.8.8.8.in-addr.arpa.`; amb una IP de quatre octets diferents, com `192.168.50.20`, el nom seria `20.50.168.192.in-addr.arpa.`.

**Important:** crear un registre `A` no crea automàticament el seu registre `PTR`; la resolució inversa s'ha de gestionar per separat o mitjançant un mecanisme d'actualització que ho coordini.

### Bloc C. Consultes interactives amb `nslookup`

**Objectiu:** consultar registres MX i AAAA i seleccionar el servidor que rep la consulta.

#### C.1. Registres MX de `google.com`

##### Enunciat

Inicieu `nslookup` en mode interactiu, consulteu els registres MX de `google.com` i anoteu un servidor de correu amb el seu valor de preferència.

##### Resposta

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

![Consulta interactiva dels registres MX de google.com](../../../../../Imatges/Practiques_i_Examen/02_Control_DNS/Practiques_i_Examen/02_Control_DNS/09-c-nslookup-mx-google.png)

#### C.2. Canvi de servidor i consulta AAAA de `wikipedia.org`

##### Enunciat

Sense sortir de `nslookup`, canvieu el DNS consultat a `1.1.1.1`, seleccioneu el tipus AAAA, consulteu `wikipedia.org`, anoteu una IPv6 si n'hi ha i finalment sortiu amb `exit`.

##### Resposta

```text
> server 1.1.1.1
> set type=AAAA
> wikipedia.org
> exit
```

S'ha de buscar una resposta de tipus **AAAA**, amb una **adreça IPv6**. La IP pot variar segons el moment o la infraestructura consultada. Si no se'n retorna cap, cal consignar el resultat i distingir una resposta sense registres AAAA d'un error de connectivitat o de consulta.

En la captura, la consulta retorna `2a02:ec80:600:ed1a::1` després de canviar el servidor a `1.1.1.1`.

![Consultes interactives MX i AAAA amb nslookup](../../../../../Imatges/Practiques_i_Examen/02_Control_DNS/Practiques_i_Examen/02_Control_DNS/10-c-nslookup-mx-aaaa.png)

#### C.3. Diferència entre MX i AAAA i evidències

##### Enunciat

Expliqueu la diferència entre els registres MX i AAAA i què canvia quan es modifica el servidor dins de `nslookup`. Adjunteu una única captura del procés.

##### Resposta

- **MX**: relaciona un domini amb els noms dels servidors que reben correu electrònic i inclou les seves preferències.
- **AAAA**: relaciona un nom amb una **adreça IPv6**.
- **`server 1.1.1.1`**: fa que les consultes següents dins de la sessió de `nslookup` es dirigeixin al resolutor `1.1.1.1`. **No canvia** automàticament la configuració DNS global de Zorin OS.

La captura vàlida hauria de mostrar **comandes executades i respostes reals**. No ha de fabricar-se cap sortida: quan una consulta falla, la captura de l'error i l'anàlisi del problema són evidències útils.

### Bloc C del PDF (quart bloc). Resolució local amb mDNS

> **Observació de numeració:** l'examen titula aquest apartat «Bloc C» una segona vegada. En aquest solucionari es conserva la referència al PDF, però és el **quart bloc** de la Part 3.

**Objectiu:** provar resolució de noms `.local` dins d'un mateix enllaç local.

#### D.1. Identificació dels equips

##### Enunciat

Esbrineu el `hostname` de Zorin OS i el d'un segon equip de la mateixa xarxa i anoteu-los.

##### Resposta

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

![Hostname del client Zorin](../../../../../Imatges/Practiques_i_Examen/02_Control_DNS/Practiques_i_Examen/02_Control_DNS/11-d-hostname-zorin.png)

#### D.2. Prova de resolució `.local`

##### Enunciat

Proveu la resolució del nom del segon equip acabat en `.local`. Anoteu l'ordre, si s'ha pogut resoldre a una IP i quin resultat s'ha observat.

##### Resposta

Una prova possible és:

```bash
ping -c 3 nom-del-company.local
```

Cal substituir `nom-del-company` pel nom real. La prova ha de realitzar-se entre equips del **mateix enllaç local** i amb els mecanismes de mDNS adequats habilitats.

Si el nom es resol, a la sortida del `ping` habitualment es pot veure l'**adreça IP de destinació**. Tanmateix, **resoldre el nom no garanteix rebre respostes ICMP**: el ping pot fallar per un tallafoc tot i que el nom s'hagi resolt correctament.

En una prova posterior, `user1-VirtualBox.local` es resol a una adreça IPv6 d'enllaç local i rep respostes. Una comprovació prèvia des de Windows no va resoldre el nom; això documenta una fallada inicial, no una prova que mDNS no funcioni. A més, `-c` és una opció de `ping` de Linux, no de Windows.

![Comprovació de connectivitat entre equips per adreça IP](../../../../../Imatges/Practiques_i_Examen/02_Control_DNS/Practiques_i_Examen/02_Control_DNS/12-d-connectivitat-ip.png)

![Resolució i ping correctes del nom user1-VirtualBox.local](../../../../../Imatges/Practiques_i_Examen/02_Control_DNS/Practiques_i_Examen/02_Control_DNS/13-d-mdns-local-correcte.png)

#### D.3. Funcionament de mDNS i diferència amb `hosts`

##### Enunciat

Expliqueu quin protocol resol els noms `.local`, quin port UDP utilitza, la diferència amb `/etc/hosts` i què comprovaríeu si no funciona.

##### Resposta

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

<a id="observacions-docents"></a>

## Observacions docents per a la correcció

1. **Pregunta 3 del test:** la resposta prevista és `dig`, però `nslookup` també admet consultes no interactives. Si s'avalua com a pregunta d'opció única, convé valorar aquesta ambigüitat abans d'aplicar cap penalització.
2. **Pregunta 4 del test:** `AAA` no és un registre DNS estàndard; el `SOA` tampoc identifica directament una IP. No hi ha una única resposta indiscutible amb aquest enunciat i aquestes opcions. Es recomana **anul·lar-la o acceptar respostes justificades**.
3. **Pregunta 7 del test:** el fitxer `hosts`, la memòria cau i els DNS poden intervenir en ordres que depenen del sistema. No és exacte afirmar universalment que el fitxer `hosts` es carrega sempre a la memòria cau en iniciar sessió.
4. **Pregunta 11 del test:** on apareix `SVR`, el nom tècnic correcte del registre de servei és `SRV`. La resposta de la pregunta continua essent `MX`.
5. **Pregunta 15 del test:** les opcions impreses estan mal maquetades: hi ha un nom de PDF com a alternativa i la resposta prevista està dividida en dues opcions. **No s'ha de penalitzar** l'alumnat per no trobar una opció ben formada. És preferible anul·lar o compensar aquest ítem.
6. **Percentatges del PDF:** les parts figuren com a **20 % + 10 % + 10 % = 40 %**, de manera que **no hi ha un repartiment complet sobre el 100 %**. Cal especificar el pes de la Part 3 o el criteri de conversió de notes. No s'ha inventat cap ponderació en aquest solucionari.
7. **Part 3, quart bloc:** apareix una segona vegada amb el nom «Bloc C». Convindria canviar-lo a **Bloc D** en futures versions de l'examen.
8. **Resultats de consultes públiques:** cal corregir `gencat.cat`, `escolapia.cat`, `upc.edu`, `google.com` i `wikipedia.org` segons les **captures i les sortides realment obtingudes**. Una IP o un serial diferents no són necessàriament incorrectes si corresponen a una consulta vàlida.
9. **mDNS i entorn de xarxa:** una fallada tècnica del laboratori no hauria de suposar automàticament un zero si l'alumne ha executat les proves, ha identificat el problema i ha documentat les evidències disponibles.

## Criteri pedagògic general

En els exercicis pràctics no s'ha de valorar únicament que aparegui una resposta «correcta», sinó també si l'alumne **ha triat una ordre adequada, ha identificat la informació rellevant i ha justificat la conclusió**. Quan existeixen diverses causes possibles, cal premiar una diagnosi fonamentada en les observacions i no en hipòtesis sense comprovar.

---

**Final del solucionari · RA02 Servei de noms de domini (DNS)**





---

**Navegació:** [← Diagnosi DNS](./01_Practica_Diagnosi_DNS_Unsolved.md) · [↑ Índex](../../README.md#pràctiques-i-examen) · 

---
