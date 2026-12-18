![Portada: UD4.AA3 Protocol RDP](../Imatges/Practiques_i_Examen/02_Practica_RDP/00-portada-practica-rdp.png)

---

**Navegació:** [← Pràctica SSH](./01_Practica_SSH.md) · [↑ Índex](../../README.md#ra06-practiques)
# AA3 · Pràctica RDP: escriptori remot entre Windows i Linux

> **MP 0227 · Serveis de xarxa · 2n SMX · RA6**

En aquesta pràctica configuraràs un Windows i un Linux amb GNOME perquè acceptin connexions d'escriptori remot, i et connectaràs de l'un a l'altre en els dos sentits.

## Objectius

En acabar la pràctica, hauràs de poder:

1. Explicar què és RDP, quin port utilitza i quins riscos té.
2. Activar l'escriptori remot a Windows i autoritzar-hi un usuari.
3. Connectar-te a Windows des de Linux amb Remmina.
4. Activar l'escriptori remot a Zorin OS o Ubuntu Desktop.
5. Connectar-te a Linux des del client de Windows.
6. Diferenciar compartir l'escriptori i iniciar una sessió remota.

## Ruta de treball

| Bloc | Contingut | Resultat esperat |
|---|---|---|
| **[0. Preparació](#preparacio)** | Protocol, màquines i connectivitat. | Els dos equips es veuen. |
| **[1. Preparar Windows](#windows)** | Activació i usuaris. | Windows escolta al port 3389. |
| **[2. De Linux a Windows](#linux-windows)** | Remmina. | Escriptori de Windows obert des de Linux. |
| **[3. Preparar Linux](#linux)** | Zorin OS o Ubuntu Desktop. | Linux accepta connexions RDP. |
| **[4. De Windows a Linux](#windows-linux)** | Client de Windows. | Escriptori de Linux obert des de Windows. |
| **[5. Opcions dels clients](#opcions)** | Pantalla, recursos i perfils. | Connexió desada i ajustada. |
| **[6. Incidències](#incidencies)** | Símptomes i comprovacions. | Diagnostiques els errors habituals. |
| **[7. Lliurament](#lliurament)** · **[8. Rúbrica](#rubrica)** | Evidències i criteris. | Saps què has de lliurar i com s'avalua. |

---

<a id="preparacio"></a>

## Bloc 0. Preparació

### El protocol en breu

**RDP** (*Remote Desktop Protocol*) és el protocol d'escriptori remot de Microsoft. Es va presentar el 1998, basat en l'estàndard ITU T.128. Utilitza per defecte el port **3389/TCP**, i les versions actuals també poden fer servir UDP. La comunicació va xifrada i admet TLS.

Windows l'aprofita de dues maneres:

![Escriptori remot de Windows i serveis per a sessions simultànies](../Imatges/Practiques_i_Examen/02_Practica_RDP/01-connexions-remotes-windows.png)

| Opció | Característiques |
|---|---|
| **Escriptori remot** | Inicia sessió en un equip Windows. Només hi ha una sessió interactiva: l'usuari local deixa de veure l'escriptori. |
| **Serveis d'Escriptori remot** | Diverses sessions simultànies en un Windows Server. Requereix llicències. |

![Característiques bàsiques del protocol RDP](../Imatges/Practiques_i_Examen/02_Practica_RDP/02-protocol-rdp.png)

> [!IMPORTANT]
> RDP és un vector d'atac molt utilitzat pels ciberdelinqüents. Mantén els equips actualitzats i **no obris el port 3389 a Internet**.

### Màquines necessàries

| Màquina | Requisit |
|---|---|
| **Windows 11** | Edició **Pro, Enterprise o Education**. La Home no accepta connexions d'escriptori remot. |
| **Linux amb GNOME** | Zorin OS, com a la [guia d'instal·lació](../../RA01/02_Installacio_Zorin_OS.md), o Ubuntu Desktop. |

Fes una instantània de les dues màquines i connecta-les a la mateixa xarxa.

### Marcadors

| Marcador | Significat |
|---|---|
| `IP_WINDOWS` / `IP_LINUX` | Adreça IP de cada màquina. |
| `NOM_WINDOWS` / `NOM_LINUX` | Nom de cada equip. A les captures són `castor` i `zorin`. |
| `usuari_windows` | Usuari de Windows amb contrasenya. |
| `usuari_rdp` | Usuari configurat a l'escriptori remot de Linux. |

### Comprovació inicial

A Linux:

```bash
ip -br -4 addr
ping -c 3 IP_WINDOWS
```

A Windows:

```powershell
ipconfig
ping IP_LINUX
```

Windows pot bloquejar el `ping` amb el tallafoc encara que la xarxa funcioni. Si falla només en aquest sentit, continua i comprova el port 3389 al final del bloc 1.

> **[CAPTURA 1 — Connectivitat]** Mostra la IP de cada equip i les proves de connectivitat.

---

<a id="windows"></a>

## Bloc 1. Preparar Windows

Cal que el servei estigui habilitat, que l'usuari estigui autoritzat i que **tingui contrasenya**.

### 1.1 Activar l'escriptori remot

1. Obre **Configuración → Sistema → Escritorio remoto**. També hi pots arribar des de **Sistema → Información**.

![Accés a Escriptori remot des de la configuració de Windows](../Imatges/Practiques_i_Examen/02_Practica_RDP/03-windows-configuracio-sistema.png)

2. Activa l'opció **Escritorio remoto** i confirma-la.
3. Mantén marcada l'**autenticació a nivell de xarxa** (NLA): obliga a validar l'usuari abans d'obrir la sessió gràfica.
4. Anota el nom de l'equip i el port.

![Escriptori remot activat, amb el port i el nom de l'equip](../Imatges/Practiques_i_Examen/02_Practica_RDP/04-windows-activar-escriptori-remot.png)

Et podràs connectar amb el **nom** de l'equip, si es resol a la xarxa, o amb la seva **IP**.

### 1.2 Autoritzar els usuaris

Es pot donar el permís a usuaris concrets o a grups. Entra a **Usuarios de Escritorio remoto**:

![Opció per triar els usuaris d'Escriptori remot](../Imatges/Practiques_i_Examen/02_Practica_RDP/05-windows-usuaris-autoritzats.png)

Prem **Agregar**, escriu el nom de l'usuari, valida'l amb **Comprobar nombres** i accepta:

![Afegir un usuari autoritzat a Escriptori remot](../Imatges/Practiques_i_Examen/02_Practica_RDP/06-windows-afegir-usuari.png)

Els membres del grup d'administradors hi tenen accés encara que no surtin a la llista. Per comprovar bé el permís, utilitza un **usuari estàndard**.

### 1.3 Comprovar el port

A Windows:

```powershell
Get-NetTCPConnection -LocalPort 3389 -State Listen
```

Des de Linux:

```bash
nc -zv IP_WINDOWS 3389
```

> **[CAPTURA 2 — Windows preparat]** Mostra l'escriptori remot activat, l'usuari autoritzat i el port 3389 accessible des de Linux.

**Anàlisi requerida:** per què no és una bona pràctica utilitzar sempre el compte d'administrador per a les connexions remotes?

---

<a id="linux-windows"></a>

## Bloc 2. De Linux a Windows amb Remmina

Hi ha clients RDP per a Windows, macOS, Linux i Android. A Linux farem servir **Remmina**, que ja ve instal·lat en distribucions com Zorin OS i Ubuntu:

![Remmina al menú d'aplicacions de Zorin OS](../Imatges/Practiques_i_Examen/02_Practica_RDP/07-linux-client-remmina.png)

Si no hi és:

```bash
sudo apt install remmina remmina-plugin-rdp
```

> [!WARNING]
> Abans de connectar-te, desa la feina i tanca la sessió de Windows. Si hi ha un altre usuari treballant, la connexió l'afectarà.

1. Obre Remmina, tria **RDP** i escriu `IP_WINDOWS` o `NOM_WINDOWS.local`.
2. Revisa el certificat. És autosignat, per això Remmina demana confirmació: comprova que el nom correspon al teu equip i accepta'l.

![Avís de certificat de Remmina en connectar-se a Windows](../Imatges/Practiques_i_Examen/02_Practica_RDP/08-remmina-certificat.png)

3. Escriu l'usuari i la contrasenya. Deixa el domini buit si és un compte local.

![Credencials RDP a Remmina i escriptori remot de Windows](../Imatges/Practiques_i_Examen/02_Practica_RDP/09-remmina-credencials.png)

Per defecte, la sessió es mostra sense fons d'escriptori per optimitzar el rendiment.

Els noms acabats en `.local` es resolen amb **mDNS**, que vas estudiar a la [RA02](../../RA02/01_Serveis_De_Noms.md#s41). Si el nom falla però la IP funciona, el problema és de resolució i no de RDP.

> **[CAPTURA 3 — Linux a Windows]** Mostra l'avís del certificat i l'escriptori de Windows dins de Remmina, amb el resultat de `whoami` i `hostname` en un terminal de la sessió remota.

**Anàlisi requerida:** què passa a la pantalla local de Windows mentre la sessió remota està oberta?

Tanca la sessió remota abans de continuar.

---

<a id="linux"></a>

## Bloc 3. Preparar Linux

GNOME va adoptar RDP a la versió **42**, i per això ja no cal instal·lar [xrdp](https://www.xrdp.org/). Pots triar entre dues modalitats:

| Modalitat | Què fa | Quan convé |
|---|---|---|
| **Compartició d'escriptori** | Mostra i controla la sessió oberta, com TeamViewer. | Suport a un usuari. Cal que hi hagi una sessió iniciada. |
| **Inici de sessió remot** | Obre una sessió gràfica des de la xarxa. | Treballar-hi sense ningú davant de l'equip. |

Fes la pràctica amb la **compartició d'escriptori**. L'inici de sessió remot és una ampliació.

### 3.1 Zorin OS 18 i Ubuntu Desktop 24.04

1. Obre **Configuració → Sistema → Escriptori remot**.

![Opció d'escriptori remot a la configuració del sistema d'Ubuntu Desktop](../Imatges/Practiques_i_Examen/02_Practica_RDP/16-ubuntu-desktop-sistema.png)

2. A la pestanya **Compartició d'escriptori**, activa la compartició i el **control remot**.
3. Anota el nom de l'equip i el port.
4. Als detalls d'inici de sessió, defineix `usuari_rdp` i una contrasenya pròpia.

![Pestanyes de compartició d'escriptori i inici de sessió remot](../Imatges/Practiques_i_Examen/02_Practica_RDP/17-ubuntu-desktop-opcions.png)

La primera pestanya comparteix l'escriptori actual; la segona permet iniciar sessió gràfica remotament.

### 3.2 Zorin OS 17

En aquesta versió, l'opció és a **Configuració → Compartir**. Activa l'interruptor general i entra a **Escriptori remot**:

![Opció Compartir a la configuració de Zorin OS](../Imatges/Practiques_i_Examen/02_Practica_RDP/11-zorin-compartir.png)

Activa **Escriptori remot** i **Control remot**, deixa desmarcat el protocol VNC heretat i revisa l'usuari i la contrasenya:

![Opcions d'escriptori remot i autenticació a Zorin OS](../Imatges/Practiques_i_Examen/02_Practica_RDP/12-zorin-escriptori-remot.png)

> [!NOTE]
> Aquestes credencials són **pròpies de l'escriptori remot** i poden ser diferents de les del compte de Linux. La presentació original suggereix una contrasenya més senzilla si cal; fes-ho només al laboratori i no hi reutilitzis cap contrasenya real.

### 3.3 Comprovar el port

```bash
sudo ss -lntp | grep -E ':(3389|3390)\b'
```

Per defecte, la compartició d'escriptori utilitza el port 3389. A Ubuntu Desktop 24.04, si també actives l'inici de sessió remot, la compartició passa al 3390 i l'inici de sessió conserva el 3389; en aquest cas, indica el port a l'adreça del client, per exemple `IP_LINUX:3390`.

> **[CAPTURA 4 — Linux preparat]** Mostra la versió del sistema, l'escriptori remot activat i el port en escolta. Amaga la contrasenya.

---

<a id="windows-linux"></a>

## Bloc 4. De Windows a Linux

> [!IMPORTANT]
> Fes una connexió **després de l'altra, no totes dues alhora**. Comprova que has tancat la sessió del bloc 2.

1. Amb la sessió de Linux iniciada i desbloquejada, obre a Windows **Conexión a Escritorio remoto** o executa `mstsc`.

![Cerca de l'aplicació Connexió a Escriptori remot a Windows](../Imatges/Practiques_i_Examen/02_Practica_RDP/13-windows-client-escriptori-remot.png)

2. Escriu `IP_LINUX` o `NOM_LINUX.local` i prem **Conectar**.
3. Introdueix les credencials definides al bloc 3.

![Connexió des de Windows a Zorin amb les credencials](../Imatges/Practiques_i_Examen/02_Practica_RDP/14-windows-connexio-zorin.png)

4. Windows avisa que no pot comprovar la identitat de l'equip, perquè el certificat de GNOME és autosignat. Comprova que et connectes a la teva màquina i accepta.

![Avís de certificat i escriptori de Zorin obert des de Windows](../Imatges/Practiques_i_Examen/02_Practica_RDP/15-windows-avis-certificat.png)

> **[CAPTURA 5 — Windows a Linux]** Mostra l'avís del certificat i l'escriptori de Linux dins del client de Windows, amb el resultat de `hostname` en un terminal.

**Anàlisi requerida:** compara aquesta connexió amb la del bloc 2. En quina de les dues es comparteix la sessió oberta? Com ho has comprovat?

### Ampliació: inici de sessió remot

Activa la pestanya **Inici de sessió remot**, tanca la sessió local de Linux i torna a connectar-te al port corresponent. A Ubuntu Desktop 24.04, la compartició d'escriptori fa servir el 3390 i l'inici de sessió remot el 3389 si tots dos estan activats. Documenta les diferències respecte de la compartició d'escriptori.

---

<a id="opcions"></a>

## Bloc 5. Opcions dels clients

### Client de Windows

Amb **Mostrar opciones** pots ajustar la pantalla, els recursos locals i el rendiment, i desar la configuració en un fitxer `.rdp`:

![Opcions de pantalla, recursos locals i connexió del client de Windows](../Imatges/Practiques_i_Examen/02_Practica_RDP/18-opcions-client-windows.png)

### Remmina

A Linux també hi ha altres clients, com KRDC per a escriptoris KDE. Remmina permet ajustar la resolució, la profunditat de color o les carpetes compartides:

![Opcions d'un perfil de connexió de Remmina](../Imatges/Practiques_i_Examen/02_Practica_RDP/20-remmina-opcions.png)

També pots desar la connexió per no haver-la de configurar cada vegada:

![Perfil de connexió desat a Remmina](../Imatges/Practiques_i_Examen/02_Practica_RDP/21-remmina-desar-connexio.png)

**Tasca:** desa una connexió en cada client, canvia'n la resolució i comprova l'efecte. No hi desis la contrasenya.

> **[CAPTURA 6 — Perfils desats]** Mostra els perfils desats a Remmina i al client de Windows, amb els ajustos de resolució visibles i sense contrasenyes.

**Anàlisi requerida:** quin risc té compartir el porta-retalls o les unitats locals amb un equip remot que no controles?

---

<a id="incidencies"></a>

## Bloc 6. Incidències freqüents

| Símptoma | Què cal revisar |
|---|---|
| El nom no funciona però la IP sí | Resolució mDNS: els dos equips han de ser al mateix segment de xarxa. |
| No hi ha resposta al port 3389 | Escriptori remot activat, tallafoc i mode de xarxa de les VM. |
| Windows no ofereix l'opció | Comprova l'edició: Windows Home no pot rebre connexions. |
| Windows rebutja l'usuari | Que tingui contrasenya i sigui a la llista d'autoritzats. |
| Linux rebutja les credencials | Utilitza les de l'apartat d'escriptori remot, no necessàriament les del compte. |
| Linux no respon després de reiniciar | La compartició d'escriptori necessita una sessió iniciada i desbloquejada. Amb inici automàtic, l'anell de claus pot quedar bloquejat. |
| L'interruptor de Linux es desactiva sol | Reinicia la màquina i revisa `systemctl --user status gnome-remote-desktop`. |
| Pantalla negra en connectar-se | Tanca altres sessions del mateix usuari i torna-ho a provar. |
| La sessió va lenta | Redueix la resolució i la profunditat de color. |

---

<a id="lliurament"></a>

## Bloc 7. Memòria, evidències i lliurament

Prepara una memòria amb captures pròpies i llegibles que inclogui:

- [ ] Comprovació inicial de connectivitat entre Windows i Linux.
- [ ] Configuració de Windows per acceptar connexions i usuari autoritzat.
- [ ] Configuració de Linux per acceptar connexions.
- [ ] Connexió de Linux a Windows.
- [ ] Connexió de Windows a Linux, feta per separat.
- [ ] Perfils desats als dos clients.
- [ ] Respostes a totes les **anàlisis requerides**.
- [ ] Incidències trobades i com s'han resolt.
- [ ] Fonts consultades i declaració d'ús d'IA.

No mostris contrasenyes ni presentis les captures d'aquesta guia com a evidències pròpies. El format, el nom del fitxer i la plataforma de lliurament són els que indiqui el docent.

---

<a id="rubrica"></a>

## Bloc 8. Rúbrica d'avaluació

La pràctica s'avalua sobre **10 punts**.

| Criteri | Inicial | Bàsic | Assolit | Avançat |
|---|---|---|---|---|
| **1. Preparació i connectivitat (1 p.)** | No comprova la xarxa. **0 punts** | Proves incompletes. **0,25 punts** | Comprova els dos sentits. **0,5 punts** | A més, comprova els ports i interpreta els resultats. **1 punt** |
| **2. Configuració de Windows (2 p.)** | No l'activa. **0 punts** | L'activa sense gestionar els usuaris. **0,75 punts** | L'activa i autoritza un usuari. **1,5 punts** | A més, utilitza un usuari estàndard i justifica l'NLA. **2 punts** |
| **3. Connexió de Linux a Windows (2 p.)** | No s'hi connecta. **0 punts** | Connexió incompleta. **0,75 punts** | S'hi connecta i ho documenta. **1,5 punts** | A més, explica el certificat i l'efecte sobre la sessió local. **2 punts** |
| **4. Configuració de Linux (1,5 p.)** | No l'activa. **0 punts** | Configuració incompleta. **0,5 punts** | L'activa i defineix les credencials. **1 punt** | A més, diferencia les dues modalitats. **1,5 punts** |
| **5. Connexió de Windows a Linux (1,5 p.)** | No s'hi connecta. **0 punts** | Connexió incompleta. **0,5 punts** | S'hi connecta i ho documenta. **1 punt** | A més, compara els dos sentits amb proves. **1,5 punts** |
| **6. Opcions dels clients (1 p.)** | No les explora. **0 punts** | Desa un sol perfil. **0,25 punts** | Desa els dos perfils. **0,5 punts** | A més, justifica els ajustos i els riscos dels recursos compartits. **1 punt** |
| **7. Memòria, fonts i ús d'IA (1 p.)** | No la lliura. **0 punts** | Incompleta o poc llegible. **0,25 punts** | Ordenada, amb alguna mancança. **0,5 punts** | Completa, amb anàlisis, fonts i declaració d'IA. **1 punt** |
| **Total** |  |  |  | **10 punts** |

---

<a id="fonts"></a>

## Fonts i autoria

### Material docent de partida

Aquesta guia adapta i amplia la presentació **UD4.AA3. Protocol RDP**, Carlos Alonso Martínez, versió `v20250810`. El material original indica llicència **CC BY-NC-ND 4.0**; aquesta adaptació s'ha preparat amb autorització expressa de l'autor. Es manté la referència a l'autoria i al fitxer original `AA3.RDP.pptx`, que no s'inclou en aquest repositori. Les imatges són captures d'aquesta presentació.

### Per saber-ne més

Referències de la presentació original:

- Fernández, Y. (2022, 17 d'octubre). [*Escritorio remoto Windows 11: cómo activarlo para controlar tu PC desde otro dispositivo*](https://www.xataka.com/basics/escritorio-remoto-windows-11-como-activarlo-para-controlar-tu-pc-otro). Xataka.
- Admin. (2025, 12 de maig). [*How to Enable Remote Desktop in Ubuntu 24.04 & 24.10*](https://losst.pro/en/how-to-enable-remote-desktop-in-ubuntu-24-04-amp-24-10). Losst.

Documentació complementària:

- [Ubuntu Desktop: compartir l'escriptori remotament i consultar-ne els ports](https://ubuntu.com/os/docs/latest/how-to/graphical-interface/share-your-desktop-remotely/)
- [Ubuntu Desktop: compartir l'escriptori](https://help.ubuntu.com/stable/ubuntu-help/sharing-desktop.html)
- [GNOME: inici de sessió remot](https://help.gnome.org/gnome-help/remote-login.html)
- [Teoria d'accés remot del repositori](../01_Acces_Remot.md)

---

**Navegació:** [← Pràctica SSH](./01_Practica_SSH.md) · [↑ Índex](../../README.md#ra06-practiques)

---
