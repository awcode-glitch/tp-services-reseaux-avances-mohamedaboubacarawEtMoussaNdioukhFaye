# Configuration et utilisation de VNC et noVNC

**DGI-ESP | L3 GLSI | Année 2026-2027**

**Module :** Services Réseaux Avancés
**Enseignant :** Dr GUEYE
**Réalisé par :** Mohamed Aboubacar Aw et Moussa Ndioukh Faye
**Date :** 25 novembre 2026

---

## Sommaire

1. [Introduction et objectifs](#1-introduction-et-objectifs)
2. [Environnement de travail](#2-environnement-de-travail)
3. [Architecture](#3-architecture)
4. [TP VNC](#4-tp-vnc)
   - [Partie 1 : installation et configuration du serveur VNC](#41-partie-1--installation-et-configuration-du-serveur-vnc)
   - [Partie 2 : connexion depuis une machine cliente](#42-partie-2--connexion-depuis-une-machine-cliente)
   - [Partie 3 : sécurisation avec un tunnel SSH](#43-partie-3--sécurisation-avec-un-tunnel-ssh)
5. [TP noVNC](#5-tp-novnc)
6. [Problèmes rencontrés et solutions](#6-problèmes-rencontrés-et-solutions)
7. [Conclusion](#7-conclusion)

---

## 1. Introduction et objectifs

VNC (Virtual Network Computing) permet de prendre le contrôle à distance du bureau graphique d'une machine. Il repose sur le protocole RFB : le serveur envoie l'image de l'écran au client, et le client renvoie les actions du clavier et de la souris. Par défaut, ce protocole n'est pas chiffré, d'où l'intérêt de le faire passer dans un tunnel SSH.

noVNC est un client VNC écrit en HTML5 et JavaScript : il permet d'accéder au bureau distant depuis un navigateur web, sans installer de logiciel. Il s'appuie sur websockify, qui fait le lien entre le navigateur (WebSocket) et le serveur VNC (TCP).

Les objectifs de ce TP sont les suivants :

- installer et configurer un serveur VNC (TigerVNC) avec le bureau XFCE sur une machine Linux ;
- se connecter depuis un client Windows (RealVNC Viewer) en connexion directe ;
- sécuriser la connexion VNC avec un tunnel SSH ;
- mettre en place noVNC pour accéder au bureau depuis un navigateur, puis sécuriser cet accès avec un tunnel SSH ;
- vérifier que les services redémarrent automatiquement (systemd).

Ce TP a été fait en binôme, sur une seule machine : nous avons réalisé toutes les étapes ensemble sur la même VM et le même poste Windows.

## 2. Environnement de travail

| Machine | Système | Utilisateur | Rôle |
|---|---|---|---|
| Serveur : VM VirtualBox (debughunter-VirtualBox) | Ubuntu 24.04 | debughunter | Serveur VNC, SSH, noVNC |
| Client : PC physique | Windows | HP | RealVNC Viewer, navigateur, client SSH |

Logiciels utilisés : TigerVNC 1.13.1 (serveur), XFCE 4.18 (bureau), RealVNC Connect 3.5.0 (client Windows), noVNC (cloné depuis GitHub), websockify et OpenSSH.

### 2.1 Adresses IP utilisées

Nous avons travaillé sur deux réseaux différents (changement de réseau en cours de TP). Les adresses IP des captures varient donc selon les étapes. Cela n'a aucun impact sur le fonctionnement : les ports (5902, 22, 6080) et le principe du tunnel restent identiques.

| Réseau | IP du PC Windows | IP de la VM | Utilisé pour |
|---|---|---|---|
| Ethernet, VM en accès par pont (enp0s3) | 192.168.50.100 | 192.168.50.254 | Partie 2 VNC, test après redémarrage |
| Wi-Fi (enp0s8) | 10.7.2.226 | 10.7.25.176 | Partie 3 VNC, noVNC |

![Figure 1 : Adresses IP de la VM (commande ip a)](captures/fig01.png)

*Figure 1 : Adresses IP de la VM (commande ip a)*

### 2.2 Display :2 à la place de :1

Le sujet utilise le display :1 (port 5901). Dans notre VM, le display :1 était déjà occupé par la session graphique (message « A X11 server is already running for display :1 »). Nous avons donc utilisé le display :2, soit le port 5902 (5900 + 2). Toutes les commandes du sujet ont été adaptées en remplaçant :1 par :2 et 5901 par 5902.

### 2.3 Numérotation du sujet noVNC

Le sujet noVNC passe de l'étape 3 à l'étape 5 (il n'y a pas d'étape 4). Nous avons gardé cette numérotation.

## 3. Architecture

Le schéma ci-dessous résume les trois modes d'accès réalisés : connexion VNC directe, connexion VNC dans un tunnel SSH, et accès noVNC par navigateur dans un tunnel SSH.

![Schéma : architecture des accès VNC et noVNC](captures/architecture.png)

*Schéma : architecture des accès VNC et noVNC*

## 4. TP VNC

### 4.1 Partie 1 : installation et configuration du serveur VNC

#### Étapes 1 à 3 : mise à jour, TigerVNC et XFCE

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install tigervnc-standalone-server -y
sudo apt install xfce4 xfce4-goodies -y
```

TigerVNC et XFCE étaient déjà installés sur la machine (message « est déjà la version la plus récente »).

#### Étape 4 : initialisation du serveur VNC

```bash
vncserver :2
```

La commande demande de définir le mot de passe VNC. Le serveur annonce « on port 5902 for display :2 », ce qui confirme la règle port = 5900 + numéro du display.

![Figure 2 : Premier lancement de vncserver :2 (port 5902)](captures/fig02.png)

*Figure 2 : Premier lancement de vncserver :2 (port 5902)*

#### Étape 5 : arrêt du serveur

```bash
vncserver -kill :2
```

![Figure 3 : Arrêt du serveur VNC (Killing Xtigervnc ... success!)](captures/fig03.png)

*Figure 3 : Arrêt du serveur VNC (Killing Xtigervnc ... success!)*

#### Étape 6 : personnalisation du fichier xstartup

Le sujet demande d'ajouter ces trois lignes dans ~/.vnc/xstartup :

![Figure 4 : Fichier xstartup avec les lignes du sujet](captures/fig04.png)

*Figure 4 : Fichier xstartup avec les lignes du sujet*

Avec ces trois lignes, XFCE ne démarrait pas correctement dans la session VNC, à cause de la session GNOME déjà ouverte sur la VM. Nous avons d'abord adapté le fichier avec dbus-launch :

![Figure 5 : Fichier xstartup adapté (unset des variables de session et dbus-launch)](captures/fig05.png)

*Figure 5 : Fichier xstartup adapté (unset des variables de session et dbus-launch)*

Le résultat était encore un écran noir côté client : la session de XFCE héritait de l'environnement Wayland de GNOME. La version finale du fichier lance donc les composants de XFCE directement et force X11 :

```bash
#!/bin/bash
unset SESSION_MANAGER
unset DBUS_SESSION_BUS_ADDRESS
unset WAYLAND_DISPLAY
export XDG_SESSION_TYPE=x11
export GDK_BACKEND=x11
export XDG_CURRENT_DESKTOP=XFCE
xrdb $HOME/.Xresources
exec dbus-launch --exit-with-session bash -c "xfwm4 --replace & sleep 1; xfdesktop & xfce4-panel & exec xfce4-terminal"
```

Le script est rendu exécutable :

```bash
chmod +x ~/.vnc/xstartup
```

![Figure 6 : chmod +x sur le fichier xstartup](captures/fig06.png)

*Figure 6 : chmod +x sur le fichier xstartup*

#### Étape 7 : relance du serveur VNC

```bash
vncserver :2
```

![Figure 7 : Relance de vncserver :2](captures/fig07.png)

*Figure 7 : Relance de vncserver :2*

### 4.2 Partie 2 : connexion depuis une machine cliente

Le client utilisé est RealVNC Viewer (installeur RealVNC Connect 3.5.0 pour Windows). Aucun compte n'est nécessaire pour se connecter par adresse IP.

Pour autoriser la connexion directe depuis un autre poste, le serveur VNC doit écouter sur le réseau : nous avons mis `localhost=no` dans ~/.vnc/config (la VM est en accès par pont) et ouvert le port 5902 dans le pare-feu. La joignabilité du port a été vérifiée depuis PowerShell, avec le résultat `TcpTestSucceeded : True` :

```bash
sudo ufw allow 5902/tcp

# sur Windows (PowerShell)
Test-NetConnection 192.168.50.254 -Port 5902
```

Dans RealVNC Viewer, l'adresse saisie est `192.168.50.254:2` (adresse de la VM, display 2), puis le mot de passe VNC. Le bureau XFCE de la VM s'affiche. Une commande `ip a` lancée dans le terminal XFCE montre l'adresse 192.168.50.254, ce qui prouve que nous contrôlons bien la VM.

![Figure 8 : Terminal XFCE dans RealVNC : ip a | grep "inet " (192.168.50.254)](captures/fig08.png)

*Figure 8 : Terminal XFCE dans RealVNC : ip a | grep "inet " (192.168.50.254)*

### 4.3 Partie 3 : sécurisation avec un tunnel SSH

Le serveur OpenSSH était déjà installé et validé lors du TP SSH précédent (service actif, port 22 en écoute).

#### Étape 1 : tunnel SSH

Pour que le tunnel soit la seule voie d'accès, le serveur VNC est configuré pour n'écouter qu'en local (`localhost=yes` dans ~/.vnc/config), puis relancé avec `vncserver -kill :2` et `vncserver :2`. Le port 5902 n'est alors visible que sur 127.0.0.1. Le tunnel est ouvert sur le poste client (PowerShell) et la fenêtre reste ouverte pendant toute la session :

```bash
ssh -L 5902:localhost:5902 debughunter@10.7.25.176
```

Le premier 5902 est le port ouvert sur le poste Windows (entrée du tunnel). Le second « localhost:5902 » est la destination vue depuis la VM, c'est-à-dire son propre port 5902. SSH chiffre le trafic jusqu'au port 22 de la VM, puis le remet au serveur VNC.

#### Étape 2 : connexion via le tunnel

Dans RealVNC Viewer, on se connecte à `localhost:5902` (et non à l'adresse IP de la VM). RealVNC affiche l'avertissement « Unencrypted connection » : c'est normal, car RealVNC ne voit pas que SSH chiffre le tunnel. Après un clic sur Continue et la saisie du mot de passe VNC, le bureau s'affiche.

![Figure 9 : Bureau XFCE affiché via localhost:5902](captures/fig09.png)

*Figure 9 : Bureau XFCE affiché via localhost:5902*

![Figure 10 : Terminal XFCE via le tunnel (ip a : IP 10.7.25.176)](captures/fig10.png)

*Figure 10 : Terminal XFCE via le tunnel (ip a : IP 10.7.25.176)*

#### Étape 3 : vérification du chiffrement

Dans le terminal XFCE affiché dans RealVNC, le journal d'authentification SSH montre la connexion acceptée depuis le poste Windows (10.7.2.226) :

```bash
sudo tail -n 20 /var/log/auth.log | grep sshd
```

![Figure 11 : auth.log : Accepted password for debughunter from 10.7.2.226](captures/fig11.png)

*Figure 11 : auth.log : Accepted password for debughunter from 10.7.2.226*

#### Comparaison : connexion directe et tunnel SSH

| Critère | Connexion directe (Partie 2) | Tunnel SSH (Partie 3) |
|---|---|---|
| Adresse saisie dans le client | IP_VM:2 | localhost:5902 |
| Port exposé sur le réseau | 5902 | 22 seulement |
| Chiffrement | Aucun (VNC en clair) | Chiffré par SSH |
| Authentification | Mot de passe VNC | Mot de passe SSH puis mot de passe VNC |
| Écoute du serveur VNC | Toutes interfaces (localhost=no) | Local uniquement (localhost=yes) |

## 5. TP noVNC

### Étape 1 : installation de noVNC et de websockify

```bash
sudo apt install git python3-pip -y
cd /opt
sudo git clone https://github.com/novnc/noVNC.git
cd /opt/noVNC
ls
```

![Figure 12 : git clone de noVNC et contenu du dossier /opt/noVNC](captures/fig12.png)

*Figure 12 : git clone de noVNC et contenu du dossier /opt/noVNC*

Le sujet propose pip3 pour installer websockify. Sur Ubuntu 24.04, pip refuse l'installation système (erreur « externally-managed-environment »). Nous avons utilisé le paquet Ubuntu :

```bash
sudo apt install websockify -y
```

![Figure 13 : Installation de websockify avec apt](captures/fig13.png)

*Figure 13 : Installation de websockify avec apt*

### Étape 2 : configuration du serveur VNC

La session VNC (display :2) et le fichier xstartup avaient déjà été configurés dans le TP VNC (Partie 1). En relançant la commande, le système confirme que la session tourne déjà :

![Figure 14 : vncserver :2 : la session est déjà active](captures/fig14.png)

*Figure 14 : vncserver :2 : la session est déjà active*

### Étape 3 : lancement de noVNC et accès par le navigateur

#### 3.1 Lancement de websockify via novnc_proxy

```bash
cd /opt/noVNC
./utils/novnc_proxy --vnc localhost:5902
```

novnc_proxy lance websockify, qui écoute sur le port 6080 et redirige vers le serveur VNC (localhost:5902). Le port 6080 a été ouvert dans le pare-feu (`sudo ufw allow 6080/tcp`) et testé depuis Windows avec Test-NetConnection (`TcpTestSucceeded : True`).

![Figure 15 : Sortie de novnc_proxy (proxy sur le port 6080)](captures/fig15.png)

*Figure 15 : Sortie de novnc_proxy (proxy sur le port 6080)*

#### 3.2 Accès à noVNC via le navigateur

Dans le navigateur : `http://10.7.25.176:6080/vnc.html`. Après un clic sur Connecter et la saisie du mot de passe VNC, le bureau XFCE s'affiche dans la page web. Le navigateur indique « Non sécurisé », car cet accès direct est en HTTP, sans chiffrement.

![Figure 16 : Bureau XFCE dans le navigateur (accès direct, http://10.7.25.176:6080)](captures/fig16.png)

*Figure 16 : Bureau XFCE dans le navigateur (accès direct, http://10.7.25.176:6080)*

### Étape 5 : sécurisation avec un tunnel SSH

Sur le poste client, le tunnel est ouvert vers le port 6080 :

```bash
ssh -L 6080:localhost:6080 debughunter@10.7.25.176
```

![Figure 17 : Tunnel SSH vers le port 6080](captures/fig17.png)

*Figure 17 : Tunnel SSH vers le port 6080*

Le navigateur accède ensuite à `http://localhost:6080/vnc.html` : le trafic passe par le tunnel SSH chiffré, et le navigateur n'affiche plus d'avertissement « Non sécurisé ».

![Figure 18 : Bureau noVNC via localhost:6080](captures/fig18.png)

*Figure 18 : Bureau noVNC via localhost:6080*

### Étape 6 : tests et vérification

#### 6.1 Connexion VNC

La connexion depuis le navigateur a été validée aux étapes 3 et 5. Un test d'interaction a été fait dans le bureau noVNC, ouvert via le tunnel SSH (localhost:6080) : nous avons ouvert un terminal et lancé quelques commandes. La lecture du journal /var/log/auth.log montre la connexion SSH acceptée depuis le poste Windows (10.7.2.226), ce qui confirme que la session noVNC passe bien par le tunnel.

![Figure 19 : Terminal dans le bureau noVNC (localhost:6080) : lecture de auth.log et commande ls](captures/fig19.png)

*Figure 19 : Terminal dans le bureau noVNC (localhost:6080) : lecture de auth.log et commande ls*

#### 6.2 Stabilité du service : démarrage automatique

Pour que VNC et noVNC démarrent seuls au redémarrage, deux services systemd ont été créés : `vncserver@.service` (session VNC) et `novnc.service` (proxy noVNC).

Fichier /etc/systemd/system/vncserver@.service :

```ini
[Unit]
Description=TigerVNC server on display %i
After=network.target

[Service]
Type=forking
User=debughunter
Group=debughunter
WorkingDirectory=/home/debughunter
ExecStartPre=-/usr/bin/vncserver -kill :%i
ExecStart=/usr/bin/vncserver :%i
ExecStop=/usr/bin/vncserver -kill :%i
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
```

Fichier /etc/systemd/system/novnc.service :

```ini
[Unit]
Description=noVNC web proxy
After=network.target vncserver@2.service
Wants=vncserver@2.service

[Service]
Type=simple
ExecStart=/opt/noVNC/utils/novnc_proxy --vnc localhost:5902
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
```

Activation des services :

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now vncserver@2.service
sudo systemctl enable --now novnc.service
systemctl status vncserver@2 novnc --no-pager
ss -tln | grep -E '5902|6080'
```

Le contenu des deux fichiers de service, vérifié avec la commande cat :

![Figure 20 : Fichiers vncserver@.service et novnc.service](captures/fig20.png)

*Figure 20 : Fichiers vncserver@.service et novnc.service*

Une fois les services activés, systemctl status confirme que vncserver@2 et novnc sont en « active (running) », et la commande ss montre les ports en écoute : 6080 (noVNC) sur toutes les interfaces, et 5902 (VNC) seulement sur 127.0.0.1 et ::1.

![Figure 21 : État des services vncserver@2 et novnc (active running) et ports 5902 et 6080 en écoute](captures/fig21.png)

*Figure 21 : État des services vncserver@2 et novnc (active running) et ports 5902 et 6080 en écoute*

Test du redémarrage : la VM est redémarrée (`sudo reboot`), sans relancer aucun service à la main. La capture suivante, prise après le redémarrage, montre que le service vncserver@2 est actif depuis 23:05:12, c'est-à-dire depuis le démarrage de la machine. La ligne ExecStartPre en « status=1/FAILURE » est normale : c'est la commande `vncserver -kill :2`, qui échoue parce qu'aucune session n'existe encore au démarrage (le signe « - » devant la commande dans le fichier de service ignore cette erreur). Après le redémarrage, la VM a retrouvé son adresse du réseau en accès par pont (192.168.50.254).

![Figure 22 : Après le redémarrage : ip a et état du service vncserver@2 (active running depuis 23:05:12)](captures/fig22.png)

*Figure 22 : Après le redémarrage : ip a et état du service vncserver@2 (active running depuis 23:05:12)*

Le service novnc est lui aussi reparti tout seul, démarré à la même heure. La commande ss montre que le port 6080 (noVNC) écoute sur toutes les interfaces, alors que le port 5902 (VNC) n'écoute qu'en local, sur 127.0.0.1.

![Figure 23 : Après le redémarrage : état du service novnc et ports 5902 et 6080 en écoute](captures/fig23.png)

*Figure 23 : Après le redémarrage : état du service novnc et ports 5902 et 6080 en écoute*

Depuis Windows, le port 6080 de la VM est joignable (`TcpTestSucceeded : True`), puis le bureau s'affiche dans le navigateur sur `http://192.168.50.254:6080/vnc.html`, sans avoir rien relancé à la main. Le navigateur indique « Non sécurisé », car cet accès direct est en HTTP, sans tunnel SSH.

![Figure 24 : Test-NetConnection vers 192.168.50.254 sur le port 6080 : TcpTestSucceeded True](captures/fig24.png)

*Figure 24 : Test-NetConnection vers 192.168.50.254 sur le port 6080 : TcpTestSucceeded True*

![Figure 25 : Reconnexion à noVNC après le redémarrage (http://192.168.50.254:6080/vnc.html)](captures/fig25.png)

*Figure 25 : Reconnexion à noVNC après le redémarrage (http://192.168.50.254:6080/vnc.html)*

#### 6.3 Questions de réflexion

**1. Quelle est l'utilité de websockify dans l'architecture de noVNC ?**

Un navigateur ne sait pas ouvrir de connexion TCP brute : il ne gère que HTTP et WebSocket. Or le protocole VNC (RFB) fonctionne sur TCP. Websockify est la passerelle : il reçoit les connexions WebSocket du navigateur (port 6080) et les convertit en TCP vers le serveur VNC (port 5902), et inversement. Il sert aussi les fichiers web de noVNC. Sans lui, la page noVNC (simple JavaScript) ne pourrait pas communiquer avec le serveur VNC.

**2. Quelles sont les différences entre noVNC et les autres clients VNC standards ?**

| Critère | noVNC | Client natif (RealVNC, TigerVNC) |
|---|---|---|
| Installation | Aucune, un navigateur suffit | Logiciel à installer |
| Protocole côté client | HTTP et WebSocket (port 6080) | RFB direct (port 59xx) |
| Intermédiaire | Websockify obligatoire | Aucun |
| Technologie | HTML5 / JavaScript | Application native |

**3. Quels sont les avantages et inconvénients de noVNC par rapport à une application VNC native ?**

**Avantages :** aucun logiciel à installer, multiplateforme (PC, tablette, téléphone), pratique pour un accès ponctuel, déploiement rapide, et passage facile dans les pare-feux qui autorisent le web.

**Inconvénients :** performances plus faibles (JavaScript, moins d'optimisations), fonctionnalités limitées (transfert de fichiers, audio, presse-papiers), un composant supplémentaire à maintenir (websockify), et trafic en clair en HTTP sans HTTPS ni tunnel SSH.

## 6. Problèmes rencontrés et solutions

| Problème | Cause | Solution |
|---|---|---|
| Invalid geometry 1920×1080 au lancement de vncserver | Le fichier ~/.vnc/config contenait le caractère × (symbole Unicode) au lieu de la lettre x | Remplacement par la lettre x : `sed -i 's/×/x/g' ~/.vnc/config` |
| A X11 server is already running for display :1 | Le display :1 était déjà utilisé par la session graphique de la VM (log : « Cannot establish any listening sockets ») | Utilisation du display :2, donc du port 5902 |
| Le serveur VNC s'arrêtait juste après son lancement | La session XFCE démarrée par défaut (session=xfce) se terminait aussitôt à côté de GNOME | Création du fichier xstartup avec dbus-launch |
| Écran noir dans RealVNC | XFCE héritait de la session Wayland de GNOME et xfce4-session restait bloqué | xstartup avec unset WAYLAND_DISPLAY, XDG_SESSION_TYPE=x11 et lancement direct de xfwm4, xfdesktop et xfce4-panel |
| Délai d'attente dépassé sur le port 5902 (Test-NetConnection False) | Serveur VNC à l'écoute en local seulement (localhost=yes) et pare-feu | localhost=no pour la Partie 2, et `sudo ufw allow 5902/tcp` |
| Connexion SSH en timeout (port 22) puis changement d'IP | La carte en accès par pont (enp0s3) avait perdu son adresse après un changement de réseau | Utilisation de l'adresse de l'autre carte (10.7.25.176) sur le nouveau réseau, puis retour au réseau d'origine |
| pip3 install websockify refusé | Ubuntu 24.04 : environnement Python géré par le système (externally-managed-environment) | `sudo apt install websockify` |
| novnc.service en échec (Port 6080 in use) | Un novnc_proxy lancé à la main occupait déjà le port 6080 | `pkill -f websockify` puis `systemctl restart novnc.service` |

## 7. Conclusion

Ce TP nous a permis de mettre en place une solution complète de prise de contrôle à distance sous Linux. Un serveur TigerVNC avec le bureau XFCE a été configuré, puis utilisé en connexion directe depuis un client RealVNC. Cette connexion a ensuite été sécurisée par un tunnel SSH : le serveur VNC n'écoute plus qu'en local, et le seul accès possible passe par le port 22, chiffré.

noVNC et websockify ont ensuite permis d'accéder au même bureau depuis un simple navigateur, sans installer de logiciel client, là aussi dans un tunnel SSH. Enfin, des services systemd garantissent que VNC et noVNC redémarrent automatiquement avec la machine.

Les difficultés rencontrées (display déjà occupé, XFCE en conflit avec la session GNOME/Wayland, changement de réseau, port déjà utilisé) ont été résolues en lisant les journaux et les messages d'erreur, ce qui nous a appris à dépanner des services réseau sous Linux.
