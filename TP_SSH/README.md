<div align="center">

<table>
  <tr>
    <td align="center" width="140"><img src="assets/ucad.png" alt="Logo UCAD" width="110"></td>
    <td align="center">
      <b>Université Cheikh Anta Diop de Dakar</b><br>
      <b>École Supérieure Polytechnique</b><br>
      Département Génie Informatique<br>
      <sub>L3 GLSIA — Services Réseaux Avancés</sub>
    </td>
    <td align="center" width="140"><img src="assets/esp.png" alt="Logo ESP" width="105"></td>
  </tr>
</table>

# TP : Mise en place du protocole SSH

**Connexion à distance, authentification par clés et tunnels SSH (HTTP & MariaDB)**

![Serveur](https://img.shields.io/badge/Serveur-Ubuntu%2024.04.3%20LTS-E95420?logo=ubuntu&logoColor=white)
![Client](https://img.shields.io/badge/Client-Windows-0078D6?logo=windows&logoColor=white)
![OpenSSH](https://img.shields.io/badge/OpenSSH-9.6p1-2E8B57)
![Apache](https://img.shields.io/badge/Apache-2-D22128?logo=apache&logoColor=white)
![MariaDB](https://img.shields.io/badge/MariaDB-10.11.14-003545?logo=mariadb&logoColor=white)

| Réalisé par | Sous la direction de | Année universitaire | Date |
|:---:|:---:|:---:|:---:|
| **Mohamed Aboubacar AW**<br>**Moussa Ndioukh Faye** | **Dr. GUEYE** | 2026 – 2027 | 19 novembre 2026 |

</div>

---

Version PDF du rapport : [rapport_reseau_MohamedAboubacarAw_ET_MamadouDIA.pdf](rapport_reseau_MohamedAboubacarAw_ET_MamadouDIA.pdf)

---

## Sommaire

- [Note préliminaire : organisation du travail en binôme](#note-préliminaire--organisation-du-travail-en-binôme)
- [1. Objectif](#1-objectif)
- [2. Environnement de travail](#2-environnement-de-travail)
- [3. Étape 1 : Installation de SSH](#3-étape-1--installation-de-ssh)
- [4. Étape 2 : Connexion SSH depuis le client](#4-étape-2--connexion-ssh-depuis-le-client)
- [5. Étape 3 : Configuration des clés SSH](#5-étape-3--configuration-des-clés-ssh)
- [6. Étape 4 : Tunnel SSH en ligne de commande](#6-étape-4--tunnel-ssh-en-ligne-de-commande)
- [7. Conclusion](#7-conclusion)

---

## Note préliminaire : organisation du travail en binôme

Ce TP est prévu pour être réalisé en binôme, avec des machines reliées entre elles sur un même réseau. Les deux membres du binôme, Mohamed Aboubacar Aw et Mamadou Dia, n'habitent pas ensemble et ne sont donc pas sur le même réseau local : il n'était pas possible de connecter nos machines l'une à l'autre.

Nous avons donc procédé de la manière suivante :

- Chacun a réalisé l'ensemble du TP de son côté, sur son propre environnement (une machine virtuelle Ubuntu et un poste Windows), en exécutant lui-même toutes les commandes et tous les tests demandés.
- Nous avons travaillé en même temps, en visioconférence sur Meet. Lorsque l'un de nous rencontrait une difficulté, l'autre l'aidait à la résoudre, et nous avons comparé nos résultats à chaque étape.
- Pour remplacer la seconde machine Linux, chacun a cloné sa machine virtuelle et l'a utilisée comme client Linux.
- Les captures d'écran et les adresses IP présentées dans ce rapport proviennent de l'environnement de Mohamed Aboubacar Aw. Les adresses de Mamadou Dia sont différentes, mais les étapes, les commandes et les résultats sont identiques.

---

## 1. Objectif

Comprendre comment utiliser SSH pour sécuriser l'accès à une machine distante : installation du serveur, connexion d'un client, authentification par clés et tunnel SSH.

---

## 2. Environnement de travail

| Machine | Système | Adresse IP | Utilisateur |
|---|---|---|---|
| Serveur SSH (VM VirtualBox) | Ubuntu 24.04.3 LTS | 192.168.50.254 | debughunter |
| Client Windows (PC physique) | Windows | 192.168.50.100 | HP |
| Client Linux (clone de la VM) | Ubuntu 24.04.3 LTS | 192.168.50.200 | debughunter |

Remarque : n'ayant pas de seconde machine Linux, le client Linux est un clone de la VM serveur (nouvelle adresse MAC, nouvelle adresse IP, nom d'hôte client-linux).

---

## 3. Étape 1 : Installation de SSH

Installation du serveur OpenSSH sur la machine Linux (serveur) :

```bash
sudo apt update
sudo apt install openssh-server
sudo systemctl enable ssh
sudo systemctl start ssh
```

Vérifications effectuées :

```bash
apt policy openssh-server
service ssh status
netstat -anp | grep -w 22
```

<p align="center"><img src="captures/01_installation_ssh.png" alt="Figure 1" width="800"></p>
<p align="center"><i>Figure 1 – Installation et vérification du serveur OpenSSH</i></p>

Le paquet openssh-server est installé (version 9.6p1), le service ssh est actif et activé au démarrage, et le port 22 est en écoute (LISTEN) en IPv4 et IPv6.

---

## 4. Étape 2 : Connexion SSH depuis le client

L'adresse IP du serveur est relevée avec la commande ip a (interface enp0s3 : 192.168.50.254). Depuis le client Windows, la connexion se fait avec :

```bash
ssh debughunter@192.168.50.254
```

À la première connexion, l'empreinte de l'hôte est acceptée (yes), puis le mot de passe de l'utilisateur est saisi.

<p align="center"><img src="captures/02_ip_a_et_connexion_windows.png" alt="Figure 2" width="800"></p>
<p align="center"><i>Figure 2 – Adresse IP du serveur et connexion depuis Windows</i></p>

À gauche, adresse IP du serveur (ip a). À droite, connexion du client Windows au serveur SSH : le prompt debughunter@debughunter-VirtualBox s'affiche.

---

## 5. Étape 3 : Configuration des clés SSH

### 5.1 Génération de la paire de clés sur le serveur

```bash
ssh-keygen -t rsa
ls -a
cd .ssh/
ls
```

La paire de clés est créée dans /home/debughunter/.ssh : id_rsa (clé privée) et id_rsa.pub (clé publique). Le dossier .ssh est visible avec ls -a.

<p align="center"><img src="captures/03_ssh_keygen.png" alt="Figure 3" width="800"></p>
<p align="center"><i>Figure 3 – Génération de la paire de clés RSA 3072 bits, vérification du dossier .ssh et de son contenu (id_rsa et id_rsa.pub)</i></p>

### 5.2 Copie de la clé publique du serveur vers le client Linux

```bash
ping -c 4 192.168.50.200
cd ~/.ssh
scp id_rsa.pub debughunter@192.168.50.200:/home/debughunter
```

Le client Linux (192.168.50.200) répond au ping, puis la clé publique est envoyée dans son répertoire /home. Le mot de passe n'est demandé qu'une seule fois, pour le scp.

<p align="center"><img src="captures/04_ping_et_scp.png" alt="Figure 4" width="800"></p>
<p align="center"><i>Figure 4 – Test de connectivité (0 % de perte) puis envoi de id_rsa.pub vers le client Linux (transfert à 100 %)</i></p>

### 5.3 Test de connexion sans mot de passe

```bash
ssh debughunter@192.168.50.200
```

<p align="center"><img src="captures/05_connexion_sans_mot_de_passe.png" alt="Figure 5" width="800"></p>
<p align="center"><i>Figure 5 – Connexion du serveur au client Linux sans saisie de mot de passe</i></p>

Le prompt devient debughunter@client-linux.

Vérification de la présence de la clé publique sur le client :

```bash
ls ~
```

<p align="center"><img src="captures/06_ls_client.png" alt="Figure 6" width="800"></p>
<p align="center"><i>Figure 6 – Le fichier id_rsa.pub est présent dans le répertoire home du client Linux</i></p>

---

## 6. Étape 4 : Tunnel SSH en ligne de commande

Le principe est d'établir un tunnel SSH entre un client et un serveur afin de faire transiter un autre protocole (HTTP, MySQL, FTP...) à travers le port SSH. Les services de test sont installés sur le serveur :

```bash
sudo apt install apache2 mariadb-server
sudo systemctl status apache2
sudo systemctl enable --now mariadb
sudo systemctl status mariadb
```

<p align="center"><img src="captures/07_services_apache_mariadb.png" alt="Figure 7" width="800"></p>
<p align="center"><i>Figure 7 – Les services Apache2 et MariaDB 10.11.14 sont actifs (active (running)) sur le serveur</i></p>

### 6.1 Tunnel vers le serveur web

Le port local 1024 du client est relié au port 80 du serveur :

```bash
ssh -L 1024:127.0.0.1:80 debughunter@192.168.50.254
```

<p align="center"><img src="captures/08_tunnel_web.png" alt="Figure 8" width="800"></p>
<p align="center"><i>Figure 8 – Création du tunnel SSH (port local 1024 vers le port 80 du serveur)</i></p>

Le navigateur du client accède à la page web du serveur via l'adresse http://127.0.0.1:1024.

<p align="center"><img src="captures/09_page_web_tunnel.png" alt="Figure 9" width="800"></p>
<p align="center"><i>Figure 9 – La page web du serveur est affichée dans le navigateur via le tunnel (127.0.0.1:1024)</i></p>

### 6.2 Tunnel vers la base de données

Le port local 1024 est cette fois relié au port 3306 (MariaDB) du serveur. Un utilisateur testuser a été créé dans MariaDB pour le test :

```bash
sudo mariadb
```

```sql
CREATE USER 'testuser'@'localhost' IDENTIFIED BY '********';
GRANT ALL PRIVILEGES ON *.* TO 'testuser'@'localhost';
FLUSH PRIVILEGES;
```

```bash
ssh -L 1024:127.0.0.1:3306 debughunter@192.168.50.254
```

<p align="center"><img src="captures/10_tunnel_mariadb.png" alt="Figure 10" width="800"></p>
<p align="center"><i>Figure 10 – Création du tunnel SSH (port local 1024 vers le port 3306 de MariaDB)</i></p>

Le client Windows utilise HeidiSQL avec les paramètres : hôte 127.0.0.1, utilisateur testuser, port 1024.

<p align="center"><img src="captures/11_heidisql_connecte.png" alt="Figure 11" width="800"></p>
<p align="center"><i>Figure 11 – HeidiSQL connecté à MariaDB 10.11.14 à travers le tunnel SSH</i></p>

Les 4 bases de données du serveur sont listées.

<p align="center"><img src="captures/12_show_databases.png" alt="Figure 12" width="800"></p>
<p align="center"><i>Figure 12 – Exécution de la requête SHOW DATABASES; depuis HeidiSQL</i></p>

Le résultat confirme l'accès à la base de données distante par le tunnel.

---

## 7. Conclusion

Ce TP a permis d'installer et de vérifier un serveur SSH, de s'y connecter depuis un client Windows, de mettre en place l'authentification par clés entre deux machines Linux, et de créer des tunnels SSH pour accéder à un serveur web et à une base de données MariaDB à travers le port 22.

---

<div align="center">
<sub>ESP / UCAD — L3 GLSIA · Services Réseaux Avancés · 2026 – 2027</sub>
</div>
