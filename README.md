![Portada del mòdul MP 0227 Serveis en Xarxa](Imatges/00-portada-0227.png)

# MP 0227 Serveis en Xarxa

Aquest repositori recull els materials, guies i pràctiques del mòdul professional **MP 0227 Serveis en Xarxa** de 2n del cicle formatiu de Sistemes Microinformàtics i Xarxes (SMX).

Al llarg del mòdul configurarem i administrarem serveis de xarxa en entorns Linux: preparació de servidors, configuració de xarxa, accés remot, resolució de noms, serveis web, compartició de recursos i altres serveis necessaris en una infraestructura informàtica.

---

## 🎨 Novetats i millores recents

**Desembre 2026:**
- 🖥️ **Nova RA06 · Accés remot** — Guia teòrica i pràctiques de SSH i RDP
- ✨ **Imatges de portada uniformitzades** — Totes les 21 portades tenen dimensions estàndard de **1672×941 píxels** per a coherència visual
- 🔍 **Revisió d'integritat de materials** — Verificades totes les referències d'imatges dels documents
- 📋 **Metadades actualitzades** — Versió 2.2 amb millores d'estructura i consistència
- 🗂️ **Carpetes d'imatges unificades** — Cada carpeta d'imatges té el mateix nom que el seu document; s'han classificat les captures pendents a les guies de Zorin OS i a l'activitat de Kea

---

## 👥 Docents participants

| Rol | Nom | GitHub |
|-----|------|--------|
| **Formador i Creador del repositori** | Martí Zamora Merino | [@martizamoramerino](https://github.com/martizamoramerino) |
| **Copyright original de continguts** | Carlos Alonso García | [@carlesalonso](https://github.com/carlesalonso) |

---

## 📚 Estructura del repositori

El repositori organitza els continguts per **Resultats d'Aprenentatge (RA)**:

- **[RA01 · Servei DHCP](#ra01-dhcp)** — Configuració automàtica de xarxa amb DHCP
- **[RA02 · Servei DNS](#ra02-dns)** — Resolució de noms i gestió de zones DNS
- **[RA06 · Accés remot](#ra06-acces-remot)** — Administració remota en mode terminal i gràfic

Cada carpeta RA conté:
- **Fitxers MD principals** al nivell arrel: introducció, teoria i repàs
- **Carpeta `Practiques_i_Examen/`** — Pràctiques, activitats d'avaluació i solucionaris
- **Carpeta `Imatges/`** — Captures de pantalla, diagrames i recursos visuals **organitzats per MD**

---

<a id="ra01-dhcp"></a>
## 🎓 RA01 · Servei DHCP

Configuració automàtica de xarxa amb DHCP i el servidor Kea.

### Lliçons principals

| Portada | Lliçó | Descripció | Temps |
|---------|-------|-----------|-------|
| <img src="RA01/Imatges/01_Ubuntu_Server/00-ubuntu-server-24-04-portada.png" width="280" alt="Portada"/> | **[01 · Ubuntu Server 24.04 LTS](RA01/01_Ubuntu_Server.md)** | Prepara la VM servidora: instal·lació, configuració bàsica, SSH i xarxa amb Netplan. | 90 min |
| <img src="RA01/Imatges/02_Installacio_Zorin_OS/00-instalacio-zorin-os-portada.png" width="280" alt="Portada"/> | **[02 · Instal·lació de Zorin OS](RA01/02_Installacio_Zorin_OS.md)** | Prepara una VM independent amb Zorin OS Core com a client gràfic de les pràctiques. | 60 min |
| <img src="RA01/Imatges/03_Repas_TCP_IP_Guide_Activity/00-repas-xarxes-tcp-ip-portada.png" width="280" alt="Portada"/> | **[03 · Repàs de xarxes TCP/IP](RA01/03_Repas_TCP_IP_Guide_Activity.md)** | Repassa les capes, l'adreçament IP, el càlcul de subxarxes, l'encaminament, els ports i NAT. | 45 min |
| <img src="RA01/Imatges/04_Teoria_DHCP_Guide/00-servei-dhcp-portada.png" width="280" alt="Portada"/> | **[04 · Introducció al servei DHCP](RA01/04_Teoria_DHCP_Guide.md)** | Entén la configuració automàtica: DORA, concessions, pools, reserves, relay i diagnosi. | 60 min |
| <img src="RA01/Imatges/05_RA01_Guia_Repas/00-portada-guia-repas.png" width="280" alt="Portada"/> | **[05 · Guia de repàs RA01](RA01/05_RA01_Guia_Repas.md)** | Síntesi dels fonaments de TCP/IP i DHCP, amb repàs de comandes i procés de Kea. | 30 min |

### Pràctiques i exàmens

<a id="ra01-practiques"></a>

| Portada | Activitat | Descripció | Tipus |
|---------|-----------|-----------|-------|
| <img src="RA01/Imatges/Practiques_i_Examen/01_DHCP_Kea_Guia/00-configuracio-dhcp-kea-portada.png" width="280" alt="Portada"/> | **[Pràctiques › 01 · Configuració de DHCP amb Kea](RA01/Practiques_i_Examen/01_DHCP_Kea_Guia.md)** | Relaciona la teoria amb la configuració d'un servidor DHCPv4 a Ubuntu: interfícies, serveis, JSON, pools, opcions. | 📖 Guia |
| <img src="RA01/Imatges/Practiques_i_Examen/02_DHCP_Kea_Activitat/00-activitat-dhcp-kea-zorin-portada.png" width="280" alt="Portada"/> | **[Pràctiques › 02 · Activitat guiada de DHCP i Zorin](RA01/Practiques_i_Examen/02_DHCP_Kea_Activitat.md)** | Desplega Kea i comprova l'assignació des de Zorin. Captura i interpreta la negociació amb Wireshark. | 💻 Pràctica |
| <img src="RA01/Imatges/Practiques_i_Examen/03_DHCP_Repas_Unsolved/00-avaluacio-kea-dhcp-portada.png" width="280" alt="Portada"/> | **[Pràctiques › 03 · Activitat d'avaluació (enunciat)](RA01/Practiques_i_Examen/03_DHCP_Repas_Unsolved.md)** | Enunciat de l'activitat d'avaluació sobre DORA, configuració Kea, reserves i diagnosi. | 📋 Enunciat |
| <img src="RA01/Imatges/Practiques_i_Examen/04_DHCP_Repas_Solved/00-avaluacio-kea-dhcp-portada.png" width="280" alt="Portada"/> | **[Pràctiques › 04 · Solucions i model d'evidències](RA01/Practiques_i_Examen/04_DHCP_Repas_Solved.md)** | Guia resolta amb respostes tècniques, esquema Mermaid i suggeriments per a les evidències. | ✅ Solucionari |
| <img src="RA01/Imatges/Practiques_i_Examen/05_Control_DHCP_Solucionari/00-portada-solucionari-dhcp.png" width="280" alt="Portada"/> | **[Pràctiques › 05 · Control de DHCP (solucionari)](RA01/Practiques_i_Examen/05_Control_DHCP_Solucionari.md)** | Enunciats i respostes raonades del control sobre DHCP, DORA, Kea i diagnosi. | 📝 Control |
| <img src="RA01/Imatges/Practiques_i_Examen/06_Control_DHCP_Recuperacio_Solucionari/00-portada-solucionari-dhcp.png" width="280" alt="Portada"/> | **[Pràctiques › 06 · Control de recuperació (solucionari)](RA01/Practiques_i_Examen/06_Control_DHCP_Recuperacio_Solucionari.md)** | Enunciats i respostes del control de recuperació de DHCP i Kea. | 📝 Control |

---

<a id="ra02-dns"></a>
## 🎓 RA02 · Servei DNS

Resolució de noms i gestió de zones DNS.

### Lliçons principals

| Portada | Lliçó | Descripció | Temps |
|---------|-------|-----------|-------|
| <img src="RA02/Imatges/01_Serveis_De_Noms/00-portada-dns.png" width="280" alt="Portada"/> | **[01 · Serveis de noms: introducció al DNS](RA02/01_Serveis_De_Noms.md)** | Guia de DNS des de l'espai de noms i les consultes fins a la configuració del client, les zones i els registres. | 90 min |
| <img src="RA02/Imatges/02_Comandes_DNS/00-comandes-dns-portada.png" width="280" alt="Portada"/> | **[02 · Comandes bàsiques de diagnosi DNS](RA02/02_Comandes_DNS.md)** | Guia d'estudi de `dig`, `nslookup` i `host`, amb exemples i diagnosi. | 45 min |
| — | **[03 · Guia de repàs de DNS](RA02/03_Guia_de_Repas_DNS.md)** | Síntesi de les guies 01 i 02: conceptes, `dig`, `nslookup`, mDNS i autoavaluació per preparar el control de DNS. | Repàs |
| — | **[04 · Guia de repàs de BIND9](RA02/04_Guia_de_Repas_Bind9.md)** | Conceptes i comandes de BIND9, validació, diagnosi i planificació del temps per preparar un examen pràctic. | Repàs |

Les dues guies de repàs separen els continguts per etapa: la **03** cobreix teoria i diagnosi DNS fins al control; la **04** sintetitza el desplegament i la comprovació pràctica de BIND9.

### Pràctiques i exàmens

<a id="ra02-practiques"></a>

| Portada | Activitat | Descripció | Tipus |
|---------|-----------|-----------|-------|
| <img src="RA02/Imatges/Practiques_i_Examen/01_Practica_Diagnosi_DNS_Solved/00-portada-laboratori-dns.png" width="280" alt="Portada"/> | **[Pràctiques › 01 · Projecte de consultoria DNS (resolt a Zorin)](RA02/Practiques_i_Examen/01_Practica_Diagnosi_DNS_Solved.md)** | Execució real de l'auditoria DNS a Zorin OS: `dig`, `nslookup` interactiu i mDNS, amb captures, anàlisi i evidències. | 💻 Pràctica |
| <img src="RA02/Imatges/Practiques_i_Examen/02_Practica_Diagnosi_DNS_Unsolved/00-portada-laboratori-dns.png" width="280" alt="Portada"/> | **[Pràctiques › 02 · Projecte de consultoria DNS (enunciat)](RA02/Practiques_i_Examen/02_Practica_Diagnosi_DNS_Unsolved.md)** | Enunciat per a l'alumnat, sense respostes ni orientacions. Auditoria DNS amb eines CLI. | 💻 Pràctica |
| <img src="RA02/Imatges/Practiques_i_Examen/03_Control_01_DNS_Solucionari/00-portada-solucionari-dns.png" width="280" alt="Portada"/> | **[Pràctiques › 03 · Control de DNS (solucionari)](RA02/Practiques_i_Examen/03_Control_01_DNS_Solucionari.md)** | Enunciats i respostes raonades del control, amb criteris d'avaluació i observacions docents. | 📝 Control |
| <img src="RA02/Imatges/Practiques_i_Examen/04_DNS_Bind_Linux/00-portada-dns-bind.png" width="280" alt="Portada"/> | **[Pràctiques › 04 · Servidor Linux DNS amb BIND9](RA02/Practiques_i_Examen/04_DNS_Bind_Linux.md)** | Guia pràctica de BIND9: reenviadors, zones directa i inversa, secundària i comprovacions des d'un client. | 💻 Pràctica |

---

<a id="ra06-acces-remot"></a>
## 🎓 RA06 · Accés remot

Administració remota d'equips en mode terminal i en mode gràfic.

### Lliçons principals

| Portada | Lliçó | Descripció | Temps |
|---------|-------|-----------|-------|
| <img src="RA06/Imatges/01_Acces_Remot/00-portada-acces-remot.png" width="280" alt="Portada"/> | **[01 · Accés remot: terminal, escriptori i control](RA06/01_Acces_Remot.md)** | Telnet, SSH i túnels, RDP, VNC, PowerShell remot i accés segur des d'Internet. | 90 min |

### Pràctiques i exàmens

<a id="ra06-practiques"></a>

| Portada | Activitat | Descripció | Tipus |
|---------|-----------|-----------|-------|
| <img src="RA06/Imatges/Practiques_i_Examen/01_Practica_SSH/00-portada-practica-ssh.png" width="280" alt="Portada"/> | **[Pràctiques › 01 · Pràctica SSH](RA06/Practiques_i_Examen/01_Practica_SSH.md)** | Servidor SSH a Ubuntu, control d'accés, claus, túnel dinàmic amb Wireshark i OpenSSH a Windows 11. | 💻 Pràctica |
| <img src="RA06/Imatges/Practiques_i_Examen/02_Practica_RDP/00-portada-practica-rdp.png" width="280" alt="Portada"/> | **[Pràctiques › 02 · Pràctica RDP](RA06/Practiques_i_Examen/02_Practica_RDP.md)** | Escriptori remot entre Windows i Linux amb GNOME, en els dos sentits. | 💻 Pràctica |

---

## 🚀 Com seguir les guies

### **Fase 1: Preparació del laboratori** (2-3 hores)

Comença pels documents **01** i **02** de RA01 per disposar de les dues VM:

1. **[RA01/01_Ubuntu_Server.md](RA01/01_Ubuntu_Server.md)** — Servidor Ubuntu 24.04 LTS
2. **[RA01/02_Installacio_Zorin_OS.md](RA01/02_Installacio_Zorin_OS.md)** — Client Zorin OS

### **Fase 2: Aprendre DHCP (RA01)** (5-6 hores)

Segueix aquesta ruta d'aprenentatge:

1. Repassa xarxes amb **[RA01/03_Repas_TCP_IP_Guide_Activity.md](RA01/03_Repas_TCP_IP_Guide_Activity.md)**
2. Estudi teòric amb **[RA01/04_Teoria_DHCP_Guide.md](RA01/04_Teoria_DHCP_Guide.md)**
3. Configuració pas a pas: **[RA01/Practiques_i_Examen/01_DHCP_Kea_Guia.md](RA01/Practiques_i_Examen/01_DHCP_Kea_Guia.md)**
4. Pràctica guiada: **[RA01/Practiques_i_Examen/02_DHCP_Kea_Activitat.md](RA01/Practiques_i_Examen/02_DHCP_Kea_Activitat.md)**
5. Activitat d'avaluació: **[RA01/Practiques_i_Examen/03_DHCP_Repas_Unsolved.md](RA01/Practiques_i_Examen/03_DHCP_Repas_Unsolved.md)**
   - Revisa les solucions: **[RA01/Practiques_i_Examen/04_DHCP_Repas_Solved.md](RA01/Practiques_i_Examen/04_DHCP_Repas_Solved.md)**
6. Preparació d'examen: **[RA01/05_RA01_Guia_Repas.md](RA01/05_RA01_Guia_Repas.md)**
7. Control de DHCP: **[RA01/Practiques_i_Examen/05_Control_DHCP_Solucionari.md](RA01/Practiques_i_Examen/05_Control_DHCP_Solucionari.md)**

### **Fase 3: Aprendre DNS (RA02)** (4-5 hores)

Segueix aquesta ruta:

1. Estudi teòric: **[RA02/01_Serveis_De_Noms.md](RA02/01_Serveis_De_Noms.md)**
2. Referència de comandes: **[RA02/02_Comandes_DNS.md](RA02/02_Comandes_DNS.md)**
3. Repàs abans del control: **[RA02/03_Guia_de_Repas_DNS.md](RA02/03_Guia_de_Repas_DNS.md)**
4. Pràctica de consultoria: **[RA02/Practiques_i_Examen/02_Practica_Diagnosi_DNS_Unsolved.md](RA02/Practiques_i_Examen/02_Practica_Diagnosi_DNS_Unsolved.md)**
   - Resolució a Zorin: **[RA02/Practiques_i_Examen/01_Practica_Diagnosi_DNS_Solved.md](RA02/Practiques_i_Examen/01_Practica_Diagnosi_DNS_Solved.md)**
5. Control de DNS: **[RA02/Practiques_i_Examen/03_Control_01_DNS_Solucionari.md](RA02/Practiques_i_Examen/03_Control_01_DNS_Solucionari.md)**
6. Pràctica de servidor BIND9: **[RA02/Practiques_i_Examen/04_DNS_Bind_Linux.md](RA02/Practiques_i_Examen/04_DNS_Bind_Linux.md)**
7. Repàs per a l'examen pràctic: **[RA02/04_Guia_de_Repas_Bind9.md](RA02/04_Guia_de_Repas_Bind9.md)**

### **Fase 4: Aprendre accés remot (RA06)**

Segueix aquesta ruta:

1. Estudi teòric: **[RA06/01_Acces_Remot.md](RA06/01_Acces_Remot.md)**
2. Pràctica de terminal remot: **[RA06/Practiques_i_Examen/01_Practica_SSH.md](RA06/Practiques_i_Examen/01_Practica_SSH.md)**
3. Pràctica d'escriptori remot: **[RA06/Practiques_i_Examen/02_Practica_RDP.md](RA06/Practiques_i_Examen/02_Practica_RDP.md)**

---

## 📖 Per treballar amb les guies

### Estructura segons el tipus de document

Els documents comparteixen una navegació clara i una terminologia coherent, però l'estructura s'adapta a la seva finalitat:

- **Guies de teoria i consulta:** objectius, requisits, conceptes explicats amb exemples, comprovacions i fonts.
- **Activitats pràctiques:** context, objectius, requisits, passos numerats, evidències i lliurables; la rúbrica indica què s'avaluarà.
- **Enunciats i solucionaris:** l'enunciat queda separat de la resposta orientativa; els criteris i les observacions docents s'identifiquen explícitament.

Quan el document té una seqüència de treball, inclou una ruta i un índex. Les guies i els documents llargs mantenen la navegació a l'inici i al final.

### Com estudiar

1. **Primera vegada:** Segueix els apartats en ordre
2. **Revisió:** Consulta el "resultat esperat" de cada apartat
3. **Dubtes:** Consulta la secció "Consulta i ajuda" de cada lliçó
4. **Evidències:** Documenta "valor esperat" → "valor observat" → "conclusió"

---

## 🎯 Accés ràpid

Ves directament al catàleg de [RA01 · Servei DHCP](#ra01-dhcp), [RA02 · Servei DNS](#ra02-dns) o [RA06 · Accés remot](#ra06-acces-remot). Per seguir l'ordre recomanat, consulta [Com seguir les guies](#-com-seguir-les-guies).

---

## 📁 Organització de les imatges

Les imatges estan organitzades per document Markdown per facilitar-ne la localització. La portada general del mòdul és a la carpeta `Imatges/` de l'arrel:

```
Imatges/
└── 00-portada-0227.png          → Portada general del mòdul

RA01/Imatges/
├── 01_Ubuntu_Server/                       → 01_Ubuntu_Server.md
├── 02_Installacio_Zorin_OS/                → 02_Installacio_Zorin_OS.md
├── 03_Repas_TCP_IP_Guide_Activity/         → 03_Repas_TCP_IP_Guide_Activity.md
├── 04_Teoria_DHCP_Guide/                   → 04_Teoria_DHCP_Guide.md
├── 05_RA01_Guia_Repas/                     → 05_RA01_Guia_Repas.md
└── Practiques_i_Examen/
    ├── 01_DHCP_Kea_Guia/                   → 01_DHCP_Kea_Guia.md
    ├── 02_DHCP_Kea_Activitat/              → 02_DHCP_Kea_Activitat.md
    ├── 03_DHCP_Repas_Unsolved/             → 03_DHCP_Repas_Unsolved.md
    ├── 04_DHCP_Repas_Solved/               → 04_DHCP_Repas_Solved.md
    ├── 05_Control_DHCP_Solucionari/        → 05_Control_DHCP_Solucionari.md
    └── 06_Control_DHCP_Recuperacio_Solucionari/ → 06_Control_DHCP_Recuperacio_Solucionari.md

RA02/Imatges/
├── 01_Serveis_De_Noms/                     → 01_Serveis_De_Noms.md
├── 02_Comandes_DNS/                        → 02_Comandes_DNS.md
└── Practiques_i_Examen/
    ├── 01_Practica_Diagnosi_DNS_Solved/    → 01_Practica_Diagnosi_DNS_Solved.md
    ├── 02_Practica_Diagnosi_DNS_Unsolved/  → 02_Practica_Diagnosi_DNS_Unsolved.md
    ├── 03_Control_01_DNS_Solucionari/      → 03_Control_01_DNS_Solucionari.md
    └── 04_DNS_Bind_Linux/                  → 04_DNS_Bind_Linux.md

RA06/Imatges/
├── 01_Acces_Remot/                         → 01_Acces_Remot.md
└── Practiques_i_Examen/
    ├── 01_Practica_SSH/                    → 01_Practica_SSH.md
    └── 02_Practica_RDP/                    → 02_Practica_RDP.md
```

**Convenció:** cada carpeta d'imatges es diu exactament com el document Markdown que les utilitza, sense l'extensió `.md`. Els noms de fitxer fan servir minúscules, guions i cap espai ni caràcter especial (per exemple, `installacio` en lloc d'`instal·lació`), perquè els enllaços funcionin igual a Windows, Linux i GitHub. La portada de cada document comença per `00-`.

---

## 🔗 Sistema de navegació

Les guies i els documents llargs tenen navegació bidireccional a l'inici i al final:

- **Enllaç anterior** — torna al document precedent
- **Índex** — torna a l'apartat corresponent del README
- **Enllaç següent** — continua amb el document següent

Pots:
- Tornar al document anterior
- Pujar a l'índex principal (README)
- Anar al document següent

---

## 👨‍🏫 Informació docent

**Versió:** 2.2 — Imatges de portada uniformitzades (1672×941 px) i revisió de coherència
**Última actualització:** Desembre 2026
**Modalitat:** Presencial amb pràctiques al laboratori
**Requisits:** VirtualBox, Ubuntu Server 24.04 LTS, Zorin OS, Wireshark

### Verificació d'integritat de materials

- ✅ **21 imatges de portada** — totes amb dimensions uniformes de **1672×941 píxels**
  - 1 portada general (mòdul)
  - 5 portades de lliçons principals RA01
  - 6 portades de pràctiques RA01
  - 2 portades de lliçons principals RA02
  - 4 portades de pràctiques RA02
  - 1 portada de lliçó principal RA06
  - 2 portades de pràctiques RA06

- ✅ **Totes les referències d'imatges dels documents** — validades i existents
- ✅ **Estructura de carpetes** — coherent: una carpeta d'imatges per document, amb el mateix nom

---

## 📞 Suport i dubtes

Per a dubtes sobre:
- **Contingut:** Consulta la secció "Consulta i ajuda" de cada lliçó
- **Pràctica:** Revisa la secció "Errors freqüents"
- **Estructura:** Consulta aquest README o l'índex del document

---

**Bon estudi! 🎓**
