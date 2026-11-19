# MP 0227 Serveis en Xarxa

Aquest repositori recull els materials, guies i pràctiques del mòdul professional **MP 0227 Serveis en Xarxa** de 2n del cicle formatiu de Sistemes Microinformàtics i Xarxes (SMX).

Al llarg del mòdul configurarem i administrarem serveis de xarxa en entorns Linux: preparació de servidors, configuració de xarxa, accés remot, resolució de noms, serveis web, compartició de recursos i altres serveis necessaris en una infraestructura informàtica.

---

## 👥 Docents participants

| Rol | Nom | GitHub |
|-----|------|--------|
| **Montador del repositori** | Martí Zamora Merino | [@martizamoramerino](https://github.com/martizamoramerino) |
| **Copyright original de continguts** | Carlos Alonso García | [@carlesalonso](https://github.com/carlesalonso) |

---

## 📚 Estructura del repositori

El repositori organitza els continguts per **Resultats d'Aprenentatge (RA)**:

- **[RA01 · Servei DHCP](#ra01--servei-dhcp)** — Configuració automàtica de xarxa amb DHCP
- **[RA02 · Servei DNS](#ra02--servei-dns)** — Resolució de noms i gestió de zones DNS

Cada carpeta RA conté:
- **Fitxers MD principals** al nivell arrel: introducció, teoria i repàs
- **Carpeta `Practiques_i_Examen/`** — Pràctiques, activitats d'avaluació i solucionaris
- **Carpeta `Imatges/`** — Captures de pantalla, diagrames i recursos visuals **organitzats per MD**

---

## 🎓 RA01 · Servei DHCP

Configuració automàtica de xarxa amb DHCP i el servidor Kea.

### Lliçons principals

| Portada | Lliçó | Descripció | Temps |
|---------|-------|-----------|-------|
| <img src="RA01/Imatges/01_Ubuntu_Server/00-ubuntu-server-24-04-portada.png" width="280" alt="Portada"/> | **[01 · Ubuntu Server 24.04 LTS](RA01/01_Ubuntu_Server.md)** | Prepara la VM servidora: instal·lació, configuració bàsica, SSH i xarxa amb Netplan. | 90 min |
| <img src="RA01/Imatges/02_Installacio_Zorin_OS/00-instalacio-zorin-os-portada.png" width="280" alt="Portada"/> | **[02 · Installació de Zorin OS](RA01/02_Installacio_Zorin_OS.md)** | Prepara una VM independent amb Zorin OS Core com a client gràfic de les pràctiques. | 60 min |
| <img src="RA01/Imatges/03_Repas_TCP_IP/00-repas-xarxes-tcp-ip-portada.png" width="280" alt="Portada"/> | **[03 · Repàs de xarxes TCP/IP](RA01/03_Repas_TCP_IP_Guide_Activity.md)** | Repassa les capes, l'adreçament IP, el càlcul de subxarxes, l'encaminament, els ports i NAT. | 45 min |
| <img src="RA01/Imatges/04_Teoria_DHCP/00-servei-dhcp-portada.png" width="280" alt="Portada"/> | **[04 · Introducció al servei DHCP](RA01/04_Teoria_DHCP_Guide.md)** | Entén la configuració automàtica: DORA, concessions, pools, reserves, relay i diagnosi. | 60 min |
| <img src="RA01/Imatges/05_RA01_Guia_Repas/00-portada-guia-repas.png" width="280" alt="Portada"/> | **[05 · Guia de repàs RA01](RA01/05_RA01_Guia_Repas.md)** | Síntesi dels fonaments de TCP/IP i DHCP, amb repàs de comandes i procés de Kea. | 30 min |

### Pràctiques i Examen

| Portada | Activitat | Descripció | Tipus |
|---------|-----------|-----------|-------|
| <img src="RA01/Imatges/Practiques_i_Examen/01_DHCP_Kea_Guia/00-configuracio-dhcp-kea-portada.png" width="280" alt="Portada"/> | **[Practiques › 01 · Configuració de DHCP amb Kea](RA01/Practiques_i_Examen/01_DHCP_Kea_Guia.md)** | Relaciona la teoria amb la configuració d'un servidor DHCPv4 a Ubuntu: interfícies, serveis, JSON, pools, opcions. | 📖 Guia |
| <img src="RA01/Imatges/Practiques_i_Examen/02_DHCP_Kea_Activitat/00-activitat-dhcp-kea-zorin-portada.png" width="280" alt="Portada"/> | **[Practiques › 02 · Activitat guiada de DHCP i Zorin](RA01/Practiques_i_Examen/02_DHCP_Kea_Activitat.md)** | Desplega Kea i comprova l'assignació des de Zorin. Captura i interpreta la negociació amb Wireshark. | 💻 Pràctica |
| <img src="RA01/Imatges/Practiques_i_Examen/03_DHCP_Repas_Unsolved/00-avaluacio-kea-dhcp-portada.png" width="280" alt="Portada"/> | **[Practiques › 03 · Activitat d'avaluació (Enunciat)](RA01/Practiques_i_Examen/03_DHCP_Repas_Unsolved.md)** | Enunciat de l'activitat d'avaluació sobre DORA, configuració Kea, reserves i diagnosi. | 📋 Enunciat |
| <img src="RA01/Imatges/Practiques_i_Examen/04_DHCP_Repas_Solved/00-avaluacio-kea-dhcp-portada.png" width="280" alt="Portada"/> | **[Practiques › 04 · Solucions i model d'evidències](RA01/Practiques_i_Examen/04_DHCP_Repas_Solved.md)** | Guia resolta amb respostes tècniques, esquema Mermaid i sugerències per a evidències. | ✅ Solucionari |
| <img src="RA01/Imatges/Practiques_i_Examen/05_Control_DHCP_Solucionari/00-portada-solucionari-dhcp.png" width="280" alt="Portada"/> | **[Practiques › 05 · Control de DHCP (Solucionari)](RA01/Practiques_i_Examen/05_Control_DHCP_Solucionari.md)** | Enunciats i respostes raonades del control sobre DHCP, DORA, Kea i diagnosi. | 📝 Control |
| <img src="RA01/Imatges/Practiques_i_Examen/06_Control_DHCP_Recuperacio/00-portada-solucionari-dhcp.png" width="280" alt="Portada"/> | **[Practiques › 06 · Control de recuperació (Solucionari)](RA01/Practiques_i_Examen/06_Control_DHCP_Recuperacio_Solucionari.md)** | Enunciats i respostes del control de recuperació de DHCP i Kea. | 📝 Control |

---

## 🎓 RA02 · Servei DNS

Resolució de noms i gestió de zones DNS.

### Lliçons principals

| Portada | Lliçó | Descripció | Temps |
|---------|-------|-----------|-------|
| <img src="RA02/Imatges/01_ServeisDeNoms/00-portada-dns.png" width="280" alt="Portada"/> | **[01 · Serveis de noms: introducció al DNS](RA02/01_ServeisDeNoms.md)** | Guia de DNS des de l'espai de noms i les consultes fins a configuració del client, zones i registres. | 90 min |
| <img src="RA02/Imatges/02_Comandes_DNS/00-comandes-dns-portada.png" width="280" alt="Portada"/> | **[02 · Comandes bàsiques de diagnosi DNS](RA02/02_Comandes_DNS.md)** | Guia d'estudi de `dig`, `nslookup` i `host`, amb exemples i diagnosi. | 45 min |

### Pràctiques i Examen

| Portada | Activitat | Descripció | Tipus |
|---------|-----------|-----------|-------|
| <img src="RA02/Imatges/Practiques_i_Examen/01_Practica_Diagnosi_DNS/00-portada-laboratori-dns.png" width="280" alt="Portada"/> | **[Practiques › 01 · Projecte de consultoria DNS](RA02/Practiques_i_Examen/01_Practica_Diagnosi_DNS_Unsolved.md)** | Enunciat per a l'alumnat, sense respostes ni orientacions. Auditoria DNS amb eines CLI. | 💻 Pràctica |
| <img src="RA02/Imatges/Practiques_i_Examen/02_Control_DNS/00-portada-solucionari-dns.png" width="280" alt="Portada"/> | **[Practiques › 02 · Control de DNS (Solucionari)](RA02/Practiques_i_Examen/02_Control_01_DNS_Solucionari.md)** | Enunciats i respostes raonades del control, amb criteris d'avaluació i obsevacions docents. | 📝 Control |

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

1. Estudi teòric: **[RA02/01_ServeisDeNoms.md](RA02/01_ServeisDeNoms.md)**
2. Referència de comandes: **[RA02/02_Comandes_DNS.md](RA02/02_Comandes_DNS.md)**
3. Pràctica de consultoria: **[RA02/Practiques_i_Examen/01_Practica_Diagnosi_DNS_Unsolved.md](RA02/Practiques_i_Examen/01_Practica_Diagnosi_DNS_Unsolved.md)**
4. Control de DNS: **[RA02/Practiques_i_Examen/02_Control_01_DNS_Solucionari.md](RA02/Practiques_i_Examen/02_Control_01_DNS_Solucionari.md)**

---

## 📖 Per treballar amb les guies

### Estructura de cada lliçó

Cada document MD segueix aquesta estructura:

1. **Portada amb imatge** — Clickeable per navegar
2. **Navegació TOP** — [← Anterior] [↑ Índex] [Següent →]
3. **Ruta de treball i índex** — Localitza les fases i apartats
4. **Preparació** — Objectius, convencions i requisits
5. **Contingut estructurat per fases** — Segueix els apartats en ordre
6. **Consulta i ajuda** — Diagnosi, errors freqüents, fonts
7. **Navegació BOTTOM** — [← Anterior] [↑ Índex] [Següent →]

### Com estudiar

1. **Primera vegada:** Segueix els apartats en ordre
2. **Revisió:** Consulta el "resultat esperat" de cada apartat
3. **Dubtes:** Consulta la secció "Consulta i ajuda" de cada lliçó
4. **Evidències:** Documenta "valor esperat" → "valor observat" → "conclusió"

---

## 🎯 Navegació ràpida

### RA01 — Servei DHCP

**Contingut principal:**
- [01 · Ubuntu Server](RA01/01_Ubuntu_Server.md)
- [02 · Installació Zorin OS](RA01/02_Installacio_Zorin_OS.md)
- [03 · Repàs TCP/IP](RA01/03_Repas_TCP_IP_Guide_Activity.md)
- [04 · Teoria DHCP](RA01/04_Teoria_DHCP_Guide.md)
- [05 · Guia de Repàs RA01](RA01/05_RA01_Guia_Repas.md)

**Pràctiques i Examen:**
- [Practiques › 01 · Guia DHCP Kea](RA01/Practiques_i_Examen/01_DHCP_Kea_Guia.md)
- [Practiques › 02 · Activitat Kea](RA01/Practiques_i_Examen/02_DHCP_Kea_Activitat.md)
- [Practiques › 03 · Activitat Avaluació](RA01/Practiques_i_Examen/03_DHCP_Repas_Unsolved.md)
- [Practiques › 04 · Solucions](RA01/Practiques_i_Examen/04_DHCP_Repas_Solved.md)
- [Practiques › 05 · Control DHCP](RA01/Practiques_i_Examen/05_Control_DHCP_Solucionari.md)
- [Practiques › 06 · Control Recuperació](RA01/Practiques_i_Examen/06_Control_DHCP_Recuperacio_Solucionari.md)

### RA02 — Servei DNS

**Contingut principal:**
- [01 · Serveis de Noms DNS](RA02/01_ServeisDeNoms.md)
- [02 · Comandes DNS](RA02/02_Comandes_DNS.md)

**Pràctiques i Examen:**
- [Practiques › 01 · Pràctica Consultoria DNS](RA02/Practiques_i_Examen/01_Practica_Diagnosi_DNS_Unsolved.md)
- [Practiques › 02 · Control DNS](RA02/Practiques_i_Examen/02_Control_01_DNS_Solucionari.md)

---

## 📁 Organització de les imatges

Les imatges están organitzades per MD per facilitar la localització:

```
RA01/Imatges/
├── 01_Ubuntu_Server/           → Imatges per al MD 01
├── 02_Installacio_Zorin_OS/    → Imatges per al MD 02
├── 03_Repas_TCP_IP/            → Imatges per al MD 03
├── 04_Teoria_DHCP/             → Imatges per al MD 04
├── 05_RA01_Guia_Repas/         → Imatges per al MD 05
├── Practiques_i_Examen/        → Pràctiques i exàmens
│   ├── 01_DHCP_Kea_Guia/
│   ├── 02_DHCP_Kea_Activitat/
│   ├── 03_DHCP_Repas_Unsolved/
│   ├── 04_DHCP_Repas_Solved/
│   ├── 05_Control_DHCP_Solucionari/
│   └── 06_Control_DHCP_Recuperacio/
└── 00_CapturesPerClassificar/  → Captures per organitzar

RA02/Imatges/
├── 01_ServeisDeNoms/           → Imatges per al MD 01
├── 02_Comandes_DNS/            → Imatges per al MD 02
└── Practiques_i_Examen/        → Pràctiques i exàmens
    ├── 01_Practica_Diagnosi_DNS/
    └── 02_Control_DNS/
```

---

## 🔗 Sistema de navegació

Cada lliçó té navegació bidireccional:

- **Navegació TOP** — Al capdamunt del document
- **Navegació BOTTOM** — Al final del document
- **Format:** `[← Anterior] [↑ Índex] [Següent →]`

Pots:
- Tornar al document anterior
- Pujar a l'índex principal (README)
- Anar al document següent

---

## 👨‍🏫 Informació docent

**Versió:** 2.1 — Reorganització per RA amb navegació bidireccional i imatges per MD
**Última actualització:** Novembre 2026
**Modalitat:** Presencial amb pràctiques al laboratori
**Requisits:** VirtualBox, Ubuntu Server 24.04 LTS, Zorin OS, Wireshark

---

## 📞 Suport i dubtes

Per a dubtes sobre:
- **Contingut:** Consulta la secció "Consulta i ajuda" de cada lliçó
- **Pràctica:** Revisa la secció "Errors freqüents"
- **Estructura:** Consulta aquest README o l'índex del document

---

**Bon estudi! 🎓**
