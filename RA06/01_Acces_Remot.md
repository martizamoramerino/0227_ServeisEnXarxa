![Portada: UD4.AA1 Accés remot](./Imatges/01_Acces_Remot/00-portada-acces-remot.png)

---

**Navegació:** [← Guia de repàs de BIND9](../RA02/04_Guia_de_Repas_Bind9.md) · [↑ Índex](../README.md#ra06-acces-remot) · [Pràctica SSH →](./Practiques_i_Examen/01_Practica_SSH.md)
# AA1 · Accés remot: terminal, escriptori i control

> **MP 0227 · Serveis de xarxa · 2n SMX · RA6**

Guia d'estudi i consulta sobre els serveis d'accés remot, organitzada en cinc fases. Relaciona cada protocol amb el tipus de sessió que ofereix, el port que utilitza i les mesures de seguretat que necessita.

A les unitats anteriors hem aconseguit que un equip obtingui la seva configuració IP amb DHCP i que trobi altres equips pel nom amb DNS. Ara farem servir aquesta base per **administrar una màquina sense seure-hi al davant**.

## Itinerari de treball

| Fase | Continguts | En acabar podràs... |
|---|---|---|
| **[1. Connexió remota](#fase-1)** · 1–2 | Usos, mode terminal i mode gràfic, requisits d'accés. | Triar el tipus d'accés adequat a cada tasca. |
| **[2. Terminal remot](#fase-2)** · 3–9 | Telnet, SSH, versions, procés de connexió, túnels, servidors i clients. | Explicar per què SSH ha substituït Telnet i què protegeix. |
| **[3. Escriptori remot](#fase-3)** · 10–14 | RDP, xrdp, GNOME i Windows Server. | Diferenciar les opcions d'escriptori remot de Windows i Linux. |
| **[4. Control i gestió remota](#fase-4)** · 15–18 | Control remot, VNC, PowerShell remot i assistència de Windows. | Distingir iniciar una sessió pròpia de compartir la sessió oberta. |
| **[5. Accés des d'Internet](#fase-5)** · 19–21 | IP pública, DNAT, VPN i serveis amb servidor intermediari. | Justificar una solució d'accés extern i els seus riscos. |
| **[Consolidació](#consolidacio)** | Taula resum, activitats, solucionari i autoavaluació. | Aplicar els conceptes a casos reals. |
| **[Fonts i autoria](#fonts)** | Material de partida i documentació tècnica. | Ampliar els conceptes amb referències fiables. |

> [!TIP]
> Revisa l'**objectiu** i el **resultat esperat** de cada apartat i comprova si pots explicar-los amb un exemple propi abans de continuar.

## Índex

- **Preparació:** [Objectius](#objectius) · [Convencions](#convencions)
- **[Fase 1](#fase-1):** [1. Connexió remota](#s01) · [2. Accés des del client](#s02)
- **[Fase 2](#fase-2):** [3. Telnet](#s03) · [4. SSH](#s04) · [5. Versions](#s05) · [6. Connexió SSH](#s06) · [7. Túnels](#s07) · [8. Servidors](#s08) · [9. Clients](#s09)
- **[Fase 3](#fase-3):** [10. Escriptori remot](#s10) · [11. RDP a Windows](#s11) · [12. xrdp](#s12) · [13. GNOME i RDP](#s13) · [14. Windows Server](#s14)
- **[Fase 4](#fase-4):** [15. Accés i control](#s15) · [16. VNC](#s16) · [17. PowerShell remot](#s17) · [18. Assistència de Windows](#s18)
- **[Fase 5](#fase-5):** [19. Fer visible l'equip](#s19) · [20. Control via Internet](#s20) · [21. Eines](#s21)
- **Consolidació:** [Taula resum](#resum) · [Activitats](#activitats) · [Solucionari raonat](#solucionari) · [Autoavaluació](#autoavaluacio)

---

## Preparació

<a id="objectius"></a>

### Objectius i resultats esperats

En acabar hauràs de poder:

1. Diferenciar l'accés en mode terminal i en mode gràfic, i triar-ne un segons la tasca.
2. Explicar per què Telnet és insegur i què hi aporta SSH.
3. Descriure les etapes d'una connexió SSH i el significat de l'empremta del servidor.
4. Distingir els tres tipus de reenviament de ports de SSH.
5. Situar RDP, xrdp i VNC, amb els ports i els sistemes on s'utilitzen.
6. Diferenciar iniciar una sessió remota de controlar la sessió oberta d'una altra persona.
7. Proposar una manera segura d'accedir a un equip des d'Internet.

<a id="convencions"></a>

### Convencions de la guia

- Les imatges són captures de la presentació original de la unitat. Algunes mostren programes o versions antigues: serveixen per reconèixer el concepte, no com a referència del menú actual.
- `IP_SERVIDOR` i `usuari` són marcadors. Substitueix-los per les dades del teu laboratori.
- Els ports indicats són els que cada servei utilitza **per defecte**. Un administrador els pot canviar.

---

<a id="fase-1"></a>

## Fase 1. Connexió remota

<a id="s01"></a>

### 1. Per què ens connectem a distància?

> **Objectiu:** reconèixer els usos de l'accés remot i els seus dos grans modes.
>
> **Resultat esperat:** tries terminal o entorn gràfic i justifiques la decisió.

Sovint cal **iniciar sessió** en una màquina que no tenim al davant: per administrar-la i configurar-la, per executar-hi una aplicació o per resoldre una incidència. Un servidor acostuma a estar en un bastidor, sense pantalla ni teclat, o directament en un centre de dades d'un proveïdor.

| Mode | Què ofereix | Quan convé | Exemples |
|---|---|---|---|
| **Terminal** | Una línia d'ordres de l'equip remot. | Servidors, automatització i connexions lentes. | Telnet, SSH |
| **Gràfic** | L'entorn d'escriptori de l'equip remot. | Aplicacions amb finestres i usuaris no tècnics. | RDP, VNC |

El mode terminal envia text i consumeix molt poc ample de banda. El mode gràfic ha de transmetre els canvis de la pantalla, el teclat i el ratolí, i és molt més exigent amb la xarxa.

<a id="s02"></a>

### 2. Què cal perquè el client hi arribi?

> **Objectiu:** identificar les condicions de xarxa d'una connexió remota.
>
> **Resultat esperat:** expliques per què una connexió funciona a l'aula i falla des de casa.

L'equip de destinació ha de ser **accessible** des del client. Això es pot aconseguir amb **una** d'aquestes situacions:

- Els dos equips són a la mateixa xarxa local, o en xarxes que s'encaminen entre elles.
- L'equip remot té una adreça pública, com passa amb un VPS o una màquina al núvol.
- El router de la xarxa remota aplica **DNAT** (redirecció de ports) cap a l'equip intern.

A més de l'encaminament, han de coincidir tres condicions: el **servei** està actiu, el **tallafoc** permet el port i l'**usuari** està autoritzat.

> **Pregunta de control:** si el `ping` al servidor respon però la connexió SSH falla, quines d'aquestes condicions encara no has comprovat?

---

<a id="fase-2"></a>

## Fase 2. Terminal remot

<a id="s03"></a>

### 3. Protocol Telnet

> **Objectiu:** conèixer l'origen del terminal remot i la seva limitació principal.
>
> **Resultat esperat:** justifiques per què no s'ha d'utilitzar Telnet per administrar equips.

**Telnet** (*Telecommunication Network*) és un protocol client/servidor que permet connectar-se a un servidor i treballar-hi en un terminal. El servidor escolta al port **23/TCP**. Es defineix a l'RFC 854 i és un dels primers estàndards d'Internet (STD 8).

El problema és que **no xifra la connexió**. Tot viatja en text clar, inclosos l'usuari i la contrasenya: qualsevol persona que pugui capturar el trànsit els pot llegir.

Encara es troba en alguns routers, switches i equips antics, però s'ha anat substituint per SSH.

> [!WARNING]
> Si un equip de xarxa només admet Telnet, limita'n l'ús a una xarxa de gestió aïllada i planifica'n l'actualització.

<a id="s04"></a>

### 4. Protocol SSH

> **Objectiu:** identificar què protegeix SSH i què permet fer a més del terminal.
>
> **Resultat esperat:** enumeres els usos de SSH i els mètodes d'autenticació principals.

**SSH** (*Secure Shell*) és l'evolució segura de Telnet. Funciona amb el model client/servidor i utilitza el port **22/TCP**. L'arquitectura es descriu a l'RFC 4251 i la capa de transport, a l'RFC 4253.

SSH aporta tres garanties a la comunicació:

| Garantia | Què significa |
|---|---|
| **Confidencialitat** | El contingut viatja xifrat. |
| **Integritat** | Es detecta si algú modifica les dades pel camí. |
| **Autenticació** | El client comprova la identitat del servidor i el servidor, la de l'usuari. |

També ofereix altres funcions:

- Diversos mètodes d'autenticació: contrasenya, **parell de claus**, certificats o Kerberos.
- Reenviament d'aplicacions gràfiques **X11**.
- Còpia segura de fitxers amb `scp` i `sftp`.
- **Túnels** per protegir protocols que no xifren, com POP o FTP.

<a id="s05"></a>

### 5. Versions de SSH

> **Objectiu:** reconèixer quina versió s'ha d'utilitzar.
>
> **Resultat esperat:** expliques per què SSH-1 està descartat i què és SSH3.

| Versió | Situació |
|---|---|
| **SSH-1** | **Obsoleta.** Té vulnerabilitats que permeten inserir dades a la comunicació. No s'ha d'acceptar. |
| **SSH-2** | La versió en ús. És incompatible amb SSH-1. |
| **SSH3** | Proposta experimental que funciona sobre HTTP/3. No és un estàndard. |

Les versions actuals d'OpenSSH ja no inclouen SSH-1; el risc queda en equips antics.

> [!NOTE]
> El nom SSH3 pot fer pensar que és la successora oficial de SSH-2, però només s'ha publicat com a esborrany a l'IETF. El 2024 els autors el van rebatejar com *Remote terminal over HTTP/3 connections* i [l'esborrany consta com a caducat](https://datatracker.ietf.org/doc/draft-michel-remote-terminal-http3).

<a id="s06"></a>

### 6. Com s'estableix una connexió SSH

> **Objectiu:** ordenar les etapes de la connexió i entendre l'avís de la primera vegada.
>
> **Resultat esperat:** saps què has de comprovar abans de respondre `yes`.

| Pas | Què passa |
|---:|---|
| 1 | El client obre una connexió TCP al port 22 del servidor. |
| 2 | Tots dos negocien la versió, els algorismes i el mètode d'intercanvi de claus. |
| 3 | Fan l'intercanvi de claus i el servidor signa la negociació amb la seva **clau privada d'amfitrió**. Així demostra que controla la clau sense enviar-la. |
| 4 | El client comprova la clau pública del servidor. Si és la primera connexió, demana confirmació i la desa. |
| 5 | Tots dos deriven les **claus simètriques de sessió**, que només serveixen per a aquesta connexió. |
| 6 | L'usuari s'autentica dins del canal ja xifrat. |

Hi intervenen dos mecanismes diferents: la clau d'amfitrió **autentica el servidor** i l'intercanvi de claus acorda un secret compartit; a partir d'aquest secret es deriven claus **simètriques**, més ràpides, per xifrar i protegir la integritat de la sessió.

Les claus dels servidors coneguts es desen al fitxer `~/.ssh/known_hosts` del client.

> [!IMPORTANT]
> Si una connexió que ja funcionava avisa que **la clau del servidor ha canviat**, atura't. Pot ser que s'hagi reinstal·lat la màquina o que la IP ara sigui d'un altre equip, però també que algú s'estigui interposant. Comprova-ho abans d'esborrar la clau antiga.

<a id="s07"></a>

### 7. Túnels SSH

> **Objectiu:** entendre com SSH protegeix el trànsit d'altres aplicacions.
>
> **Resultat esperat:** tries entre reenviament local, remot i dinàmic.

Un **túnel SSH** és una tècnica per evitar que una connexió insegura pugui ser espiada: el trànsit s'envia dins de la connexió SSH fins al servidor, que el lliura al destí.

![Esquema d'un túnel SSH entre un client i el port 3306 d'un servidor](./Imatges/01_Acces_Remot/07-tunel-ssh.png)

A l'esquema, el client utilitza un port local `X`. El trànsit viatja xifrat pel port 22 i, en arribar al servidor, es lliura al port 3306 (MySQL). Qui escolti la xarxa només veu SSH.

| Tipus | Opció | Què fa | Exemple |
|---|---|---|---|
| **Local** | `-L` | Redirigeix un port del client cap a un destí accessible des del servidor. | `ssh -L 8306:localhost:3306 usuari@IP_SERVIDOR` |
| **Remot** | `-R` | Redirigeix un port del servidor cap a un destí accessible des del client. | `ssh -R 8080:localhost:80 usuari@IP_SERVIDOR` |
| **Dinàmic** | `-D` | Crea un **proxy SOCKS** al client per a les aplicacions que l'admetin. | `ssh -D 9876 usuari@IP_SERVIDOR` |

En l'exemple local, `localhost` és el **servidor SSH**, perquè el destí s'interpreta des d'allà.

> [!WARNING]
> El túnel xifra només el tram **entre el client i el servidor SSH**. A partir d'allà, el trànsit continua amb la protecció que tingui el protocol original. Els túnels també poden esquivar proxys i tallafocs: utilitza'ls només en xarxes on tinguis autorització.

<a id="s08"></a>

### 8. Servidors SSH

> **Objectiu:** identificar el programari que accepta connexions SSH.
>
> **Resultat esperat:** saps quin servidor trobaràs a Ubuntu i a Windows.

| Servidor | Característiques |
|---|---|
| **OpenSSH** | Codi obert i multiplataforma: Linux, Windows, BSD i macOS. És el que farem servir. |
| **Apache MINA SSHD** | Biblioteca multiplataforma basada en Java. |
| **freeSSHd** | Servidor per a Windows. |
| **WinSSHD** | Servidor per a Windows, conegut actualment com a Bitvise SSH Server. |

<a id="s09"></a>

### 9. Clients SSH

> **Objectiu:** conèixer les eines per connectar-se des de cada sistema.
>
> **Resultat esperat:** pots iniciar una connexió des de Linux i des de Windows.

Linux, BSD i macOS incorporen un client SSH al terminal. Windows també en disposa des de Windows 10, i es pot utilitzar des de PowerShell. L'ordre és la mateixa en tots els casos:

```bash
ssh usuari@IP_SERVIDOR
```

A Windows també hi ha clients gràfics: **PuTTY**, molt popular i versàtil, i **WinSCP**, orientat a la còpia segura de fitxers.

![Finestres de configuració dels clients PuTTY i WinSCP](./Imatges/01_Acces_Remot/10-clients-ssh.png)

---

<a id="fase-3"></a>

## Fase 3. Escriptori remot

<a id="s10"></a>

### 10. Serveis d'escriptori remot

> **Objectiu:** relacionar l'entorn gràfic amb les necessitats de xarxa.
>
> **Resultat esperat:** proposes ajustos quan una sessió gràfica va lenta.

Amb l'aparició dels entorns gràfics va sorgir la necessitat de treballar a distància amb l'escriptori complet. El cost és que **els requeriments d'ample de banda són molt superiors als del terminal**.

Recomanacions:

- Treballa amb una resolució i una profunditat de color raonables.
- Desactiva el fons de pantalla i les animacions si la connexió és lenta.
- Assegura una connexió estable: la latència i els talls es noten molt més que en un terminal.

<a id="s11"></a>

### 11. Escriptori remot de Windows (RDP)

> **Objectiu:** conèixer el protocol natiu de Windows i els seus requisits.
>
> **Resultat esperat:** enumeres què cal per acceptar una connexió RDP.

**RDP** (*Remote Desktop Protocol*) és el protocol d'escriptori remot de Microsoft. Utilitza per defecte el port **3389/TCP** i, en les versions actuals, també pot fer servir 3389/UDP per millorar el rendiment.

![Client de connexió a Escriptori remot de Windows](./Imatges/01_Acces_Remot/13-escriptori-remot-windows-rdp.png)

Cal tenir en compte:

- Els Windows d'escriptori permeten **una sola sessió interactiva**. En entrar-hi per RDP, la pantalla local queda bloquejada o la sessió de l'altra persona es desconnecta.
- Els usuaris remots necessiten **permís** i han de tenir **contrasenya**.
- Les edicions **Home** tenen el client, però no poden actuar com a equip de destinació.

<a id="s12"></a>

### 12. xrdp

> **Objectiu:** saber com s'ofereix RDP des d'un sistema que no és Windows.
>
> **Resultat esperat:** expliques la funció de xrdp i amb quins clients s'hi accedeix.

**xrdp** és una implementació lliure del servidor RDP per a sistemes com Linux. Permet connectar-s'hi des de Windows, amb el client habitual d'escriptori remot, o des de Linux, amb clients com Remmina.

![Connexió amb el client de Windows a un servidor xrdp](./Imatges/01_Acces_Remot/12-xrdp.png)

> [!NOTE]
> La diapositiva original porta el títol «XDRP»; el nom correcte del projecte és **xrdp**.

<a id="s13"></a>

### 13. GNOME i RDP

> **Objectiu:** reconèixer el suport RDP integrat en els escriptoris Linux actuals.
>
> **Resultat esperat:** saps quan no cal instal·lar xrdp.

Des de la versió **42**, GNOME incorpora RDP per a les connexions remotes. Això permet entrar a un Linux d'escriptori des de Windows amb el client natiu, o des d'un altre Linux amb Remmina, **sense instal·lar xrdp**.

![Opcions d'escriptori remot i inici de sessió remot a la configuració de GNOME](./Imatges/01_Acces_Remot/14-gnome-i-rdp.png)

Les versions recents distingeixen dues opcions:

- **Compartició d'escriptori** (*Desktop Sharing*): mostra la sessió que ja està oberta.
- **Inici de sessió remot** (*Remote Login*): obre una sessió gràfica nova des de la xarxa.

<a id="s14"></a>

### 14. Serveis d'escriptori remot de Windows Server

> **Objectiu:** diferenciar l'escriptori remot d'un client del d'un servidor.
>
> **Resultat esperat:** expliques quan una empresa necessita aquest rol i què implica.

Windows Server incorpora la funció de **Serveis d'Escriptori remot** (l'antic *Terminal Server*), que permet que diversos usuaris treballin **simultàniament** al mateix servidor. Requereix llicències **per usuari o per dispositiu**.

| Forma d'accés | Què veu l'usuari |
|---|---|
| **Escriptori** | Un escriptori complet. |
| **Aplicacions** (RemoteApp) | Només la finestra de l'aplicació publicada. |
| **Web** | Un portal des del qual obre els recursos publicats. |

---

<a id="fase-4"></a>

## Fase 4. Control i gestió remota

<a id="s15"></a>

### 15. Accés remot i control remot

> **Objectiu:** separar dos conceptes que sovint es confonen.
>
> **Resultat esperat:** classifiques una eina segons si obre una sessió o en comparteix una.

| | Accés remot | Control remot |
|---|---|---|
| **Què fa** | **Inicia** una sessió pròpia, en terminal o gràfica. | **Comparteix** la sessió que ja està oberta. |
| **Qui veu la pantalla** | Només qui s'hi connecta. | Les dues persones alhora. |
| **Ús típic** | Administració de servidors i teletreball. | Suport tècnic i resolució d'incidències. |
| **Exemples** | SSH, RDP | VNC, TeamViewer, AnyDesk |

<a id="s16"></a>

### 16. VNC

> **Objectiu:** conèixer el sistema de control remot multiplataforma més estès.
>
> **Resultat esperat:** expliques a quina sessió es connecta VNC i amb quin protocol.

**VNC** (*Virtual Network Computing*) va néixer al laboratori de recerca d'Olivetti i utilitza el protocol **RFB** (*Remote Framebuffer*), descrit a l'RFC 6143. El port habitual és el **5900/TCP**.

- Necessita una aplicació **servidor** a l'equip controlat i una de **client** a l'equip que controla.
- Habitualment es connecta a la **sessió activa** de l'usuari.
- És multiplataforma, amb versions gratuïtes i de pagament: RealVNC, UltraVNC, TightVNC i altres.
- [Veyon](https://veyon.io/), una eina de gestió d'aules, també s'hi basa.

![Exemples de visors i servidors VNC en diversos sistemes](./Imatges/01_Acces_Remot/19-vnc-exemples.png)

> [!WARNING]
> El protocol RFB bàsic no xifra la sessió. Si la implementació no hi afegeix xifratge, fes passar VNC per un túnel SSH o una VPN.

<a id="s17"></a>

### 17. PowerShell remot

> **Objectiu:** identificar la via de gestió remota per ordres de Windows.
>
> **Resultat esperat:** tries entre una sessió interactiva i una ordre per a molts equips.

PowerShell permet executar *cmdlets* en equips remots. Per defecte utilitza **WinRM**, amb els ports 5985/TCP (HTTP) i 5986/TCP (HTTPS).

| Mode | Ordre | Comportament |
|---|---|---|
| **Un a un** | `Enter-PSSession` | Obre una línia d'ordres a l'equip remot. No inicia una sessió d'escriptori ni carrega el perfil. |
| **Un a molts** | `Invoke-Command` | Llança la mateixa ordre en diversos equips. |

```powershell
Enter-PSSession -ComputerName SERVIDOR01
Invoke-Command -ComputerName PC01, PC02, PC03 -ScriptBlock { Get-Service sshd }
```

Per defecte treballa amb **32 connexions simultànies**. No és un límit d'equips: si n'hi ha més, queden en cua, i el valor es pot canviar amb el paràmetre `-ThrottleLimit`.

<a id="s18"></a>

### 18. Assistència remota de Windows

> **Objectiu:** conèixer l'eina de suport inclosa a Windows.
>
> **Resultat esperat:** saps qui s'ha d'identificar i què pot fer.

L'**Assistència ràpida** (*Quick Assist*) permet demanar o donar suport a un usuari de Windows, tant per xat com **agafant el control de la sessió**.

Qui **ajuda** s'ha d'autenticar amb un compte de Microsoft o de l'organització (Microsoft Entra ID, abans Azure Active Directory). Qui **demana ajuda** pot utilitzar un compte local. Com que la connexió passa pels servidors de Microsoft, funciona a través d'Internet.

![Sessió d'assistència ràpida amb control de l'equip remot](./Imatges/01_Acces_Remot/24-assistencia-remota-control.png)

---

<a id="fase-5"></a>

## Fase 5. Accés des d'Internet

<a id="s19"></a>

### 19. Com fer arribar la connexió

> **Objectiu:** comparar les maneres d'accedir a un equip des de fora de la xarxa.
>
> **Resultat esperat:** tries una solució i n'expliques el risc.

A la xarxa local, SSH, RDP o VNC funcionen directament. Des d'Internet, la màquina ha de ser visible d'alguna manera:

| Solució | Com funciona | Què cal valorar |
|---|---|---|
| **IP pública** | L'equip té una adreça accessible des d'Internet. | Queda exposat a intents d'accés constants. |
| **NAT invers (DNAT)** | El router redirigeix un port cap a un equip amb adreça privada. | També exposa el servei. No és possible si l'operador aplica CG-NAT. |
| **VPN** | El client entra a la xarxa per un canal xifrat i hi treballa com si hi fos. | Cal un servidor VPN. És l'opció recomanada per a l'administració. |
| **Servidor intermediari** | Els dos equips es connecten cap enfora a un servei públic. | No cal obrir ports, però es depèn d'un tercer. |

> [!IMPORTANT]
> No publiquis RDP ni VNC directament a Internet. RDP és un objectiu molt habitual dels ciberdelinqüents. Utilitza una VPN, mantén el sistema actualitzat i activa l'autenticació multifactor sempre que sigui possible.

<a id="s20"></a>

### 20. Control remot via Internet

> **Objectiu:** entendre per què aquestes eines funcionen sense configurar el router.
>
> **Resultat esperat:** expliques el paper del servidor central.

Aquests serveis es basen en una aplicació instal·lada a la màquina que es vol controlar i en el registre a un servei, gratuït o de pagament. Per connectar-s'hi, s'accedeix al web o a l'aplicació del servei.

El programa de l'equip controlat és qui **inicia la connexió** cap al servidor central. Com que és trànsit de sortida, el NAT no és un obstacle.

<a id="s21"></a>

### 21. Eines de control via web

> **Objectiu:** situar les eines més conegudes i les seves condicions.
>
> **Resultat esperat:** comproves la llicència abans d'utilitzar-ne una en una empresa.

| Eina | Característiques |
|---|---|
| **TeamViewer** | Versió gratuïta per a ús particular i llicències de pagament. Inclou xat i videoconferència. |
| **AnyDesk** | Funcions similars a TeamViewer. Gratuït per a ús privat. |
| **LogMeIn** | De pagament, amb opcions avançades i assistència remota. |
| **Escriptori remot de Chrome** | Permet accedir a l'equip o compartir-ne la pantalla, des d'un ordinador o un mòbil. Malgrat el nom, és una eina de **control remot**. |

<details>
<summary>Veure les captures de les quatre eines</summary>

![Pantalla principal de TeamViewer](./Imatges/01_Acces_Remot/25-teamviewer.png)

![Pàgina web d'AnyDesk](./Imatges/01_Acces_Remot/26-anydesk.png)

![Sessió de control remot amb LogMeIn](./Imatges/01_Acces_Remot/27-logmein.png)

![Pàgina de l'Escriptori remot de Chrome](./Imatges/01_Acces_Remot/28-escriptori-remot-chrome.png)

</details>

> [!CAUTION]
> Aquestes eines també s'utilitzen en estafes de fals suport tècnic. No facilitis mai l'identificador i la contrasenya a algú que t'ha contactat sense que tu ho demanessis.

---

<a id="consolidacio"></a>

## Consolidació

<a id="resum"></a>

### Taula resum

| Servei | Mode | Port per defecte | Xifratge | Sessió |
|---|---|---|---|---|
| Telnet | Terminal | 23/TCP | No | Nova |
| SSH | Terminal | 22/TCP | Sí | Nova |
| RDP | Gràfic | 3389/TCP i UDP | Sí | Nova; a GNOME també pot ser compartida |
| VNC | Gràfic | 5900/TCP | Depèn de la implementació | Compartida, habitualment |
| PowerShell remot | Ordres | 5985 i 5986/TCP | Sí; amb HTTPS o a nivell de missatge | Nova, no interactiva |

### Mapa visual: triar el tipus d'accés

```mermaid
flowchart TD
    inici["Què necessites fer?"] --> terminal["Administrar amb ordres"]
    inici --> escriptori["Obrir un escriptori remot"]
    inici --> ajuda["Veure o controlar la sessió d'una persona"]
    terminal --> ssh["SSH"]
    escriptori --> rdp["RDP: sessió gràfica"]
    ajuda --> control["VNC o eina d'assistència"]
    ssh --> xarxa["L'equip remot és accessible per xarxa?"]
    rdp --> xarxa
    control --> xarxa
    xarxa -->|Mateixa xarxa o xarxes encaminades| local["Connexió al servei autoritzat"]
    xarxa -->|Des d'Internet| vpn["Preferible: entrar primer per VPN"]
    vpn --> local
    xarxa -. "Evita publicar RDP o VNC" .-> directa["IP pública o redirecció de port"]
    ajuda --> relay["Les eines d'assistència poden fer servir un servidor intermediari"]
```

SSH, RDP i VNC necessiten que el servei remot sigui accessible. Per administrar des d'Internet, és preferible entrar primer a la xarxa amb una VPN; no publiquis directament RDP ni VNC.

<a id="activitats"></a>

### Activitats

1. **Triar l'eina.** Indica quina utilitzaries i per què: a) reiniciar un servei en un Ubuntu Server; b) ajudar una persona que no troba una opció del seu programa; c) fer que deu persones treballin alhora amb una aplicació instal·lada en un Windows Server.
2. **Primera connexió.** En connectar-te per SSH apareix l'avís que no es pot verificar l'autenticitat del servidor. Què has de comparar abans d'acceptar? Què significaria veure un avís de clau canviada un mes després?
3. **Telnet i SSH.** Captures el trànsit d'una sessió Telnet i d'una sessió SSH amb Wireshark. Què esperes poder llegir en cada cas?
4. **Túnels.** Vols consultar una base de dades que només escolta al port 3306 del mateix servidor. Quin tipus de túnel faries servir? Escriu l'ordre.
5. **Accés des de casa.** Una empresa vol que el personal utilitzi RDP des de casa i proposa redirigir el port 3389 del router. Quin risc té i quina alternativa proposes?
6. **Diagnosi.** El `ping` a un servidor respon, però `ssh` retorna `Connection refused`. Què en pots deduir i què comprovaries?

<a id="solucionari"></a>

<details>
<summary>Solucionari raonat</summary>

#### Activitat 1

a) SSH: és un servidor sense entorn gràfic i la tasca es fa amb una ordre. b) Una eina de control remot, com l'Assistència ràpida, perquè cal veure la mateixa sessió que l'usuari. c) Els Serveis d'Escriptori remot de Windows Server, que permeten sessions simultànies i requereixen llicències.

#### Activitat 2

Cal comparar l'**empremta** (*fingerprint*) mostrada amb la que s'obté directament a la consola del servidor. Un avís posterior de clau canviada indica que el servidor presenta una clau diferent de la desada: pot ser una reinstal·lació, una reutilització de la IP o una suplantació. S'ha d'aclarir abans de continuar.

#### Activitat 3

Amb Telnet es pot llegir el contingut, inclosos l'usuari i la contrasenya. Amb SSH es veuen les adreces, els ports i la negociació inicial, però no les ordres ni les credencials.

#### Activitat 4

Un túnel **local**: `ssh -L 8306:localhost:3306 usuari@IP_SERVIDOR`. Després, el client de base de dades es connecta a `127.0.0.1`, port 8306.

#### Activitat 5

El servei queda exposat a tot Internet i rebrà intents d'accés i d'explotació de vulnerabilitats. Canviar el número de port no ho resol. L'alternativa és una VPN, amb autenticació multifactor i equips actualitzats.

#### Activitat 6

L'equip és accessible i respon, però rebutja la connexió en aquell port: el servei pot estar aturat o escoltar en un altre port, o un tallafoc la pot rebutjar activament. Comprovaria `systemctl status ssh.service ssh.socket`, `sudo ss -lntp` i les regles del tallafoc. Un temps d'espera esgotat, en canvi, faria pensar primer en un filtre o en un problema de camí.

</details>

<a id="autoavaluacio"></a>

### Autoavaluació final

Comprova que pots explicar, sense llegir la definició:

- [ ] La diferència entre mode terminal i mode gràfic, i el seu efecte sobre la xarxa.
- [ ] Per què Telnet és insegur.
- [ ] Les tres garanties que aporta SSH.
- [ ] Què és l'empremta d'un servidor i on es desen les claus conegudes.
- [ ] La diferència entre `-L`, `-R` i `-D`.
- [ ] Què cal perquè un Windows accepti connexions RDP.
- [ ] Quan és necessari xrdp i quan n'hi ha prou amb GNOME.
- [ ] La diferència entre accés remot i control remot.
- [ ] Per què TeamViewer funciona darrere d'un NAT.
- [ ] Per què és preferible una VPN a publicar el port 3389.

---

<a id="fonts"></a>

## Fonts i autoria

### Material docent de partida

Aquesta guia adapta i amplia la presentació **UD4.AA1. Accés remot**, Carlos Alonso Martínez, versió `v20250809`. El material original indica llicència **CC BY-NC-ND 4.0**; aquesta adaptació s'ha preparat amb autorització expressa de l'autor. Es manté la referència a l'autoria i al fitxer original `AA1-Acces_remot.pptx`, que no s'inclou en aquest repositori. Les imatges són captures d'aquesta presentació.

### Documentació tècnica

| Tema | Referència |
|---|---|
| Telnet | [RFC 854](https://www.rfc-editor.org/rfc/rfc854.html). |
| SSH | [RFC 4251: arquitectura](https://www.rfc-editor.org/rfc/rfc4251.html), [RFC 4253: transport](https://www.rfc-editor.org/rfc/rfc4253.html) i [manual d'OpenSSH](https://www.openssh.com/manual.html). |
| SSH3 | [Esborrany a l'IETF](https://datatracker.ietf.org/doc/draft-michel-remote-terminal-http3). |
| VNC i RFB | [RFC 6143](https://www.rfc-editor.org/rfc/rfc6143.html). |
| RDP a Linux | [xrdp](https://www.xrdp.org/) i [GNOME: inici de sessió remot](https://help.gnome.org/gnome-help/remote-login.html). |
| PowerShell remot | [Microsoft Learn: preguntes freqüents](https://learn.microsoft.com/en-us/powershell/scripting/learn/remoting/powershell-remoting-faq). |

---

**Navegació:** [← Guia de repàs de BIND9](../RA02/04_Guia_de_Repas_Bind9.md) · [↑ Índex](../README.md#ra06-acces-remot) · [Pràctica SSH →](./Practiques_i_Examen/01_Practica_SSH.md)

---
