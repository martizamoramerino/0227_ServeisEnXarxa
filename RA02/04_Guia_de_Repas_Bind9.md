**Navegació:** [← Repàs de DNS](./03_Guia_de_Repas_DNS.md) · [↑ Índex](../README.md#ra02-dns) · [Pràctica BIND9 →](./Practiques_i_Examen/04_DNS_Bind_Linux.md)

# RA02 · Guia de repàs de BIND9

Guia d'estudi dels continguts pràctics treballats després del control de DNS: desplegament de BIND9, seguretat bàsica, reenviament, zones directa i inversa, secundàries, clients i diagnosi.

La referència completa de laboratori és [04 · Desplegament d'un servidor Linux DNS amb BIND9](./Practiques_i_Examen/04_DNS_Bind_Linux.md). Aquesta guia en resumeix els models mentals i les ordres; **no substitueix les instruccions de xarxa i valors que indiqui el docent**.

> [!IMPORTANT]
> A l'examen pràctic, substitueix tots els noms, subxarxes i IP pels valors reals de l'enunciat. No copiïs una IP d'exemple com si fos la del teu servidor.

## Índex

1. [Model mental: de la xarxa a la resposta](#1-model-mental-de-la-xarxa-a-la-resposta)
2. [Preparar servidor i client](#2-preparar-servidor-i-client)
3. [BIND9: fitxers i servei](#3-bind9-fitxers-i-servei)
4. [Recursió, ACL i reenviador general](#4-recursió-acl-i-reenviador-general)
5. [Zona directa i registres](#5-zona-directa-i-registres)
6. [Zona inversa i PTR](#6-zona-inversa-i-ptr)
7. [Zones secundàries i transferències](#7-zones-secundàries-i-transferències)
8. [Reenviador condicional](#8-reenviador-condicional)
9. [Validar, aplicar i provar](#9-validar-aplicar-i-provar)
10. [Diagnosi ordenada](#10-diagnosi-ordenada)
11. [Relació amb l'examen pràctic](#11-relació-amb-lexamen-pràctic)
12. [Autoavaluació](#12-autoavaluació)

---

## 1. Model mental: de la xarxa a la resposta

Un servei DNS només es pot provar quan totes les dependències anteriors funcionen. Segueix aquest ordre:

1. **Xarxa:** interfície activa, adreça i prefix correctes, rutes i connectivitat.
2. **Servidor:** BIND instal·lat, servei actiu i escoltant a la interfície esperada.
3. **Política:** la consulta està permesa per les ACL; la recursió només està permesa als clients previstos.
4. **Dades:** zona declarada, fitxer correcte, registres coherents i sintaxi vàlida.
5. **Aplicació:** configuració carregada, consulta enviada al servidor correcte i resposta interpretada.

Una fallada en una etapa no es resol necessàriament canviant una etapa posterior. Per exemple, `dig @IP_SERVIDOR ...` no funcionarà si la ruta IP cap al servidor no existeix.

### Funcions DNS a no confondre

| Funció | Què fa |
|---|---|
| **Autoritativa** | Respon amb les dades de les zones que administra. |
| **Recursiva** | Completa consultes de clients mitjançant altres servidors o reenviadors. |
| **Memòria cau** | Reutilitza respostes mentre siguin vàlides segons el TTL. |
| **Reenviador** | Rep consultes que un altre servidor decideix delegar-li. |
| **Transferència de zona** | Copia dades autoritatives del primari al secundari; no és reenviament de consultes. |

---

## 2. Preparar servidor i client

### 2.1 Verificar abans de configurar DNS

Al servidor Linux:

```bash
hostname
hostname -f
ip -br link
ip -br -4 addr
ip -4 route
resolvectl status
```

Comprova la interfície real i registra la IP/prefix, passarel·la i DNS efectius. Els noms `enp0s3` i `enp0s8` dels exemples no són universals.

Al client, comprova també quin DNS té configurat. Amb Ubuntu/Zorin pot ser útil:

```bash
ip -br -4 addr
ip -4 route
resolvectl status
```

Amb Windows:

```powershell
ipconfig /all
nslookup
```

### 2.2 Atenció al mode de xarxa

El laboratori BIND del repositori utilitza xarxa pont i adreçament de laboratori; l'examen pot indicar NAT i DHCP. Segueix l'enunciat concret. Si dues VM han de comunicar-se entre elles, comprova que comparteixen una xarxa: el NAT individual d'una VM no sempre permet comunicació directa entre convidats. Una NAT Network o un segment de laboratori configurat expressament pot ser necessària.

Si el servidor obté la IP per DHCP i els clients han d'utilitzar-la com a DNS, assegura't que l'adreça no canviarà durant la prova o documenta com s'actualitzarà la configuració del client i les ACL.

No editis directament un fitxer generat com `/etc/resolv.conf` sense comprovar quin servei el gestiona. Identifica primer la configuració efectiva amb `resolvectl`, `nmcli` o la configuració Netplan corresponent.

---

## 3. BIND9: fitxers i servei

Instal·lació habitual a Ubuntu:

```bash
sudo apt update
sudo apt install bind9 bind9-utils dnsutils
```

| Fitxer o directori | Ús habitual |
|---|---|
| `/etc/bind/named.conf` | Configuració principal i inclusions |
| `/etc/bind/named.conf.options` | Opcions generals, recursió, ACL i reenviadors |
| `/etc/bind/named.conf.local` | Declaracions de zones locals |
| `/etc/bind/zones/` | Directori possible per als fitxers de zona |

El servei Ubuntu/Debian acostuma a dir-se `bind9`:

```bash
sudo systemctl status bind9
sudo systemctl restart bind9
sudo journalctl -u bind9 -n 50 --no-pager
```

No assumeixis que haver editat un fitxer vol dir que la configuració s'ha carregat. Valida-la, aplica-la i comprova el servei actiu.

---

## 4. Recursió, ACL i reenviador general

Una ACL ha de permetre recursió només als clients de confiança. Substitueix la subxarxa d'exemple pel segment real:

```conf
acl "xarxa_local" {
    127.0.0.1;
    192.168.50.0/24;
};

options {
    directory "/var/cache/bind";

    recursion yes;
    allow-query { xarxa_local; };
    allow-recursion { xarxa_local; };
    allow-transfer { none; };
    listen-on { any; };

    forwarders {
        1.1.1.1;
    };
    forward only;
};
```

**Abans d'aplicar l'exemple:**

- `192.168.50.0/24` és només un exemple; utilitza la subxarxa real, incloent-hi el segment NAT si així ho demana l'exercici.
- `listen-on { any; };` fa que BIND escolti a totes les interfícies IPv4. **No és una regla d'accés**: les ACL continuen sent necessàries.
- Aquesta mostra és per a IPv4. Si també cal escoltar per IPv6, configura `listen-on-v6` i afegeix `::1` i les xarxes IPv6 autoritzades a les ACL corresponents.
- `allow-recursion` limita qui pot demanar al servidor que resolgui noms externs.
- `allow-query` limita qui pot fer consultes DNS al servidor segons aquesta política.
- `allow-transfer { none; };` evita transferències globals; les zones que realment necessitin secundaris s'han d'autoritzar de manera específica.
- `forward only;` fa que les consultes reenviades no passin a una cerca iterativa si el reenviador no respon.

Si s'habilita una escolta àmplia sense restriccions adequades, el servidor podria exposar recursió a xarxes no previstes. No configuris un resolutor obert.

---

## 5. Zona directa i registres

### 5.1 Declarar la zona

A `/etc/bind/named.conf.local`:

```conf
zone "lab.test" {
    type primary;
    file "/etc/bind/zones/db.lab.test";
};
```

En documentació antiga pots trobar `type master`; `primary` és el terme actual a BIND.

### 5.2 Escriure un fitxer de zona coherent

Exemple per a una zona directa `lab.test`. Canvia el nom i les IP segons el laboratori:

```dns
$TTL 3600
@   IN SOA dns.lab.test. hostmaster.lab.test. (
        2026121101 ; serial
        3600       ; refresh
        900        ; retry
        604800     ; expire
        300 )      ; TTL negatiu

@       IN NS      dns.lab.test.
dns     IN A       192.168.50.10
firewall IN A      192.168.50.1
vpn     IN CNAME   firewall.lab.test.
```

Què cal revisar:

- El `SOA` declara el servidor principal i el contacte.
- El `NS` apunta al **nom** del servidor autoritatiu, no a una IP.
- El nom del servidor indicat pel `NS` ha de poder resoldre's; en aquest exemple `dns.lab.test` té un `A`.
- Un `CNAME` apunta a un nom canònic, no directament a una IP.
- El punt final indica que el nom és absolut. Sense ell, BIND pot afegir-hi el nom de la zona.
- Augmenta el **serial** quan canviïs les dades de la zona, especialment si hi ha secundaris.

Un `SOA` o un `NS` mal format pot impedir que la zona carregui. Per això es valida el fitxer abans de reiniciar o recarregar el servei.

---

## 6. Zona inversa i PTR

La zona inversa mapeja adreces IP a noms amb registres `PTR`. Per a `192.168.50.0/24`, la zona és `50.168.192.in-addr.arpa`:

```conf
zone "50.168.192.in-addr.arpa" {
    type primary;
    file "/etc/bind/zones/db.192.168.50";
};
```

Exemple de dades:

```dns
$TTL 3600
@   IN SOA dns.lab.test. hostmaster.lab.test. (
        2026121101 3600 900 604800 300 )

@   IN NS  dns.lab.test.
10  IN PTR dns.lab.test.
1   IN PTR firewall.lab.test.
```

En una zona `/24`, el propietari de `PTR` és habitualment l'últim octet, no l'adreça sencera. La zona directa i la inversa són dades separades: un registre `A` no crea un `PTR` automàticament.

---

## 7. Zones secundàries i transferències

- **Primària:** font editable de la zona.
- **Secundària:** còpia autoritativa de només lectura, actualitzada des del primari.
- **Serial SOA:** permet al secundari detectar canvis.
- **AXFR:** transferència completa; **IXFR:** transferència incremental quan és possible.
- Les transferències utilitzen **TCP/53** i han d'estar autoritzades al primari.

Permet només la IP del secundari previst a `allow-transfer`; no obris la transferència a tothom. Poder consultar un SOA no demostra que un servidor permeti transferir tota la zona.

Consultes útils:

```bash
dig @IP_PRIMARI lab.test SOA +norecurse
dig @IP_PRIMARI lab.test SOA +norecurse +tcp
dig @IP_SECUNDARI lab.test SOA +norecurse
```

Compara els serials i comprova que la resposta esperada és autoritativa (`aa`). Si el secundari no respon, comprova la configuració, la ruta, el port TCP/53 i l'autorització abans de concloure que és un problema de transferència.

---

## 8. Reenviador condicional

Un reenviador condicional envia les consultes d'un domini concret a un DNS determinat. Exemple genèric a `named.conf.local`:

```conf
zone "partner.test" {
    type forward;
    forwarders { 192.168.50.53; };
    forward only;
};
```

Substitueix tant el domini com la IP pel servidor real i accessible indicat pel docent. Després valida, aplica i consulta:

```bash
sudo named-checkconf
sudo systemctl restart bind9
dig @IP_DEL_BIND partner.test SOA
```

El resultat depèn de la connectivitat i que el DNS de destinació sigui autoritatiu o pugui resoldre aquell nom. Una declaració correcta no garanteix per si sola una resposta correcta.

---

## 9. Validar, aplicar i provar

Valida la configuració general i les zones abans de donar el servei per bo:

```bash
sudo named-checkconf
sudo named-checkzone lab.test /etc/bind/zones/db.lab.test
sudo named-checkzone 50.168.192.in-addr.arpa /etc/bind/zones/db.192.168.50
sudo named-checkconf -z
```

- `named-checkconf` comprova la sintaxi de la configuració de BIND.
- `named-checkzone` valida el fitxer de zona indicat.
- `named-checkconf -z` comprova la configuració i carrega les zones primàries per validar-les.
- Cap d'aquestes ordres, tota sola, demostra que el servei actiu respon des del client.

Després d'una validació sense errors:

```bash
sudo systemctl restart bind9
sudo systemctl status bind9
```

Consulta el BIND explícitament per no dependre del DNS habitual del sistema:

```bash
dig @IP_DEL_BIND lab.test SOA +norecurse
dig @IP_DEL_BIND dns.lab.test A
dig @IP_DEL_BIND firewall.lab.test A
dig @IP_DEL_BIND vpn.lab.test A
dig @IP_DEL_BIND -x 192.168.50.10
dig @IP_DEL_BIND google.com A
```

Les consultes amb `@IP_DEL_BIND` seleccionen aquell servidor per a aquella ordre. Per comprovar el DNS habitual configurat al client, executa una consulta sense `@` i contrasta-la amb `resolvectl status` o `ipconfig /all`.

---

## 10. Diagnosi ordenada

| Símptoma | Què comprovar primer |
|---|---|
| `timeout` | IP del servidor, ruta, interfície, tallafoc i UDP/TCP 53 |
| `REFUSED` | ACL, `allow-query`, `allow-recursion` i IP d'origen del client |
| `SERVFAIL` | Registre del servei, reenviador, zona invàlida o servidor no accessible |
| `NXDOMAIN` | Nom exacte, zona consultada i registres presents al fitxer |
| `NOERROR` sense resposta | Tipus de registre sol·licitat i si existeix aquell tipus |
| Zona absent o SOA no autoritatiu | Declaració a `named.conf.local`, ruta, inclusions, recàrrega i marca `aa` |
| `named-checkzone` falla | Nom de zona, punts finals dels FQDN, sintaxi del SOA i serial |
| Servidor local resol, client no | IP DNS configurada al client, subxarxa, ruta i ACL |
| Domini extern no resol | Connectivitat de sortida del servidor, forwarder i política `forward only` |

Ordres d'observació:

```bash
sudo systemctl status bind9
sudo journalctl -u bind9 -n 50 --no-pager
ip -br -4 addr
ip -4 route
resolvectl status
```

Treballa amb evidències: **símptoma → hipòtesi → prova que la diferencia → correcció → nova prova**. No atribueixis un error a DNS abans de verificar la xarxa.

---

## 11. Coses a tenir en compte en un examen pràctic

Un examen pràctic avalua tant el resultat com el procés. La clau és seguir un ordre, validar cada etapa i reservar temps per demostrar que el servei funciona.

### Conceptes que has de tenir clars

| Concepte | Recordatori |
|---|---|
| `listen-on` i ACL | `listen-on` determina on escolta BIND; `allow-query` i `allow-recursion` determinen quins clients poden consultar-lo i utilitzar recursió. Escoltar a totes les interfícies no vol dir obrir recursió a tothom. |
| Autoritatiu i recursiu | Una resposta de la zona pròpia és autoritativa; resoldre dominis externs per als clients és recursió o reenviament. |
| Registres | `A` associa nom i IPv4; `NS` i `CNAME` apunten a noms; `SOA` identifica el servidor principal i inclou el serial. |
| Zona i serial | La zona ha d'estar declarada, tenir el fitxer correcte i validar-se. Incrementa el serial quan canviïs dades, sobretot si hi ha secundaris. |
| Reenviadors | El general s'aplica segons les opcions globals; el condicional s'aplica a un domini concret. La IP de destinació ha de ser la que indiqui el laboratori i ha de ser accessible per esperar una resposta. |
| Client | Configurar `server IP` dins de `nslookup` o fer `dig @IP ...` només afecta aquella consulta; no canvia el DNS habitual del sistema. |

### Ordre de treball i comandes clau

1. **Llegeix l'enunciat complet.** Marca noms de màquina, noms de zona, IP, subxarxa, interfícies, fitxers i proves demanades. Substitueix tots els marcadors; no copiïs valors d'exemple.
2. **Comprova la xarxa abans de tocar BIND.** Confirma la interfície real, l'adreça, la ruta i que servidor i client es puguin comunicar.
3. **Configura BIND per etapes.** Primer opcions i accés; després declaració de zona i dades; finalment el client.
4. **Valida abans d'aplicar.** Corregeix els errors de sintaxi abans de reiniciar o recarregar el servei.
5. **Prova primer des del servidor i després des del client.** Així sabràs si el problema és del servei/zona o de la configuració del client.
6. **Guarda evidències mentre avances.** Captura el fitxer modificat, la validació i la consulta corresponent.

| Què comprovar | Comanda |
|---|---|
| Nom i adreces del servidor | `hostname -f` · `ip -br -4 addr` |
| Ruta i DNS efectiu | `ip -4 route` · `resolvectl status` |
| Sintaxi global de BIND | `sudo named-checkconf` |
| Fitxer d'una zona | `sudo named-checkzone ZONA FITXER` |
| Configuració i càrrega de zones | `sudo named-checkconf -z` |
| Aplicar els canvis validats | `sudo systemctl restart bind9` |
| Estat del servei | `sudo systemctl status bind9` |
| Registre d'errors | `sudo journalctl -u bind9 -n 40 --no-pager` |
| Servidors de noms de la zona | `dig @IP_DEL_BIND ZONA NS` |
| SOA autoritatiu de la zona pròpia | `dig @IP_DEL_BIND ZONA SOA +norecurse` |
| Registre d'un host i d'un àlies | `dig @IP_DEL_BIND HOST.ZONA A` · `dig @IP_DEL_BIND ALIES.ZONA CNAME` · `dig @IP_DEL_BIND ALIES.ZONA A` |
| Resolució externa | `dig @IP_DEL_BIND example.com A` |

Substitueix `ZONA`, `FITXER`, `IP_DEL_BIND`, `HOST` i `ALIES` pels valors reals. Per a una zona carregada i consultada al servidor correcte, comprova la resposta, el codi d'estat i, quan correspongui, la marca `aa`.

### Repartir el temps

Adapta aquests percentatges a la durada i a la puntuació de cada apartat. No són un cronòmetre rígid; serveixen per evitar quedar-te sense temps per validar i lliurar:

| Part de l'examen | Temps orientatiu |
|---|---:|
| Llegir l'enunciat i anotar valors | 10 % |
| Verificar xarxa, noms i adreces | 15 % |
| Instal·lar i configurar les opcions de BIND | 20 % |
| Crear o revisar zones i registres | 25 % |
| Validar, provar des del servidor i des del client | 20 % |
| Revisar captures, fitxers i lliurament | 10 % |

Si una etapa s'encalla, posa un límit raonable a la diagnosi: anota l'error, prova una causa cada vegada i avança en les tasques independents que sí puguis completar.

### Mentre configures

- **Canvia una cosa cada vegada** i anota el fitxer que has modificat.
- **Mantén coherents els noms i les adreces** entre les declaracions de zona, els registres, les ACL i les proves.
- **Valida abans d'aplicar** els canvis. Si una comprovació mostra un error, corregeix-lo abans de continuar.
- **Consulta expressament el servidor** amb `dig @IP_DEL_BIND ...`; després comprova el DNS habitual del client amb `resolvectl status` o `ipconfig /all`.
- Si el servidor obté la IP per DHCP, confirma que no canviï durant la prova i que les ACL, registres i configuració del client utilitzin la mateixa adreça.
- Per a zones privades, evita triar noms sense revisar-ne l'ús al sistema: `.local` s'associa habitualment a mDNS. Segueix el nom de zona indicat pel docent.

### Quan una prova falla

1. Anota la comanda, l'equip on l'has executada i el missatge complet.
2. Comprova primer la interfície, l'adreça, la ruta i la connectivitat IP.
3. Revisa després l'estat de BIND, la configuració, les ACL i els registres de servei.
4. Revisa que els `NS` apuntin a noms de servidor vàlids i que aquests noms tinguin el registre d'adreça corresponent; comprova també el punt final dels FQDN al fitxer de zona.
5. Valida els fitxers i consulta els registres de BIND; no dedueixis la causa a partir d'un únic missatge.
6. Repeteix la prova després de cada correcció i explica què ha canviat.

### Evidències finals

- Captura el **nom del fitxer**, la configuració rellevant i el resultat de la prova; procura que siguin llegibles.
- Acompanya cada evidència d'una frase que expliqui què demostra.
- No confonguis un error de `ping` amb un error de resolució DNS: comprova el nom i la IP per separat.
- Un fitxer editat no demostra, per si sol, que BIND l'hagi carregat: inclou la validació i una consulta real.

---

## 12. Autoavaluació

1. Què valida `named-checkconf` i què valida `named-checkzone`?
2. Quina diferència hi ha entre `listen-on` i `allow-recursion`?
3. Per què un registre `NS` ha d'apuntar a un nom i no directament a una IP?
4. Què cal incrementar en una zona quan canvies les dades i per què?
5. Quina diferència hi ha entre reenviador general i condicional?
6. Per què una zona secundària també pot respondre amb `aa`?
7. Quina prova faries per distingir un problema de xarxa d'un problema de zona?
8. Si `named-checkconf -z` passa però el client rep `REFUSED`, quines dades comprovaries?

<details>
<summary>Respostes breus</summary>

1. Sintaxi/configuració general de BIND; sintaxi i dades d'un fitxer de zona concret.
2. `listen-on` determina les interfícies on el servei escolta; `allow-recursion` limita els clients autoritzats a demanar resolució recursiva.
3. El destí del registre NS és un nom DNS; aquest nom ha de resoldre a una o més adreces.
4. El serial SOA, perquè el secundari pugui detectar que hi ha una versió nova.
5. El general s'aplica segons la política global; el condicional només a un domini concret.
6. Perquè conté una còpia autoritativa sincronitzada de la zona.
7. Comprovar adreces/rutes i consultar l'IP del servidor explícitament; després comparar amb la consulta de zona.
8. ACL, IP d'origen del client, `allow-query`, `allow-recursion` i servidor al qual s'ha enviat la consulta.

</details>

**Fonts de repàs:** [Pràctica BIND9](./Practiques_i_Examen/04_DNS_Bind_Linux.md) · [Guia d'incidències BIND9](./Practiques_i_Examen/04_Guia_incidencies_DNS_BIND9.md) · [Control de DNS](./Practiques_i_Examen/03_Control_01_DNS_Solucionari.md).

**Navegació:** [← Repàs de DNS](./03_Guia_de_Repas_DNS.md) · [↑ Índex](../README.md#ra02-dns) · [Pràctica BIND9 →](./Practiques_i_Examen/04_DNS_Bind_Linux.md)
