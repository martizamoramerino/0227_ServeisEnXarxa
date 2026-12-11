**Navegació:** [← Comandes DNS](./02_Comandes_DNS.md) · [↑ Índex](../README.md#ra02-dns) · [Repàs de BIND9 →](./04_Guia_de_Repas_Bind9.md)

# RA02 · Guia de repàs de DNS

Guia de síntesi dels continguts de [01 · Serveis de noms](./01_Serveis_De_Noms.md) i [02 · Comandes bàsiques de diagnosi DNS](./02_Comandes_DNS.md). Està pensada per preparar el [control de DNS](./Practiques_i_Examen/03_Control_01_DNS_Solucionari.md): conceptes, interpretació de respostes, `dig`, `nslookup`, `host` i mDNS.

> **Abast:** aquesta guia no ensenya a desplegar BIND9 ni a crear fitxers de zona. Aquests continguts es treballen a la [guia de repàs de BIND9](./04_Guia_de_Repas_Bind9.md).

## Índex

1. [Com estudiar DNS](#1-com-estudiar-dns)
2. [Conceptes essencials](#2-conceptes-essencials)
3. [Registres, zones i memòria cau](#3-registres-zones-i-memòria-cau)
4. [Llegir una resposta DNS](#4-llegir-una-resposta-dns)
5. [Comandes de consulta](#5-comandes-de-consulta)
6. [mDNS i resolució local](#6-mdns-i-resolució-local)
7. [Mètode per resoldre preguntes del control](#7-mètode-per-resoldre-preguntes-del-control)
8. [Autoavaluació](#8-autoavaluació)

---

## 1. Com estudiar DNS

No memoritzis adreces IP, TTL, servidors NS o valors SOA observats en una captura: poden canviar. Aprèn a executar la consulta, trobar la dada demanada i explicar què significa.

Per cada prova, anota:

1. **Què preguntes?** Nom i tipus de registre.
2. **A quin servidor?** El resolutor configurat o un servidor indicat expressament.
3. **Què ha respost?** Estat, registre i valor retornat.
4. **Quina conclusió permet?** Evita afirmar més del que demostra la prova.

---

## 2. Conceptes essencials

### 2.1 Espai de noms i FQDN

DNS organitza els noms en una jerarquia distribuïda, que es llegeix de dreta a esquerra. En `www.example.org.`:

| Part | Significat |
|---|---|
| `.` | Arrel de l'espai de noms |
| `org` | Domini de primer nivell (TLD) |
| `example` | Domini dins del TLD |
| `www` | Nom dins del domini |

Un **FQDN** (*Fully Qualified Domain Name*) identifica el nom complet; el punt final representa l'arrel. El nom `www` no és obligatori.

Un **domini** és una branca de l'arbre. Una **zona** és la part que administra un servidor o conjunt de servidors. Un domini pot contenir més d'una zona quan es delega un subdomini. Afegir etiquetes a un nom no crea per si sol una zona ni una delegació.

### 2.2 Client, resolutor i servidors

- **Client/resolutor local:** l'equip o aplicació que inicia la consulta. Pot tenir una memòria cau local.
- **Resolutor recursiu:** completa la consulta per al client, consultant altres servidors o reenviadors.
- **Servidor autoritatiu:** publica les dades oficials d'una zona i respon sobre aquesta zona.
- **Servidor arrel:** és autoritatiu de la zona arrel i orienta el resolutor cap als servidors del TLD; no resol directament tots els noms.

Una mateixa aplicació servidor pot fer diverses funcions. Un servidor autoritatiu no es converteix en recursiu només perquè respongui una consulta.

### 2.3 Recursió, iteració i reenviament

- En una **consulta recursiva**, el client demana una resposta final al resolutor.
- En una **consulta iterativa**, el servidor pot donar una referència a un altre servidor; qui resol continua la cerca.
- Un **reenviador general** rep consultes que el servidor local decideix reenviar.
- Un **reenviador condicional** rep consultes d'un domini determinat.

El resolutor pot aprofitar la memòria cau i no haver de començar cada consulta a l'arrel. Un reenviador no és una transferència de zona.

### 2.4 Resultats i errors que cal distingir

| Resultat | Interpretació |
|---|---|
| `NOERROR` amb registres | La consulta s'ha resolt i hi ha dades del tipus demanat. |
| `NOERROR` sense resposta | El nom pot existir, però no hi ha dades d'aquest tipus (NODATA). |
| `NXDOMAIN` | El nom consultat no existeix segons la resposta DNS. |
| `SERVFAIL` | El servidor no ha pogut completar la resolució. |
| `REFUSED` | El servidor ha rebutjat la consulta segons la seva política. |
| `timeout` | No s'ha rebut resposta dins del temps d'espera; no demostra per si sol per què. |

Una resposta negativa rebuda no és el mateix que no rebre cap resposta. Tampoc un error de `ping` demostra que la resolució DNS hagi fallat.

---

## 3. Registres, zones i memòria cau

### 3.1 Registres principals

| Tipus | Què relaciona o descriu |
|---|---|
| `A` | Nom amb adreça IPv4 |
| `AAAA` | Nom amb adreça IPv6 |
| `CNAME` | Àlies amb un altre nom; no apunta directament a una IP |
| `MX` | Domini amb servidors de correu i preferències |
| `NS` | Zona amb els noms dels seus servidors autoritatius |
| `SOA` | Zona amb el servidor principal indicat, contacte i valors de manteniment |
| `PTR` | Adreça amb un nom en una zona inversa |
| `SRV` | Servei amb protocol, prioritat, pes, port i nom de destinació |

Un `MX`, `NS` o `CNAME` apunta a un **nom**, no a una adreça IP. El nom de destinació pot necessitar el seu propi registre `A` o `AAAA`.

### 3.2 SOA i zones

El registre `SOA` (*Start of Authority*) inclou informació com:

- **MNAME:** servidor principal indicat al SOA.
- **RNAME:** contacte administratiu; els punts representen la `@` d'una adreça de correu.
- **Serial:** versió de les dades de la zona. Un secundari el compara amb el de la seva còpia.
- **Refresh:** interval perquè el secundari comprovi si hi ha una versió nova.
- **Retry** i **Expire:** reintent i límit de vigència de la còpia si el primari no respon.

Una **zona primària** és la font editable habitual. Una **zona secundària** és una còpia sincronitzada; pot respondre autoritativament, però normalment no s'edita directament. El secundari utilitza el SOA i el serial per decidir si necessita actualitzar la còpia.

En una consulta inversa IPv4 s'utilitza `in-addr.arpa` amb els octets invertits. `dig -x 8.8.8.8` construeix el nom invers i consulta el registre `PTR`. Crear un registre `A` no crea automàticament el `PTR`.

### 3.3 TTL i memòria cau

El **TTL** és el temps, en segons, durant el qual una resposta es pot conservar i reutilitzar a la memòria cau. Per exemple, `300` segons són cinc minuts. El valor de la sortida és el temps restant que mostra aquella resposta; no és necessàriament el TTL original.

Una consulta nova **no buida tota la memòria cau**. El TTL dels registres DNS tampoc és el mateix que els temps `refresh`, `retry` i `expire` del SOA.

El fitxer local `hosts` pot associar noms i adreces abans que l'aplicació necessiti consultar un DNS de xarxa. La precedència concreta depèn del sistema i de l'aplicació. Si un sol equip obté una resposta diferent, revisa `hosts`, la memòria cau i quin resolutor utilitza.

---

## 4. Llegir una resposta DNS

En una sortida de `dig`, localitza:

| Camp | Què t'indica |
|---|---|
| `status` | Resultat de la consulta (`NOERROR`, `NXDOMAIN`, etc.) |
| `QUESTION SECTION` | Nom i tipus que has preguntat |
| `ANSWER SECTION` | Registres que responen la consulta |
| `AUTHORITY SECTION` | Informació d'autoritat que pot orientar o contextualitzar la resposta |
| `ADDITIONAL SECTION` | Dades complementàries, si n'hi ha |
| `SERVER` | Servidor al qual l'eina ha enviat la consulta |
| `TTL` | Temps restant de memòria cau del registre mostrat |

Flags que apareixen sovint:

- **`aa`**: resposta autoritativa per a la zona consultada.
- **`rd`**: el client ha demanat recursió.
- **`ra`**: el servidor anuncia que ofereix recursió.
- **`ad`**: dades validades criptogràficament per DNSSEC en aquell context; no és sinònim d'`aa`.

`Non-authoritative answer` indica que el servidor que ha respost no és autoritatiu de la zona. Pot haver obtingut la dada d'altres servidors o de la memòria cau. **No vol dir** que la resposta sigui falsa o incorrecta.

El camp `SERVER` pot mostrar un resolutor local, per exemple `127.0.0.53`. En aquest cas, consulta també la configuració efectiva del sistema per saber a quins DNS de xarxa reenvia.

---

## 5. Comandes de consulta

### 5.1 Sintaxi de `dig`

```bash
dig [@servidor] nom tipus
```

| Què vols comprovar | Exemple |
|---|---|
| IPv4 d'un nom | `dig example.com A` |
| IPv6 d'un nom | `dig example.com AAAA` |
| Servidors autoritatius publicats | `dig example.com NS` |
| Dades de zona | `dig example.com SOA` |
| Correu del domini | `dig example.com MX` |
| Resolució inversa IPv4 | `dig -x 8.8.8.8` |
| Consultar un servidor concret | `dig @1.1.1.1 example.com A` |
| Resposta breu | `dig example.com A +short` |
| Seguir delegacions | `dig example.com +trace` |

Exemple de consulta dirigida a un autoritatiu:

```bash
dig @ns1.example.com example.com SOA
```

La resposta amb `aa` és una evidència que el servidor consultat respon autoritativament. Si un domini o servidor no és accessible des del laboratori, registra l'error real i comprova abans la connectivitat i la ruta.

### 5.2 `nslookup` interactiu

Inicia l'eina i configura el tipus de registre abans d'escriure el domini:

```text
nslookup
> set type=MX
> example.com
> server 1.1.1.1
> set type=AAAA
> example.org
> exit
```

| Instrucció | Funció |
|---|---|
| `set type=A` | Selecciona el tipus de registre |
| `server 1.1.1.1` | Canvia el servidor consultat en aquella sessió |
| `exit` | Tanca el mode interactiu |

Canviar el servidor dins de `nslookup` **no** canvia la configuració DNS general del sistema.

### 5.3 Altres eines i configuració efectiva

```bash
host example.com
host -t NS example.com
getent hosts example.com
hostname
ip -br addr
resolvectl status
```

- `host` fa consultes senzilles amb una sortida compacta.
- `getent hosts` comprova la resolució que ofereix el sistema, que pot tenir en compte fonts locals.
- `resolvectl status` ajuda a identificar els DNS efectius associats a les interfícies quan s'utilitza `systemd-resolved`.
- `ip -br addr` mostra les adreces de les interfícies; `hostname` mostra el nom de l'equip.

DNS convencional utilitza el port **53 sobre UDP i TCP**. No assumeixis que tots els intercanvis DNS són UDP.

---

## 6. mDNS i resolució local

**mDNS** (*Multicast DNS*) permet resoldre noms dins del mateix enllaç local sense un servidor DNS central convencional.

| Dada | Valor |
|---|---|
| Transport habitual | UDP |
| Port | `5353` |
| Multicast IPv4 | `224.0.0.251` |
| Multicast IPv6 | `ff02::fb` |
| Sufix habitual | `.local` |
| Abast normal | Enllaç local; no es tracta com una consulta DNS encaminada per Internet |

En Linux, serveis com Avahi poden proporcionar mDNS. Per separar la resolució del nom de la connectivitat ICMP:

```bash
hostname
getent hosts equip.local
avahi-resolve-host-name equip.local
ping -c 3 equip.local
systemctl is-active avahi-daemon
```

Si `ping` no rep resposta, mira si la primera línia mostra la IP resolta i comprova la resolució amb `getent` o Avahi. El tallafoc pot bloquejar ICMP encara que mDNS funcioni.

`/etc/hosts` és una taula manual local a un equip; mDNS és un mecanisme de xarxa entre equips del mateix enllaç. No confonguis mDNS (UDP 5353), DNS convencional (port 53) i DHCP (que assigna configuració de xarxa).

---

## 7. Mètode per resoldre preguntes del control

1. **Registre:** relaciona la pregunta amb el tipus correcte (`A`, `AAAA`, `MX`, `NS`, `SOA`, `CNAME` o `PTR`).
2. **Servidor:** identifica si consultes el DNS configurat, un resolutor públic o un autoritatiu.
3. **Resposta:** llegeix `status`, `ANSWER`, TTL, `SERVER` i flags rellevants.
4. **Explicació:** descriu què demostra la resposta i què no demostra.
5. **Diagnosi:** si falla, diferencia `NXDOMAIN`, `SERVFAIL`, `REFUSED` i `timeout`; no els tractis com el mateix error.
6. **mDNS:** comprova el nom i la IP resolta per separat del resultat del `ping`.

### Aclariments importants sobre l'enunciat del control

- `AAA` no és un tipus de registre DNS estàndard; el tipus IPv6 és `AAAA`.
- El tipus correcte per als registres de servei és `SRV`, no `SVR`.
- `dig` és adequat per a consultes no interactives; `nslookup` també pot fer consultes no interactives en alguns entorns.
- Si les opcions d'una pregunta estan incompletes o trencades, respon el concepte tècnic correcte i demana que es revisi la qualificació d'aquell ítem.
- No memoritzis els resultats de les captures del solucionari: els valors públics canvien.

---

## 8. Autoavaluació

1. Quin registre demanes per obtenir una IPv6? I per consultar els servidors autoritatius d'una zona?
2. En què es diferencien `aa` i `ra`?
3. Què significa `Non-authoritative answer`? És necessàriament una resposta errònia?
4. Quants segons són cinc minuts de TTL? Què indica el TTL?
5. Què consulten `dig example.org SOA` i `dig -x 8.8.8.8`?
6. Quina comanda de `nslookup` selecciona MX? Quina canvia el servidor consultat?
7. Què indica `NXDOMAIN`? És el mateix que `timeout`?
8. Quin port utilitza mDNS? Com comprovaries que un nom s'ha resolt encara que el `ping` falli?

<details>
<summary>Respostes breus</summary>

1. `AAAA`; `NS`.
2. `aa` indica resposta autoritativa; `ra` indica que el servidor ofereix recursió.
3. El servidor no és autoritatiu de la zona; la resposta pot ser correcta i venir d'una recursió o de la memòria cau.
4. `300` segons. És el temps de memòria cau que mostra el registre.
5. El SOA; la consulta inversa de l'adreça, que demana un PTR.
6. `set type=MX`; `server IP_o_nom`.
7. Que el nom no existeix segons la resposta DNS; un `timeout` vol dir que no ha arribat resposta a temps.
8. UDP 5353; prova `getent hosts equip.local` o `avahi-resolve-host-name equip.local` i compara'n la IP amb la primera línia del `ping`.

</details>

**Fonts de repàs:** [Serveis de noms](./01_Serveis_De_Noms.md) · [Comandes bàsiques](./02_Comandes_DNS.md) · [Control de DNS](./Practiques_i_Examen/03_Control_01_DNS_Solucionari.md).

**Navegació:** [← Comandes DNS](./02_Comandes_DNS.md) · [↑ Índex](../README.md#ra02-dns) · [Repàs de BIND9 →](./04_Guia_de_Repas_Bind9.md)
