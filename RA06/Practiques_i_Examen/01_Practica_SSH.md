![Portada: UD4.AA2 Pràctica SSH](../Imatges/Practiques_i_Examen/01_Practica_SSH/00-portada-practica-ssh.png)

---

**Navegació:** [← Teoria d'accés remot](../01_Acces_Remot.md) · [↑ Índex](../../README.md#ra06-practiques) · [Pràctica RDP →](./02_Practica_RDP.md)
# AA2 · Pràctica SSH: servidor, claus i túnels

> **MP 0227 · Serveis de xarxa · 2n SMX · RA6**

En aquesta pràctica configuraràs un servidor SSH a Ubuntu Server, limitaràs qui s'hi pot connectar, accediràs amb claus i comprovaràs un túnel amb Wireshark. Al final faràs el camí invers: administrar un Windows per SSH des de Linux.

## Objectius

En acabar la pràctica, hauràs de poder:

1. Instal·lar el servei SSH i comprovar que escolta.
2. Verificar l'empremta del servidor a la primera connexió.
3. Restringir l'accés remot de `root` i dels usuaris no autoritzats.
4. Iniciar sessió amb un parell de claus.
5. Crear un túnel dinàmic i demostrar que el trànsit web hi passa.
6. Activar OpenSSH Server a Windows i connectar-t'hi des de Linux.

## Ruta de treball

| Bloc | Contingut | Resultat esperat |
|---|---|---|
| **[0. Preparació](#preparacio)** | Màquines, marcadors i connectivitat. | Les dues màquines es veuen entre elles. |
| **[1. Instal·lació i primera connexió](#installacio)** | Servei SSH i empremta. | Sessió remota oberta des de Windows. |
| **[2. Control d'accés](#acces)** | `root`, `AllowUsers` i opcions del servidor. | Només hi entra l'usuari autoritzat. |
| **[3. Accés amb claus](#claus)** | Parell de claus i clau autoritzada. | Sessió sense la contrasenya del compte. |
| **[4. Túnel dinàmic](#tunel)** | Proxy SOCKS i Wireshark. | El trànsit web surt dins de SSH. |
| **[5. OpenSSH a Windows](#windows)** | Servidor a Windows 11. | Terminal de Windows obert des de Linux. |
| **[6. Incidències](#incidencies)** | Símptomes i comprovacions. | Diagnostiques els errors habituals. |
| **[7. Lliurament](#lliurament)** · **[8. Rúbrica](#rubrica)** | Evidències i criteris. | Saps què has de lliurar i com s'avalua. |

---

<a id="preparacio"></a>

## Bloc 0. Preparació

### Màquines necessàries

| Màquina | Paper |
|---|---|
| **Ubuntu Server 24.04** | Servidor SSH dels blocs 1 a 4 i client del bloc 5. |
| **Windows 11** | Client SSH dels blocs 1 a 4, amb PowerShell, i servidor del bloc 5. |

Pots partir de l'OVA de la [guia d'Ubuntu Server](../../RA01/01_Ubuntu_Server.md). Fes una **instantània** de les dues màquines abans de començar. Al bloc 4, Ubuntu Server necessita sortida a Internet.

### Marcadors

| Marcador | Significat |
|---|---|
| `usuari` | El teu usuari d'Ubuntu, l'únic que tindrà accés remot. |
| `usuari2` | Usuari de prova que **no** hi podrà entrar. |
| `IP_SERVIDOR` | Adreça IP d'Ubuntu Server. |
| `IP_WINDOWS` | Adreça IP de la màquina Windows. |
| `usuari_windows` | Compte local de Windows amb contrasenya. |

No escriguis els marcadors literalment. Les adreces de les captures (`192.168.1.38` i `192.168.56.101`) són de l'exemple original.

### Primera comprovació: les màquines es veuen

A Ubuntu, consulta l'adreça:

```bash
ip addr show
```

Des de PowerShell, a Windows:

```powershell
ping IP_SERVIDOR
```

No continuïs fins que hi hagi connectivitat. Si només falla el `ping` cap a Windows, pot ser que el seu tallafoc bloquegi ICMP.

---

<a id="installacio"></a>

## Bloc 1. Instal·lació i primera connexió

### 1.1 Instal·lar el servei

```bash
sudo apt update
sudo apt install ssh
```

Si el vas marcar durant la instal·lació d'Ubuntu, `apt` t'indicarà que ja hi és. Comprova l'estat i el port:

```bash
systemctl status ssh.service ssh.socket --no-pager
sudo ss -lntp | grep ':22'
```

> [!NOTE]
> Ubuntu 24.04 pot activar SSH amb un *socket*. Veure `ssh.service` inactiu no és un error si `ssh.socket` està actiu i el port 22 escolta.

### 1.2 Obtenir l'empremta al servidor

A la **consola d'Ubuntu**, no per SSH, mostra l'empremta de les claus del servidor:

```bash
for f in /etc/ssh/ssh_host_*_key.pub; do ssh-keygen -lf "$f"; done
```

### 1.3 Connectar-se des de Windows

```powershell
ssh usuari@IP_SERVIDOR
```

![Avís d'autenticitat del servidor a la primera connexió SSH](../Imatges/Practiques_i_Examen/01_Practica_SSH/04-primera-connexio-empremta.png)

El client encara no coneix la clau pública del servidor i demana confirmació. **Compara l'empremta** amb la del pas 1.2 del mateix tipus de clau (ED25519, ECDSA o RSA) i, si coincideix, respon `yes`.

Un cop dins, comprova en quina màquina estàs treballant:

```bash
hostname
whoami
```

![Sessió SSH iniciada en un Ubuntu Server](../Imatges/Practiques_i_Examen/01_Practica_SSH/05-sessio-ssh-iniciada.png)

Treballes igual que si fossis davant de la màquina. Surt amb `exit`.

> **[CAPTURA 1 — Servei i primera connexió]** Mostra el servei SSH actiu, l'empremta obtinguda al servidor, l'avís de la primera connexió i el `hostname` dins de la sessió remota.

**Anàlisi requerida:** què passaria si acceptessis l'empremta sense comparar-la? Què veus a la segona connexió i per què?

---

<a id="acces"></a>

## Bloc 2. Control d'accés

> [!IMPORTANT]
> Mantén oberta la **consola de VirtualBox** durant tot el bloc. Un error en aquesta configuració et pot deixar sense accés remot.

### 2.1 Conèixer el fitxer de configuració

La configuració del servidor és a `/etc/ssh/sshd_config`. No el confonguis amb `ssh_config`, que és la del client. Fes-ne una còpia i obre'l:

```bash
sudo cp /etc/ssh/sshd_config /etc/ssh/sshd_config.bak
sudo nano /etc/ssh/sshd_config
```

![Directives de port i d'autenticació del fitxer sshd_config](../Imatges/Practiques_i_Examen/01_Practica_SSH/06-configuracio-sshd-config.png)

La captura és d'una versió antiga: algunes directives, com `RSAAuthentication`, ja no s'utilitzen. Localitza i documenta aquestes:

| Directiva | Funció |
|---|---|
| `Port` | Port d'escolta. Per defecte, 22. |
| `PermitRootLogin` | Controla si `root` pot entrar per SSH. |
| `PubkeyAuthentication` | Permet l'accés amb claus. |
| `PasswordAuthentication` | Permet l'accés amb contrasenya. |
| `AllowUsers` | Llista dels únics usuaris autoritzats. |
| `ChrootDirectory` | «Engabia» l'usuari dins d'un directori. |

### 2.2 Preparar els usuaris de prova

Crea `usuari2` i posa una contrasenya a `root`, que a Ubuntu ve deshabilitat:

```bash
sudo adduser usuari2
sudo passwd root
```

Comprova des de Windows que, **abans de restringir res**, `usuari2` sí que es pot connectar. Sense aquesta prova no podràs demostrar que el canvi ha tingut efecte.

### 2.3 Aplicar les restriccions

Afegeix o modifica aquestes línies a `sshd_config`, amb el teu usuari real:

```text
PermitRootLogin no
AllowUsers usuari
```

> [!WARNING]
> Si autoritzes més d'un usuari, separa'ls amb **espais**, no amb comes: `AllowUsers usuari maria`. La diapositiva original parla de comes, però el [manual de `sshd_config`](https://man.openbsd.org/sshd_config#AllowUsers) especifica espais.

Valida la sintaxi, reinicia el servei i consulta els valors efectius:

```bash
sudo sshd -t
sudo systemctl restart ssh.service
sudo sshd -T | grep -i -E 'permitrootlogin|allowusers|passwordauthentication'
```

Si `sshd -t` no mostra res, la sintaxi és correcta. **Sense tancar la sessió actual**, obre una altra finestra de PowerShell i fes les proves.

### 2.4 Comprovar el resultat

| Prova | Resultat esperat | Resultat observat |
|---|---|---|
| `ssh usuari@IP_SERVIDOR` | Accés permès | |
| `ssh usuari2@IP_SERVIDOR` | Accés denegat | |
| `ssh root@IP_SERVIDOR` | Accés denegat | |
| `root` a la consola de VirtualBox | Accés permès | |

Consulta també com ho registra el servidor:

```bash
sudo journalctl -u ssh.service -n 30 --no-pager
```

> **[CAPTURA 2 — Control d'accés]** Mostra les directives modificades, les quatre proves de la taula i els intents rebutjats al registre.

**Anàlisi requerida:** per què el servidor demana la contrasenya a `usuari2` encara que no estigui autoritzat? Per què és més segur entrar amb un usuari normal i fer servir `sudo` que permetre `root`?

En acabar la prova, torna a bloquejar la contrasenya de `root`:

```bash
sudo passwd -l root
```

---

<a id="claus"></a>

## Bloc 3. Accés amb claus

L'objectiu és iniciar sessió sense escriure la contrasenya del compte. És útil per automatitzar la gestió de màquines i és la forma habitual d'entrar en servidors al núvol, com AWS o Azure.

> [!NOTE]
> L'activitat original parla de «certificat client». Aquí utilitzem un **parell de claus SSH**: la privada es queda al client i la pública es copia al servidor. No cal cap autoritat de certificació.

### 3.1 Generar el parell de claus a Windows

```powershell
ssh-keygen -t ed25519
```

Accepta la ruta proposada i posa una **frase de pas** (*passphrase*). Si ja tens una clau amb aquest nom, no la sobreescriguis: tria'n un altre i indica'l després amb `ssh -i RUTA_DE_LA_CLAU`. Es creen dos fitxers a `C:\Users\NOM\.ssh\`:

| Fitxer | Què és | Es pot compartir? |
|---|---|---|
| `id_ed25519` | Clau **privada** | **Mai** |
| `id_ed25519.pub` | Clau **pública** | Sí, és la que va al servidor |

### 3.2 Copiar la clau pública al servidor

```powershell
Get-Content $env:USERPROFILE\.ssh\id_ed25519.pub | ssh usuari@IP_SERVIDOR "mkdir -p ~/.ssh && chmod 700 ~/.ssh && cat >> ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys"
```

Des d'un client Linux, `ssh-copy-id usuari@IP_SERVIDOR` fa el mateix.

### 3.3 Comprovar l'accés

Força l'ús de la clau, perquè la contrasenya no pugui amagar un error:

```powershell
ssh -o PreferredAuthentications=publickey usuari@IP_SERVIDOR
```

Si et demana la *passphrase*, està desbloquejant la clau al teu equip: no és la contrasenya del compte d'Ubuntu.

### 3.4 Ampliació: desactivar les contrasenyes

Només quan l'accés amb clau funcioni, pots afegir `PasswordAuthentication no` a `sshd_config` i reiniciar el servei. Comprova el valor efectiu amb `sudo sshd -T`: si continua sent `yes`, busca un fitxer de `/etc/ssh/sshd_config.d/` que el defineixi abans, com `50-cloud-init.conf`. Per a cada opció, SSH aplica el primer valor que troba.

> **[CAPTURA 3 — Accés amb claus]** Mostra la generació de les claus, el contingut d'`authorized_keys` al servidor i una connexió correcta amb clau. **No mostris mai la clau privada.**

**Anàlisi requerida:** què has de fer si perds el portàtil on hi ha la clau privada?

**Vídeo de suport de la presentació original:** [configuració de claus SSH](https://youtu.be/3JbJ_8fO5nM).

---

<a id="tunel"></a>

## Bloc 4. Túnel dinàmic amb proxy SOCKS

### 4.1 Què farem

SSH pot crear un **proxy SOCKS** al client. Les peticions que s'envien a un port local viatgen xifrades fins al servidor SSH, que les fa a Internet en nom del client.

![Esquema d'un proxy SOCKS a través d'un servidor SSH](../Imatges/Practiques_i_Examen/01_Practica_SSH/08-proxy-socks.png)

És útil per navegar des d'una xarxa insegura, com una Wi-Fi pública. També permet esquivar filtres locals: **fes-ho només al laboratori** o on tinguis autorització.

### 4.2 Crear el túnel

```powershell
ssh -D 9876 usuari@IP_SERVIDOR
```

![Ordre ssh amb l'opció -D per obrir un túnel dinàmic](../Imatges/Practiques_i_Examen/01_Practica_SSH/09-tunel-dinamic-ssh-d.png)

Deixa la finestra oberta: si tanques la sessió, es tanca el túnel. En una altra finestra, comprova que el port local escolta:

```powershell
Get-NetTCPConnection -LocalPort 9876 -State Listen
```

### 4.3 Configurar el navegador

**Opció recomanada, Firefox:** obre **Configuració → General → Paràmetres de xarxa**, tria la configuració manual i omple només:

- **Servidor SOCKS:** `127.0.0.1`
- **Port:** `9876`
- **Versió:** SOCKS v5
- Marca l'opció d'enviar les consultes **DNS a través del proxy** amb SOCKS v5.

**Opció de la presentació, proxy de Windows:** executa `inetcpl.cpl` i ves a **Conexiones → Configuración de LAN → Opciones avanzadas**. Escriu `127.0.0.1` i `9876` només al camp **Socks**.

![Configuració del proxy SOCKS a les propietats d'Internet de Windows](../Imatges/Practiques_i_Examen/01_Practica_SSH/10-configurar-proxy-client.png)

Amb aquesta segona opció, les consultes DNS poden continuar sortint fora del túnel. Tingues-ho en compte quan interpretis la captura.

### 4.4 Comprovar-ho amb Wireshark

1. Al client Windows, inicia una captura a la interfície connectada a la xarxa del servidor.
2. Navega per un web amb el navegador configurat.
3. Aplica aquest filtre i observa que hi ha trànsit SSH mentre navegues:

```text
ip.addr == IP_SERVIDOR && tcp.port == 22
```

4. Amb aquest altre, comprova que el navegador **no** es connecta directament al web:

```text
tcp.port == 80 || tcp.port == 443 || udp.port == 443
```

Altres programes de Windows poden generar trànsit al port 443. Tanca'ls o identifica la IP de destinació abans de treure conclusions.

![Exemple de captura de Wireshark de la presentació original](../Imatges/Practiques_i_Examen/01_Practica_SSH/11-comprovacio-wireshark.png)

> [!NOTE]
> La captura original mostra una connexió TLS directa al port 443 i **no serveix com a model del resultat**. A la teva evidència, el trànsit del web ha de viatjar cap al port 22 del servidor.

5. Desactiva el proxy, repeteix la navegació i compara.

> **[CAPTURA 4 — Túnel]** Mostra l'ordre amb `-D`, la configuració del proxy i dues captures de Wireshark: amb el túnel i sense.

**Anàlisi requerida:** quin tram protegeix el túnel i quin no? Quina IP d'origen veu el servidor web?

> [!IMPORTANT]
> En acabar, **treu la configuració del proxy**. Si la deixes activa amb el túnel tancat, el navegador no podrà navegar.

---

<a id="windows"></a>

## Bloc 5. Servidor OpenSSH a Windows 11

Windows inclou el client SSH, però el **servidor** no està habilitat per defecte.

### 5.1 Instal·lar el servidor

**Amb la interfície gràfica.** A Windows 11, ves a **Configuración → Sistema → Características opcionales**, busca **Servidor OpenSSH** i instal·la'l. Les captures són de Windows 10, on l'opció era a **Aplicaciones**:

![Accés a les característiques opcionals de Windows](../Imatges/Practiques_i_Examen/01_Practica_SSH/13-openssh-windows-caracteristiques.png)

![Instal·lació de la característica Servidor OpenSSH](../Imatges/Practiques_i_Examen/01_Practica_SSH/14-openssh-windows-installar.png)

**Amb PowerShell com a administrador:**

```powershell
Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
```

### 5.2 Iniciar el servei

També a PowerShell com a administrador:

```powershell
Start-Service sshd
Set-Service -Name sshd -StartupType 'Automatic'
Get-Service sshd
Get-NetFirewallRule -Name 'OpenSSH-Server-In-TCP' | Select-Object Name, Enabled, Profile
```

![Inici i arrencada automàtica del servei sshd a PowerShell](../Imatges/Practiques_i_Examen/01_Practica_SSH/15-openssh-windows-servei.png)

La regla del tallafoc s'acostuma a crear amb la instal·lació. Fixa't en el **perfil**: si només s'aplica a xarxes privades i la teva connexió consta com a pública, el port quedarà bloquejat.

### 5.3 Connectar-se des de Linux

```bash
ssh usuari_windows@IP_WINDOWS
```

![Primera connexió SSH a un equip Windows](../Imatges/Practiques_i_Examen/01_Practica_SSH/16-connexio-a-windows.png)

Un cop validat, tens un terminal de Windows. Prova `hostname`, `whoami` i `dir`:

![Sessió remota de terminal en un equip Windows](../Imatges/Practiques_i_Examen/01_Practica_SSH/17-sessio-remota-windows.png)

> **[CAPTURA 5 — OpenSSH a Windows]** Mostra el servei `sshd` en execució i la connexió des de Linux amb `hostname` i `dir`.

**Anàlisi requerida:** quines ordres de Linux no funcionen en aquesta sessió? Per què?

---

<a id="incidencies"></a>

## Bloc 6. Incidències freqüents

| Símptoma | Què cal revisar |
|---|---|
| `Connection refused` | Que el servei estigui actiu i escolti al port que fas servir. |
| `Connection timed out` | IP correcta, mode de xarxa de les VM i tallafoc. |
| `Permission denied` | Usuari, contrasenya, `AllowUsers` i mètodes d'autenticació permesos. |
| `REMOTE HOST IDENTIFICATION HAS CHANGED` | Si has clonat o reinstal·lat la VM, verifica la nova empremta i elimina la clau antiga amb `ssh-keygen -R IP_SERVIDOR`. |
| `Missing privilege separation directory: /run/sshd` | Passa si valides amb el servei inactiu. Inicia `ssh.service` i repeteix `sshd -t`. |
| La clau no funciona | Permisos de `~/.ssh` (700) i d'`authorized_keys` (600), i que la clau pública sigui en una sola línia. |
| Has canviat `Port` i continua al 22 | A Ubuntu 24.04 cal `sudo systemctl daemon-reload` i `sudo systemctl restart ssh.socket`. |
| La clau no funciona cap a un **administrador** de Windows | En aquests comptes la clau va a `C:\ProgramData\ssh\administrators_authorized_keys`. |
| El navegador no carrega res | El túnel s'ha tancat o el proxy continua configurat. |

Per veure cada etapa de la connexió, utilitza `ssh -v usuari@IP_SERVIDOR`.

---

<a id="lliurament"></a>

## Bloc 7. Memòria, evidències i lliurament

Prepara una memòria amb captures pròpies i llegibles que inclogui:

- [ ] Instal·lació i estat del servei SSH a Ubuntu.
- [ ] Primera connexió, amb la comprovació de l'empremta.
- [ ] Contrasenya de `root` habilitada per a la prova i bloquejada en acabar.
- [ ] Opcions d'usuaris de `sshd_config`, explicades.
- [ ] Taula de proves del punt 2.4 completada.
- [ ] Accés amb claus, sense mostrar la privada.
- [ ] Túnel dinàmic i comparació amb Wireshark.
- [ ] Servidor OpenSSH a Windows 11 i connexió des de Linux.
- [ ] Respostes a totes les **anàlisis requerides**.
- [ ] Fonts consultades i declaració d'ús d'IA.

Inclou les ordres utilitzades, els resultats observats i una conclusió breu per a cada prova. No presentis les captures d'aquesta guia com a evidències pròpies. El format, el nom del fitxer i la plataforma de lliurament són els que indiqui el docent.

---

<a id="rubrica"></a>

## Bloc 8. Rúbrica d'avaluació

La pràctica s'avalua sobre **10 punts**.

| Criteri | Inicial | Bàsic | Assolit | Avançat |
|---|---|---|---|---|
| **1. Instal·lació i primera connexió (1,5 p.)** | El servei no funciona. **0 punts** | S'hi connecta sense comprovar el servei. **0,5 punts** | Comprova el servei i documenta l'avís. **1 punt** | A més, compara l'empremta i n'explica la funció. **1,5 punts** |
| **2. Control d'accés (2 p.)** | No aplica restriccions. **0 punts** | Modifica el fitxer sense proves. **0,75 punts** | Restringeix `root` i els usuaris, amb proves parcials. **1,5 punts** | Completa les quatre proves i interpreta el registre. **2 punts** |
| **3. Accés amb claus (2 p.)** | No genera les claus. **0 punts** | Les genera, però l'accés no funciona. **0,75 punts** | Hi accedeix amb clau. **1,5 punts** | A més, justifica els permisos i la protecció de la clau privada. **2 punts** |
| **4. Túnel i Wireshark (2 p.)** | No crea el túnel. **0 punts** | El crea sense comprovar-lo. **0,75 punts** | Mostra el trànsit pel port 22. **1,5 punts** | Compara amb i sense túnel i explica el tram protegit. **2 punts** |
| **5. OpenSSH a Windows (1,5 p.)** | No instal·la el servidor. **0 punts** | L'instal·la, però no s'hi connecta. **0,5 punts** | S'hi connecta des de Linux. **1 punt** | A més, comprova l'arrencada automàtica i el tallafoc. **1,5 punts** |
| **6. Memòria, fonts i ús d'IA (1 p.)** | No la lliura. **0 punts** | Incompleta o poc llegible. **0,25 punts** | Ordenada, amb alguna mancança. **0,5 punts** | Completa, amb anàlisis, fonts i declaració d'IA. **1 punt** |
| **Total** |  |  |  | **10 punts** |

---

<a id="fonts"></a>

## Fonts i autoria

### Material docent de partida

Aquesta guia adapta i amplia la presentació **UD4.AA2. Pràctica SSH**, Carlos Alonso Martínez, versió `v20250810`. El material original indica llicència **CC BY-NC-ND 4.0**; aquesta adaptació s'ha preparat amb autorització expressa de l'autor. Es manté la referència a l'autoria i al fitxer original `AA2-practicaSSH.pptx`, que no s'inclou en aquest repositori. Les imatges són captures d'aquesta presentació.

### Documentació tècnica

- [OpenSSH: manual de `sshd_config`](https://man.openbsd.org/sshd_config)
- [OpenSSH: manual del client `ssh`](https://man.openbsd.org/ssh)
- [Ubuntu: activació de SSH per *socket*](https://discourse.ubuntu.com/t/sshd-now-uses-socket-based-activation-ubuntu-22-10-and-later/30189)
- [Microsoft Learn: instal·lar OpenSSH a Windows](https://learn.microsoft.com/windows-server/administration/openssh/openssh_install_firstuse)
- [Microsoft Learn: autenticació amb claus a OpenSSH per a Windows](https://learn.microsoft.com/en-us/windows-server/administration/openssh/openssh_keymanagement)
- [Teoria d'accés remot del repositori](../01_Acces_Remot.md)

---

**Navegació:** [← Teoria d'accés remot](../01_Acces_Remot.md) · [↑ Índex](../../README.md#ra06-practiques) · [Pràctica RDP →](./02_Practica_RDP.md)

---
