# MP 0227 Serveis en Xarxa

Aquest repositori recull els materials, guies i pràctiques del mòdul professional **MP 0227 Serveis en Xarxa** de 2n del cicle formatiu de Sistemes Microinformàtics i Xarxes (SMX).

Al llarg del mòdul configurarem i administrarem serveis de xarxa en entorns Linux: preparació de servidors, configuració de xarxa, accés remot, resolució de noms, serveis web, compartició de recursos i altres serveis necessaris en una infraestructura informàtica.

## Lliçons disponibles

Fes clic a la **imatge** quan n'hi hagi o al **títol** per obrir cada lliçó. Hi trobaràs les guies i activitats disponibles, ordenades segons la numeració dels fitxers. Els documents **00 A** i **00 B** preparen el servidor i el client del laboratori.

| Accés | Lliçó i continguts |
|---|---|
| [<img src="source/00_UbuntuServer_Images/00-ubuntu-server-24-04-portada.png" alt="Obre la lliçó 00 A: Ubuntu Server 24.04 LTS base per a Serveis en Xarxa" width="280">](00_A_UbuntuServer.md) | **[00 A · Ubuntu Server 24.04 LTS base per a Serveis en Xarxa](00_A_UbuntuServer.md)**<br><br>Prepara la màquina virtual que utilitzaràs com a servidor al laboratori: instal·lació, configuració bàsica, SSH i xarxa amb Netplan.<br><br>**5 fases · 15 apartats**<br>Inclou validació, instantània, connexió amb un client i exportació d'una OVA. |
| [<img src="source/00_Zorin_OS/00-instalacio-zorin-os-portada.png" alt="Obre la lliçó 00 B: Instal·lació de Zorin OS en una màquina virtual" width="280">](00_B_Installacio_Zorin_OS.md) | **[00 B · Instal·lació de Zorin OS en una màquina virtual](00_B_Installacio_Zorin_OS.md)**<br><br>Prepara una VM independent amb Zorin OS Core com a client gràfic de les pràctiques: descàrrega i verificació de la ISO, creació de la VM i instal·lació.<br><br>**5 fases · 12 apartats**<br>Inclou actualitzacions, identificació de la xarxa NAT i conservació d'una base reutilitzable. |
| [<img src="source/01_Repas_TCP_IP/00-repas-xarxes-tcp-ip-portada.png" alt="Obre la lliçó 01: Repàs de xarxes TCP/IP" width="280">](01_Repas_TCP_IP_Guide_Activity.md) | **[01 · Repàs de xarxes TCP/IP](01_Repas_TCP_IP_Guide_Activity.md)**<br><br>Repassa les capes, l'adreçament IP, el càlcul de subxarxes, l'encaminament, els ports i NAT.<br><br>**3 fases · 10 apartats**<br>Inclou 8 activitats, pràctica amb Packet Tracer, solucionari raonat i autoavaluació. |
| [<img src="source/02_Servei_DHCP/00-servei-dhcp-portada.png" alt="Obre la lliçó 02: Introducció al servei DHCP" width="280">](02_Teoria_DHCP_Guide.md) | **[02 · Introducció al servei DHCP](02_Teoria_DHCP_Guide.md)**<br><br>Entén la configuració automàtica de xarxa: DORA, concessions, pools, reserves, relay i diagnosi del client.<br><br>**4 fases · 12 apartats**<br>Inclou incidències i protecció, 9 activitats, solucionari raonat i autoavaluació. |
| [<img src="source/03_A_DHCP_Kea_Guide/00-configuracio-dhcp-kea-portada.png" alt="Obre la lliçó 03 A: Configuració de DHCP amb Kea a Ubuntu Server" width="280">](03_A_DHCP_Kea_Guia.md) | **[03 A · Configuració de DHCP amb Kea a Ubuntu Server](03_A_DHCP_Kea_Guia.md)**<br><br>Relaciona la teoria amb la configuració d'un servidor DHCPv4 a Ubuntu: interfícies, serveis, JSON, pools, opcions i temps de concessió.<br><br>**5 fases · 13 apartats**<br>Inclou validació del servei, comprovació del client, reserves, diagnosi i autoavaluació. |
| [<img src="source/03_B_DHCP_KeaActivitat/00-activitat-dhcp-kea-zorin-portada.png" alt="Obre la lliçó 03 B: Activitat guiada de DHCP amb Kea i Zorin" width="280">](03_B_DHCP_Kea_Activitat.md) | **[03 B · Activitat guiada de DHCP amb Kea i Zorin](03_B_DHCP_Kea_Activitat.md)**<br><br>Desplega Kea amb les teves adreces de laboratori i comprova l'assignació des de Zorin. Captura i interpreta la negociació amb Wireshark.<br><br>**6 fases · 14 apartats**<br>Inclou consulta de concessions, prova d'una reserva, persistència i lliurament d'evidències. |
| [<img src="source/04_DHCP_Repas/00-avaluacio-kea-dhcp-portada.png" alt="Obre l'activitat 04: avaluació de Kea DHCP" width="280">](04_DHCP_RepasUnsolved.md) | **04 · Activitat d'avaluació: desplegament, configuració i anàlisi de Kea DHCP**<br><br>[Enunciat per a l'alumnat](04_DHCP_RepasUnsolved.md) sobre DORA i tràfic DHCP, configuració JSON de Kea, reserves, diagnosi al servidor i als clients, i disseny d'un mapa conceptual.<br><br>[Guia resolta i model d'evidències](04_DHCP_Repas_Solved.md) amb respostes tècniques, marcadors per a captures pròpies, esquema Mermaid i prompt per al diagrama. El lliurament de l'activitat demana un PDF amb redacció pròpia, captures reals i el mapa conceptual integrat. |
| [<img src="source/05_RA01_Guia_Repas/00-portada-guia-repas.png" alt="Obre el Repàs 05" width="280">](05_RA01_Guia_Repas.md) | **[05 · RA01: Guia de repàs per a l'examen](05_RA01_Guia_Repas.md)**<br><br>Síntesi dels fonaments de TCP/IP i DHCP, amb un recordatori breu de les ordres Bash i del procés de comprovació de Kea. Inclou preguntes de repàs i prompts per generar imatges didàctiques. |
| [<img src="source/06_SolucionariExamen/00-portada-solucionari-dhcp.png" alt="Obre el solucionari 06: control de DHCP" width="280">](06_RA01_Control_DHCP_Solucionari.md) | **[06 · RA01: Solucionari del control de DHCP](06_RA01_Control_DHCP_Solucionari.md)**<br><br>Enunciats i respostes raonades del control sobre DHCP, DORA, Kea i diagnosi de connectivitat. |
| [<img src="source/07_ServeisDeNoms/00-portada-dns.png" alt="Obre la lliçó 07: Serveis de noms i DNS" width="280">](07_ServeisDeNoms.md) | **[07 · Serveis de noms: introducció al DNS](07_ServeisDeNoms.md)**<br><br>Guia de DNS des de l'espai de noms i les consultes fins a la configuració del client, les zones i els registres. També tracta DDNS, seguretat i DNSSEC, DoT/DoH/DoQ i mDNS.<br><br>**7 fases · 41 apartats**<br>Inclou activitats d'anàlisi i diagnosi, solucionari raonat, autoavaluació i fonts tècniques. |
| [<img src="source/08_Consultoria_DNS/00-portada-laboratori-dns.png" alt="Obre l'enunciat 08: Projecte de consultoria DNS" width="280">](08_Practica_Diagnosi_DNS_Unsolved.md) | **[08 · Projecte de consultoria DNS](08_Practica_Diagnosi_DNS_Unsolved.md)**<br><br>Enunciat per a l'alumnat, sense respostes ni orientacions de solució. |

## Com seguir les guies

Comença per les guies **00 A** i **00 B** per disposar de les dues VM. Repassa TCP/IP i la teoria DHCP amb els documents **01** i **02**; després utilitza la guia **03 A** com a suport per resoldre l'activitat pràctica **03 B**. L'activitat d'avaluació **04** recull els continguts de DHCP i Kea en un enunciat independent, amb lliurament en PDF; la seva [guia resolta](04_DHCP_Repas_Solved.md) serveix de suport per estudiar i preparar les evidències. La guia **05** sintetitza els continguts principals per preparar l'examen de la RA01, i el document **06** recull els enunciats i les respostes proposades del control de DHCP.

La guia **07** amplia el recorregut amb DNS: comença per l'espai de noms i les consultes, continua amb la configuració del client i l'administració de zones i registres, i acaba amb seguretat, transports xifrats i resolució local.

L'activitat **08** aplica aquests conceptes a una auditoria amb eines CLI i resolució mDNS. La versió enllaçada a l'índex és l'enunciat per a l'alumnat.

Per treballar amb les guies:

1. **Ruta o itinerari de treball i índex:** localitza les fases i accedeix directament a cada apartat.
2. **Preparació:** revisa els objectius, les convencions i els requisits que s'hi indiquen.
3. **Treball per fases:** segueix els apartats i comprova l'objectiu i el resultat esperat de cadascun.
4. **Consulta i ajuda:** recupera les fonts i, quan n'hi hagi, els procediments de diagnosi i els errors freqüents.

En les activitats pràctiques, documenta el **valor esperat**, el **valor observat** i la **conclusió**. Consulta els solucionaris després d'haver intentat resoldre els exercicis.

Aquest índex s'ampliarà a mesura que s'incorporin noves lliçons.
