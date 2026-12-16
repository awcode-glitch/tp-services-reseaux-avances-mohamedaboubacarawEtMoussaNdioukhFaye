# TP DNS BIND9 : cache, zones, DHCP Kea, secondaire et sécurisation

| | |
|---|---|
| **Module** | Services Réseaux Avancés ] |
| **Binôme** | [Mohamed Aboubacar AW et Moussa Ndioukh FAYE] |
| **Groupe** | groupe50 (domaine `groupe50.lab`, réseau `192.168.50.0/24`) |
| **Date** | Décembre 2026 |

---

## 1. Objectif

Mettre en place une infrastructure DNS complète sous Ubuntu 24.04 avec BIND9 :

1. un serveur **cache récursif** avec redirecteur et ACL limitée au LAN ;
2. une **zone directe** (SOA, NS, A, CNAME, MX, TXT) ;
3. une **zone inverse** (PTR) ;
4. l'intégration avec **Kea DHCP** (distribution des serveurs DNS et du nom de domaine) ;
5. un **serveur secondaire** avec `allow-transfer` et `notify` ;
6. la **sécurisation** : clé TSIG, version de BIND masquée, filtrage du port 53, analyse des journaux.

## 2. Architecture

Les machines sont des VM VirtualBox. Chacune a deux interfaces : l'interface 1 (réseau privé hôte) porte le LAN `192.168.50.0/24`, l'interface 2 (pont) donne l'accès à Internet pour `apt` et pour les redirecteurs.

| Nom VirtualBox | Hostname | Adresse IP | Rôle |
|---|---|---|---|
| UBUNTU VM | `ns1` | 192.168.50.10 | DNS primaire, cache récursif |
| ns2 | `ns2` | 192.168.50.11 | DNS secondaire |
| dhcp | `dhcp` | 192.168.50.5 | Serveur DHCP Kea |
| srv-web | `srv-web` | 192.168.50.20 | SSH + noVNC |
| client-linux | `client1` | DHCP (pool .101 à .150) | Client |

```mermaid
flowchart LR
    subgraph LAN["LAN 192.168.50.0/24 (réseau privé hôte)"]
        ns1["ns1<br/>192.168.50.10<br/>primaire + cache"]
        ns2["ns2<br/>192.168.50.11<br/>secondaire"]
        dhcp["dhcp<br/>192.168.50.5<br/>Kea"]
        web["srv-web<br/>192.168.50.20<br/>SSH + noVNC"]
        c1["client1<br/>DHCP"]
    end
    ns1 -- "AXFR/IXFR + NOTIFY (TSIG)" --> ns2
    dhcp -- "bail + DNS + domaine" --> c1
    c1 -- "requêtes DNS" --> ns1
    c1 -. "requêtes DNS (secours)" .-> ns2
    ns1 -- "redirecteurs 8.8.8.8 / 1.1.1.1" --> inet(("Internet"))
```

Logiciels : BIND 9.18.39 (Ubuntu), Kea DHCPv4 2.4.1, TigerVNC + noVNC (websockify), UFW.

> **Remarque sur les captures.** Les captures des étapes 1 et 2 montrent le prompt `debughunter@debughunter-VirtualBox` : la VM n'avait pas encore été renommée `ns1`. Les captures suivantes affichent `ns1`.

---

## 3. Préparation des machines

La VM de base a été configurée (IP fixe, hostname), puis clonée avec `VBoxManage clonevm` (nouvelles adresses MAC générées automatiquement). Chaque clone a ensuite reçu son hostname, son fichier `/etc/hosts` et son adresse IP.

![Clonage des VM](images/00-clonage-vm-powershell.png)
*Capture 0a : clonage de la VM de base en srv-web, ns2 et dhcp.*

![dhcp : hostname et IP](images/00-dhcp-hostname-ip.png)
*Capture 0b : machine dhcp, `192.168.50.5`.*

![ns2 : hostname et IP](images/00-ns2-hostname-ip.png)
*Capture 0c : machine ns2, `192.168.50.11`.*

Pour ns1, la sortie de `ip a` donne :

```text
inet 192.168.50.10/24 brd 192.168.50.255 scope global noprefixroute enp0s3
```

Pour srv-web :

```text
inet 192.168.50.20/24 brd 192.168.50.255 scope global noprefixroute enp0s3
```

Dans les captures suivantes, le prompt `srv-web` (étapes 2e et 2f) et le prompt `client1` (étape 5) confirment les hostnames de ces machines.

---

## 4. Étape 1 : cache récursif sur ns1

**Objectif.** Installer BIND9 comme résolveur récursif avec un redirecteur, accessible uniquement depuis le LAN.

```bash
sudo apt update
sudo apt install bind9 bind9utils dnsutils -y
sudo nano /etc/bind/named.conf.options
```

Configuration (`/etc/bind/named.conf.options`) :

```text
acl "lan" {
    192.168.50.0/24;
    127.0.0.1;
};

options {
    directory "/var/cache/bind";

    listen-on { 192.168.50.10; 127.0.0.1; };
    listen-on-v6 { none; };

    allow-query     { lan; };
    recursion yes;
    allow-recursion { lan; };

    forwarders {
        8.8.8.8;
        1.1.1.1;
    };

    dnssec-validation auto;
};
```

- `acl "lan"` définit la liste de contrôle d'accès limitée au réseau local.
- `allow-query` et `allow-recursion` n'autorisent que cette ACL.
- `forwarders` est le redirecteur : les requêtes non résolues localement sont transmises à 8.8.8.8 et 1.1.1.1.

![named.conf.options](images/1a-named-conf-options.png)
*Capture 1a : fichier `named.conf.options`.*

Vérification et démarrage :

```bash
sudo named-checkconf
sudo systemctl restart bind9
sudo systemctl status bind9
```

![status bind9](images/1b-status-bind9.png)
*Capture 1b : `named-checkconf` ne renvoie aucune erreur et le service est `active (running)`. Les lignes `network unreachable ... IPv6` viennent du fait que les VM n'ont pas d'accès IPv6 ; elles sont sans conséquence.*

**Test du cache.** La même requête est lancée deux fois :

```bash
dig @192.168.50.10 www.wikipedia.org
dig @192.168.50.10 www.wikipedia.org
```

![dig cache](images/1c-dig-cache-query-time.png)
*Capture 1c : le premier `dig` met **608 ms**, le second **0 ms**.*

**Analyse.** La première requête oblige ns1 à interroger les serveurs distants (608 ms). La seconde est servie depuis le cache (0 ms). Le TTL du CNAME passe de 17722 à 17707 entre les deux réponses, ce qui confirme que la réponse vient bien d'un enregistrement mis en cache qui vieillit.

---

## 5. Étape 2 : zone directe

**Objectif.** Créer la zone `groupe50.lab` avec les enregistrements SOA, NS, A (toutes les machines), CNAME (`ssh` et `novnc` vers `srv-web`), MX et TXT.

Déclaration de la zone (`/etc/bind/named.conf.local`) :

```text
zone "groupe50.lab" {
    type master;
    file "/etc/bind/zones/db.groupe50.lab";
};
```

![named.conf.local](images/2a-named-conf-local.png)
*Capture 2a : déclaration de la zone.*

Fichier de zone (`/etc/bind/zones/db.groupe50.lab`) :

```text
$TTL    604800
@       IN      SOA     ns1.groupe50.lab. admin.groupe50.lab. (
                        2026121001      ; Serial
                        604800          ; Refresh
                        86400           ; Retry
                        2419200         ; Expire
                        604800 )        ; Negative Cache TTL
;
@       IN      NS      ns1.groupe50.lab.
@       IN      NS      ns2.groupe50.lab.

ns1     IN      A       192.168.50.10
ns2     IN      A       192.168.50.11
dhcp    IN      A       192.168.50.5
srv-web IN      A       192.168.50.20
client1 IN      A       192.168.50.100

ssh     IN      CNAME   srv-web
novnc   IN      CNAME   srv-web

@       IN      MX  10  srv-web.groupe50.lab.
@       IN      TXT     "v=spf1 mx -all"
```

![Fichier de zone](images/2b-fichier-zone-directe.png)
*Capture 2b : fichier de zone.*

| Type | Nom | Valeur |
|---|---|---|
| SOA | `groupe50.lab.` | `ns1.groupe50.lab.`, contact `admin.groupe50.lab.`, serial `2026121001` |
| NS | `groupe50.lab.` | `ns1`, `ns2` |
| A | ns1, ns2, dhcp, srv-web, client1 | .10, .11, .5, .20, .100 |
| CNAME | `ssh`, `novnc` | `srv-web.groupe50.lab.` |
| MX | `groupe50.lab.` | priorité 10, `srv-web.groupe50.lab.` |
| TXT | `groupe50.lab.` | `"v=spf1 mx -all"` |

Les noms complets se terminent par un point : sans lui, BIND ajouterait le nom de la zone une seconde fois.

**Validation :**

```bash
sudo named-checkconf
sudo named-checkzone groupe50.lab /etc/bind/zones/db.groupe50.lab
sudo systemctl reload bind9
```

![named-checkzone](images/2c-named-checkzone.png)
*Capture 2c : `named-checkzone` renvoie `loaded serial 2026121001` puis `OK`.*

**Tests avec dig :**

```bash
dig @192.168.50.10 groupe50.lab SOA
dig @192.168.50.10 groupe50.lab NS
dig @192.168.50.10 srv-web.groupe50.lab A
dig @192.168.50.10 ssh.groupe50.lab
dig @192.168.50.10 novnc.groupe50.lab
dig @192.168.50.10 groupe50.lab MX
dig @192.168.50.10 groupe50.lab TXT
```

![dig SOA NS A](images/2d-dig-soa-ns-a.png)
*Capture 2d (1/2) : SOA, NS et A. La réponse est autoritative (flag `aa`) et le statut est `NOERROR`.*

![dig CNAME MX](images/2d-dig-cname-mx.png)
*Capture 2d (2/2) : `ssh` et `novnc` sont des CNAME vers `srv-web.groupe50.lab.`, résolu en `192.168.50.20` ; l'enregistrement MX pointe vers `srv-web`.*

Réponse du `dig` sur le TXT :

```text
groupe50.lab.		604800	IN	TXT	"v=spf1 mx -all"
```

L'ensemble de la zone, TXT compris, est aussi visible dans le transfert complet de la capture 6b.

**Connexion par nom en SSH et noVNC.** Le poste utilise ns1 pour résoudre `groupe50.lab` :

```bash
sudo resolvectl dns enp0s3 192.168.50.10
sudo resolvectl domain enp0s3 groupe50.lab
resolvectl status enp0s3
```

![resolvectl](images/2e-resolvectl-ns1.png)
*Capture 2e (1/2) : ns1 comme serveur DNS et `groupe50.lab` comme domaine.*

Sur srv-web, SSH (`openssh-server`) et noVNC (TigerVNC sur l'affichage `:2`, port 5902, exposé par `websockify` sur le port 6080) sont installés. Sur le poste Windows, une règle NRPT envoie les requêtes `.groupe50.lab` vers ns1 :

```powershell
Add-DnsClientNrptRule -Namespace ".groupe50.lab" -NameServers "192.168.50.10"
```

```powershell
ssh debughunter@ssh.groupe50.lab
```

![SSH par nom](images/2e-ssh-par-nom.png)
*Capture 2e (2/2) : connexion SSH avec le **nom** `ssh.groupe50.lab`. La commande `hostname` renvoie `srv-web`, donc le CNAME mène bien à la bonne machine.*

![noVNC par nom](images/2f-novnc-par-nom.png)
*Capture 2f : noVNC ouvert dans le navigateur avec l'URL `novnc.groupe50.lab:6080/vnc.html`. Le terminal affiché est celui de `srv-web`.*

---

## 6. Étape 3 : zone inverse

**Objectif.** Créer les enregistrements PTR des machines à adresse fixe et les tester avec `dig -x`.

Déclaration dans `named.conf.local` et fichier de zone `/etc/bind/zones/db.192.168.50` :

```text
zone "50.168.192.in-addr.arpa" {
    type master;
    file "/etc/bind/zones/db.192.168.50";
};
```

```text
$TTL    604800
@       IN      SOA     ns1.groupe50.lab. admin.groupe50.lab. (
                        2026121001 604800 86400 2419200 604800 )
@       IN      NS      ns1.groupe50.lab.
@       IN      NS      ns2.groupe50.lab.
10      IN      PTR     ns1.groupe50.lab.
11      IN      PTR     ns2.groupe50.lab.
5       IN      PTR     dhcp.groupe50.lab.
20      IN      PTR     srv-web.groupe50.lab.
```

![Création de la zone inverse](images/3a-creation-zone-inverse.png)
*Capture 3a : déclaration de la zone et contenu du fichier. Le nombre à gauche est le dernier octet de l'adresse.*

```bash
sudo named-checkconf
sudo named-checkzone 50.168.192.in-addr.arpa /etc/bind/zones/db.192.168.50
sudo systemctl reload bind9
```

![named-checkzone inverse](images/3b-named-checkzone-inverse.png)
*Capture 3b : la zone inverse est valide (`OK`).*

```bash
dig @192.168.50.10 -x 192.168.50.10
dig @192.168.50.10 -x 192.168.50.11 +short
dig @192.168.50.10 -x 192.168.50.5 +short
dig @192.168.50.10 -x 192.168.50.20 +short
```

![dig -x](images/3c-dig-ptr.png)
*Capture 3c : les quatre adresses donnent respectivement `ns1`, `ns2`, `dhcp` et `srv-web.groupe50.lab.`.*

---

## 7. Étape 4 : intégration de Kea

**Objectif.** Distribuer par DHCP les serveurs DNS et le nom de domaine, puis vérifier sur client1.

Installation sur la machine `dhcp` :

```bash
sudo apt update && sudo apt install kea-dhcp4-server -y
```

Configuration (`/etc/kea/kea-dhcp4.conf`) :

```json
{
  "Dhcp4": {
    "interfaces-config": { "interfaces": [ "enp0s3" ] },
    "lease-database": { "type": "memfile", "lfc-interval": 3600 },
    "valid-lifetime": 4000,
    "subnet4": [
      {
        "id": 1,
        "subnet": "192.168.50.0/24",
        "pools": [ { "pool": "192.168.50.101 - 192.168.50.150" } ],
        "reservations": [ { "hw-address": "08:00:27:e3:2d:66", "ip-address": "192.168.50.100" } ],
        "option-data": [
          { "name": "domain-name-servers", "data": "192.168.50.10, 192.168.50.11" },
          { "name": "domain-name", "data": "groupe50.lab" },
          { "name": "domain-search", "data": "groupe50.lab" }
        ]
      }
    ]
  }
}
```

![Configuration Kea](images/4a-kea-config.png)
*Capture 4a : configuration Kea. Les options 6 (`domain-name-servers`), 15 (`domain-name`) et 119 (`domain-search`) distribuent les deux serveurs DNS et le domaine.*

```bash
sudo kea-dhcp4 -t /etc/kea/kea-dhcp4.conf
sudo systemctl restart kea-dhcp4-server
sudo systemctl status kea-dhcp4-server
sudo ss -ulnp | grep ':67'
```

![Test de la configuration](images/4b-kea-test-config.png)
*Capture 4b : le test de configuration accepte le sous-réseau `192.168.50.0/24` et l'écoute sur `enp0s3`.*

![Service Kea](images/4c-kea-service-port67.png)
*Capture 4c : le service est `active (running)` et `kea-dhcp4` écoute sur `192.168.50.5:67`.*

![Baux Kea](images/4f-baux-kea.png)
*Capture 4f : le fichier de baux `/var/lib/kea/kea-leases4.csv` contient les baux accordés par Kea (ici au poste hôte, `192.168.50.104`).*

Sur la carte du poste hôte, la même adresse apparaît avec le suffixe DNS distribué par Kea :

```text
Carte Ethernet Ethernet 2 :
   Suffixe DNS propre à la connexion. . . : groupe50.lab
   Adresse IPv4. . . . . . . . . . . . . .: 192.168.50.104
```

**Un second serveur DHCP était actif sur ns1.** Lors des premiers essais, client1 recevait une adresse hors du pool de Kea (`192.168.50.15`) et `nmcli` indiquait `dhcp_server_identifier = 192.168.50.10` : c'est donc ns1 qui répondait, et non Kea. Le port 67 de ns1 était occupé par `dhcpd` (paquet `isc-dhcp-server`), hérité de la VM de base dont toutes les machines sont des clones :

```text
debughunter@ns1:~$ sudo ss -ulnp | grep ':67'
UNCONN 0      0            0.0.0.0:67         0.0.0.0:*    users:(("dhcpd",pid=1532,fd=7))
```

Le service a été désactivé, puis `ss` n'affiche plus aucun programme sur le port 67 :

```bash
sudo systemctl disable --now isc-dhcp-server
sudo ss -ulnp | grep ':67'
```

**Vérification sur client1, avec Kea comme seul serveur DHCP.** La connexion `lan` de client1 est relancée sans ancien bail :

```bash
sudo nmcli con down lan
sudo rm -f /var/lib/NetworkManager/*enp0s3*.lease
sudo nmcli con up lan
nmcli -f DHCP4 device show enp0s3 | grep -E "ip_address|server_identifier|domain_name"
ip a | grep 192.168.50
resolvectl status enp0s3
```

*Capture 4d (sortie du terminal de client1) :*

```text
debughunter@client1:~$ nmcli -f DHCP4 device show enp0s3 | grep -E "ip_address|server_identifier|domain_name"
DHCP4.OPTION[3]:                        dhcp_server_identifier = 192.168.50.5
DHCP4.OPTION[4]:                        domain_name = groupe50.lab
DHCP4.OPTION[5]:                        domain_name_servers = 192.168.50.10 192.168.50.11
DHCP4.OPTION[9]:                        ip_address = 192.168.50.100
DHCP4.OPTION[11]:                       requested_domain_name = 1
DHCP4.OPTION[12]:                       requested_domain_name_servers = 1
debughunter@client1:~$ ip a | grep 192.168.50
    inet 192.168.50.100/24 brd 192.168.50.255 scope global dynamic noprefixroute enp0s3
debughunter@client1:~$ resolvectl status enp0s3
Link 2 (enp0s3)
    Current Scopes: DNS
         Protocols: -DefaultRoute -LLMNR -mDNS -DNSOverTLS DNSSEC=no/unsupported
Current DNS Server: 192.168.50.10
       DNS Servers: 192.168.50.10 192.168.50.11
        DNS Domain: groupe50.lab
```

- `dhcp_server_identifier = 192.168.50.5` : le bail vient bien de **Kea** (machine `dhcp`).
- `domain_name_servers = 192.168.50.10 192.168.50.11` et `domain_name = groupe50.lab` : les options configurées dans Kea sont reçues.
- `ip_address = 192.168.50.100` : la **réservation** liée à la MAC de client1 est appliquée, ce qui correspond à l'enregistrement A `client1` de la zone.

Côté serveur, sur la machine `dhcp` :

```bash
sudo systemctl is-active kea-dhcp4-server
sudo ss -ulnp | grep ':67'
sudo grep -i "e3:2d:66" /var/lib/kea/kea-leases4.csv
```

![Baux de client1 dans Kea](images/4g-baux-kea-client1.png)
*Capture 4g : Kea est `active`, écoute sur `192.168.50.5:67`, et son fichier de baux contient les baux de client1 (MAC `08:00:27:e3:2d:66`, hostname `client1`). Les premiers baux sont en `192.168.50.101` (pool, avant la désactivation du DHCP parasite de ns1) ; les deux plus récents sont en `192.168.50.100`.*

**Test du nom court :**

```bash
ping -c 2 srv-web
```

*Capture 4e (sortie du terminal de client1) :*

```text
debughunter@client1:~$ ping -c 2 srv-web
PING srv-web.groupe50.lab (192.168.50.20) 56(84) bytes of data.
From client1 (192.168.50.100) icmp_seq=1 Destination Host Unreachable
From client1 (192.168.50.100) icmp_seq=2 Destination Host Unreachable
```

Le nom court `srv-web` est complété en `srv-web.groupe50.lab` grâce au domaine reçu par DHCP, puis résolu par ns1 en `192.168.50.20`. Le message `Destination Host Unreachable` s'explique par le fait que la VM srv-web était éteinte pendant ce test (économie de mémoire) ; la résolution de nom, qui est l'objet du test, est bien démontrée.

---

## 8. Étape 5 : serveur secondaire

**Objectif.** Configurer ns2 en secondaire, vérifier la propagation d'une modification, tester l'AXFR depuis le client et l'arrêt de ns1.

### 8.1 Configuration de ns1 (primaire)

Dans le bloc `options` de `named.conf.options` :

```text
notify yes;
allow-transfer { 192.168.50.11; };
also-notify { 192.168.50.11; };
```

![ns1 : notify et allow-transfer](images/5a-ns1-notify-allow-transfer.png)
*Capture 5a : directives ajoutées sur ns1.*

### 8.2 Configuration de ns2 (secondaire)

`/etc/bind/named.conf.options` de ns2 : même structure que ns1 avec `listen-on { 192.168.50.11; 127.0.0.1; };` et `allow-transfer { none; };`.

`/etc/bind/named.conf.local` de ns2 :

```text
zone "groupe50.lab" {
    type secondary;
    primaries { 192.168.50.10; };
    file "/var/cache/bind/db.groupe50.lab";
};

zone "50.168.192.in-addr.arpa" {
    type secondary;
    primaries { 192.168.50.10; };
    file "/var/cache/bind/db.192.168.50";
};
```

Les fichiers de zone sont dans `/var/cache/bind`, car c'est le répertoire où le service `named` peut écrire.

```bash
sudo named-checkconf
sudo systemctl restart bind9
ls -l /var/cache/bind
dig @192.168.50.11 groupe50.lab SOA +short
dig @192.168.50.11 srv-web.groupe50.lab +short
dig @192.168.50.11 -x 192.168.50.20 +short
sudo rndc zonestatus groupe50.lab | grep -E "type|serial"
```

![ns2 secondaire](images/5b-ns2-secondaire.png)
*Capture 5b : les fichiers `db.groupe50.lab` et `db.192.168.50` ont été transférés ; ns2 répond pour la zone directe et la zone inverse ; `rndc zonestatus` indique `type: secondary` et `serial: 2026121001`.*

### 8.3 Propagation d'une modification

Sur ns1, le serial est incrémenté (`2026121001` devient `2026121002`) et un enregistrement de test est ajouté :

```bash
sudo sed -i 's/2026121001/2026121002/' /etc/bind/zones/db.groupe50.lab
echo 'test    IN  A   192.168.50.99' | sudo tee -a /etc/bind/zones/db.groupe50.lab
sudo named-checkzone groupe50.lab /etc/bind/zones/db.groupe50.lab
sudo rndc reload
```

![ns1 : serial et notify](images/5c-ns1-serial-notify.png)
*Capture 5c : sur ns1, la zone est rechargée avec le serial `2026121002`, `sending notifies` prévient ns2, et le transfert vers `192.168.50.11` démarre puis se termine.*

![ns2 : logs de transfert](images/5d-ns2-logs-transfert.png)
*Capture 5d : sur ns2, premier transfert des deux zones à 16:49:04 (`success`), puis à 17:08:18 `received notify ... serial 2026121002` suivi d'un nouveau transfert réussi.*

La modification faite sur ns1 est donc propagée automatiquement à ns2 grâce à `notify`, sans attendre l'intervalle de rafraîchissement du SOA. L'enregistrement `test.groupe50.lab` (`192.168.50.99`) apparaît dans le transfert complet de la capture 6b.

### 8.4 AXFR depuis le client

```bash
dig @192.168.50.10 groupe50.lab AXFR
```

![AXFR refusé](images/5e-axfr-refuse-client.png)
*Capture 5e : depuis client1, le transfert échoue (`; Transfer failed.`). L'adresse `192.168.50.15` de client1 a été obtenue avant la désactivation du serveur DHCP parasite de ns1 (voir étape 4 et section 10).*

Seule ns2 est autorisée par `allow-transfer` : un client quelconque ne peut pas récupérer le contenu complet de la zone.

### 8.5 Arrêt de ns1

```bash
sudo systemctl stop bind9
sudo systemctl status bind9 --no-pager | grep Active
```

![ns1 arrêtée](images/5f-ns1-arrete.png)
*Capture 5f : ns1 est `inactive (dead)`.*

![ns1 injoignable](images/5g-ns1-injoignable.png)
*Capture 5g : depuis client1, la requête vers ns1 expire (`timed out`, `no servers could be reached`).*

Avec ns1 arrêtée, les requêtes vers ns2 aboutissent toujours (sortie du terminal de client1) :

```text
debughunter@client1:~$ dig @192.168.50.11 srv-web.groupe50.lab +short
192.168.50.20
debughunter@client1:~$ dig @192.168.50.11 test.groupe50.lab +short
192.168.50.99
```

ns2 répond à la place de ns1, y compris pour l'enregistrement `test` ajouté après la mise en place du secondaire : la résolution continue de fonctionner.

---

## 9. Étape 6 : sécurisation

### 9.1 Transfert de zone protégé par une clé TSIG

La clé est générée sur ns1, protégée en lecture (`root:bind`, `640`) et copiée sur ns2 :

```bash
sudo tsig-keygen -a hmac-sha256 transfer-key | sudo tee /etc/bind/transfer-key.conf
sudo chown root:bind /etc/bind/transfer-key.conf
sudo chmod 640 /etc/bind/transfer-key.conf
scp /tmp/transfer-key.conf debughunter@192.168.50.11:/tmp/   # copie temporaire, puis suppression
```

Le contenu du fichier a la forme suivante (le secret n'est pas reproduit dans ce rapport) :

```text
key "transfer-key" {
    algorithm hmac-sha256;
    secret "********";
};
```

Configuration sur ns1 (`named.conf.options`) :

```text
include "/etc/bind/transfer-key.conf";
...
allow-transfer { key transfer-key; };
```

Configuration sur ns2 : `include "/etc/bind/transfer-key.conf";` en tête de `named.conf.options`, et dans `named.conf.local` :

```text
server 192.168.50.10 {
    keys { transfer-key; };
};
```

![ns1 : include et allow-transfer](images/6a-ns1-include-allow-transfer-tsig.png)
*Capture 6a : sur ns1, `include` de la clé et `allow-transfer { key transfer-key; };`.*

**Tests, depuis ns2 :**

```bash
dig @192.168.50.10 groupe50.lab AXFR
KEY=$(sudo awk -F'"' '/secret/{print $2}' /etc/bind/transfer-key.conf)
dig @192.168.50.10 groupe50.lab AXFR -y hmac-sha256:transfer-key:$KEY
```

![AXFR sans et avec clé](images/6b-axfr-sans-et-avec-cle-tsig.png)
*Capture 6b : sans clé, `; Transfer failed.` ; avec la clé, la zone complète est transférée (14 enregistrements, ligne `TSIG` en fin de réponse). Le secret a été masqué sur cette capture. En bas, après un nouveau changement de serial sur ns1, ns2 affiche le SOA `2026121003`, et ses journaux indiquent `transferred serial 2026121003: TSIG 'transfer-key'` suivi de `Transfer status: success`.*

Le transfert de zone n'est donc possible qu'avec la clé partagée : une simple restriction par adresse IP (que l'on peut usurper) ne suffit plus.

### 9.2 Masquer la version de BIND

Avant modification, la version est publiée :

```bash
dig @192.168.50.10 version.bind chaos txt
```

![Version avant](images/6c-version-bind-avant.png)
*Capture 6c (avant) : la réponse contient la version exacte, `9.18.39-0ubuntu0.24.04.9-Ubuntu`.*

Directive ajoutée dans le bloc `options` de ns1 et de ns2 :

```text
version "Not disclosed";
```

![Version après](images/6c-version-bind-apres.png)
*Capture 6c (après) : ns1 (`192.168.50.10`) et ns2 (`192.168.50.11`) répondent `"Not disclosed"`.*

Un attaquant ne peut plus cibler directement les failles connues d'une version précise à partir d'une simple requête DNS.

### 9.3 Filtrage du port 53 (TCP et UDP) avec UFW

Avant l'ouverture du port, les requêtes DNS depuis client1 vers ns1 expiraient alors que le `ping` fonctionnait, ce qui montrait que le pare-feu bloquait le port 53 :

```text
debughunter@client-linux:~$ dig @192.168.50.10 srv-web.groupe50.lab +short
;; communications error to 192.168.50.10#53: timed out
;; communications error to 192.168.50.10#53: timed out
;; communications error to 192.168.50.10#53: timed out
;; no servers could be reached
```

Règle ajoutée sur ns1 et sur ns2 :

```bash
sudo ufw allow from 192.168.50.0/24 to any port 53
sudo ufw status verbose
sudo ss -tulnp | grep ':53'
```

Une règle sans protocole précisé couvre à la fois **TCP et UDP**. Le DNS utilise l'UDP pour les requêtes courantes et le TCP pour les transferts de zone et les grosses réponses.

![UFW ns1 (status)](images/6d-ns1-ufw-status.png)
*Capture 6d (1/4) : sur ns1, la règle `53 ALLOW 192.168.50.0/24` vient d'être ajoutée.*

![UFW ns1 (verbose)](images/6d-ns1-ufw-status-verbose.png)
*Capture 6d (2/4) : `ufw status verbose` sur ns1 : politique par défaut `deny (incoming)` et règle `53 ALLOW IN 192.168.50.0/24`.*

![ss ns1](images/6d-ns1-ss-port53.png)
*Capture 6d (3/4) : sur ns1, `named` écoute sur `192.168.50.10:53` en UDP et en TCP.*

![UFW, ss et test sur ns2](images/6d-ns2-ufw-ss-test-lan.png)
*Capture 6d (4/4) : même configuration sur ns2 (`named` sur `192.168.50.11:53` en UDP et TCP), et requête DNS vers ns1 depuis le LAN qui renvoie `192.168.50.20`.*

Le port 53 n'est donc joignable que depuis `192.168.50.0/24`. Les autres règles visibles (Nginx, 443, 22, 5902, 6080) sont héritées de la VM de base et n'ont pas été modifiées : 22 sert à SSH ; 5902 et 6080 correspondent à VNC et noVNC.

### 9.4 Analyse des journaux

```bash
sudo rndc querylog on
dig @192.168.50.10 srv-web.groupe50.lab
sudo journalctl -u named -n 40 --no-pager | grep -i "query:"
sudo journalctl -u named --since today --no-pager | grep -i -E "denied|refused|notify|transfer|tsig"
sudo journalctl -u named --since today --no-pager | grep -i "sending notifies"
sudo journalctl -k --since today --no-pager | grep "UFW BLOCK"
sudo rndc querylog off
```

Extraits des journaux de ns1 :

```text
déc. 15 22:15:18 ns1 named[7796]: client @0x72fb852fd798 192.168.50.10#50338 (srv-web.groupe50.lab): query: srv-web.groupe50.lab IN A +E(0)K (192.168.50.10)
déc. 15 21:53:20 ns1 named[7355]: client @0x703e11306218 192.168.50.11#35517 (groupe50.lab): zone transfer 'groupe50.lab/AXFR/IN' denied
déc. 15 21:53:58 ns1 named[7355]: client @0x703e11306218 192.168.50.11#34149/key transfer-key (groupe50.lab): transfer of 'groupe50.lab/IN': AXFR started: TSIG transfer-key (serial 2026121002)
déc. 15 21:53:58 ns1 named[7355]: client @0x703e11306218 192.168.50.11#34149/key transfer-key (groupe50.lab): transfer of 'groupe50.lab/IN': AXFR ended: 1 messages, 14 records, 471 bytes, 0.003 secs (157000 bytes/sec) (serial 2026121002)
```

![sending notifies](images/6e-ns1-sending-notifies.png)
*Capture 6e : ns1 envoie les notifications (`sending notifies`) à chaque rechargement de zone ; le dernier serial notifié pour `groupe50.lab` est `2026121003`.*

| Ce que montrent les journaux | Interprétation |
|---|---|
| `query: srv-web.groupe50.lab IN A` | Chaque requête reçue est tracée (source, nom, type) quand `querylog` est activé. |
| `zone transfer ... denied` | Un transfert sans clé TSIG a été refusé, comme attendu. |
| `AXFR started: TSIG transfer-key` puis `AXFR ended` | Le transfert avec la clé est autorisé et identifié par le nom de la clé. |
| `sending notifies (serial ...)` | ns1 prévient ns2 à chaque nouveau serial. |
| `[UFW BLOCK]` | Le pare-feu journalise les paquets bloqués. Ceux observés concernent des paquets multicast (IGMP, destination `224.0.0.x`) arrivés sur `enp0s8` ; ils n'ont aucun rapport avec le DNS. |

---

## 10. Problèmes rencontrés et solutions

| Problème | Cause | Solution |
|---|---|---|
| `dig` vers ns1 : `timed out`, alors que le `ping` répond | UFW actif sans règle pour le port 53 | `ufw allow from 192.168.50.0/24 to any port 53` |
| Kea démarre mais `DHCPSRV_OPEN_SOCKET_FAIL ... Address already in use` | Le serveur `isc-dhcp-server` (hérité de la VM clonée) occupait le port 67 | `systemctl disable --now isc-dhcp-server`, puis redémarrage de Kea ; `ss -ulnp` confirme `kea-dhcp4` sur `192.168.50.5:67` |
| client1 recevait `192.168.50.15` (hors du pool Kea), avec `dhcp_server_identifier = 192.168.50.10` | `isc-dhcp-server` (`dhcpd`) hérité de la VM de base était actif sur ns1 et répondait à la place de Kea | `systemctl disable --now isc-dhcp-server` sur ns1 ; nouveau test : `dhcp_server_identifier = 192.168.50.5`, adresse `192.168.50.100` (réservation) |
| `DHCPSRV_NO_SOCKETS_OPEN` juste après l'installation de Kea | Le service tournait encore avec la configuration par défaut | `systemctl restart kea-dhcp4-server` après avoir remplacé le fichier |
| ns2 répondait comme un primaire alors qu'aucun fichier de zone n'avait été transféré | ns2 est un clone de ns1 et gardait sa configuration d'origine | Remplacement de `named.conf.local` par la déclaration `type secondary`, suppression du fichier de zone local, redémarrage |
| client1 gardait `8.8.8.8` comme DNS et une ancienne IP fixe | Ancienne connexion NetworkManager avec adresse et DNS enregistrés | Suppression de la connexion, recréation en DHCP : seuls les DNS `.10` et `.11` sont désormais reçus |
| Les VM ne démarraient pas ensemble | 10 802 Mo de RAM par VM | RAM réduite à 1 ou 2 Go par VM, démarrage sans interface, deux ou trois VM à la fois |

## 11. Limites et points d'attention

- **Test du nom court.** Le `ping srv-web` n'a pas reçu de réponse parce que srv-web était éteinte (contrainte de mémoire). Seule la résolution de nom est démontrée.
- **Règles UFW héritées.** Les règles Nginx, 443, 5902 et 6080 viennent de la VM de base et ont été conservées.
- **Démarrage de noVNC.** `vncserver` et `websockify` doivent être relancés à la main après un redémarrage de srv-web (ils ne sont pas déclarés comme services systemd).

## 12. Conclusion

L'infrastructure DNS demandée est en place et testée : cache récursif avec redirecteur et ACL, zones directe et inverse, distribution du DNS et du domaine par Kea, secondaire ns2 synchronisé par `notify` et capable de répondre quand ns1 est arrêtée. La sécurisation est assurée par une clé TSIG pour les transferts, la version de BIND masquée, le port 53 filtré (TCP et UDP) sur le LAN et l'analyse des journaux, qui confirme les refus, les transferts autorisés et les notifications.
