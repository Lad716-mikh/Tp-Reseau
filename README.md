# Travaux Pratiques — Services Réseaux Avancés (Administration à Distance)

**Établissement :** École Supérieure Polytechnique (ESP) — Département Génie Informatique (DGI)  
**Filière :** Licence 3 — Génie Logiciel et Systèmes d'Information (L3 GLSI-B)  
**Année universitaire :** 2026–2027  
**Encadrant :** Dr. GUEYE  
**Binôme :**
- Boji Mikhaël Mboungou
- Marlyatou Diallo

---

## Présentation du dépôt

Ce dépôt regroupe les comptes-rendus détaillés et les captures d'exécution des travaux pratiques consacrés à la mise en place, l'administration et la sécurisation de services d'accès à distance entre environnements **Windows 11** et **Linux (Ubuntu 22.04 LTS / Debian 12)** sous **VirtualBox**.

---

## Contenu du dépôt

| N° | Thème du TP | Technologies & Protocoles | Rapport PDF |
| :- | :--- | :--- | :--- |
| **01** | **Mise en place et sécurisation du protocole SSH** | OpenSSH, clés RSA (`ssh-keygen`), `scp`, tunnels locaux (`ssh -L`), Apache2, MariaDB | [Rapport_TP_SSH.pdf](./Rapport_TP_SSH.pdf) |
| **02** | **Configuration et utilisation de RDP** | Remote Desktop Protocol (TCP 3389), Bureau à distance Windows, Remmina, VirtualBox VRDP | [Rapport_TP_RDP.pdf](./Rapport_TP_RDP.pdf) |
| **03** | **Configuration de VNC avec tunnel SSH** | TigerVNC (port 5902), environnement XFCE4, redirection NAT & chiffrement par tunnel SSH | [Rapport_TP_VNC.pdf](./Rapport_TP_VNC.pdf) |

---

## Résumé des manipulations réalisées

### 1. TP SSH — Administration sécurisée et tunnels (`Rapport_TP_SSH.pdf`)
- **Serveur & Réseau :** Installation et vérification d'OpenSSH (`sshd` sur le port TCP `22`) sur Ubuntu 22.04.5 LTS via un réseau privé hôte VirtualBox (`192.168.216.3`).
- **Authentification forte :** Génération d'une paire de clés RSA 3072 bits (`ssh-keygen -t rsa`), transfert de la clé publique via `scp` et configuration de `~/.ssh/authorized_keys` (`chmod 700` / `600`).
- **Tunnels chiffrés (`ssh -L`) :** Redirection de ports locaux depuis Windows vers les services internes du serveur Ubuntu :
  - `127.0.0.1:1024` $\rightarrow$ Serveur Web **Apache2** (`127.0.0.1:80`).
  - `127.0.0.1:3307` $\rightarrow$ Base de données **MariaDB** (`127.0.0.1:3306`).

### 2. TP RDP — Bureau à distance multi-plateforme (`Rapport_TP_RDP.pdf`)
- **Serveur Windows 11 Pro :** Activation du service Bureau à distance, création et autorisation des comptes utilisateurs locaux (`lusrmgr.msc`), et vérification des règles entrantes du pare-feu Windows Defender (port TCP `3389`).
- **Clients RDP :** Connexion distante depuis un poste client Windows (`mstsc`) et depuis Linux Ubuntu via le client **Remmina** (`remmina-plugin-rdp`) avec validation du certificat TLS.
- **VirtualBox VRDP :** Activation du serveur d'affichage distant intégré à VirtualBox pour contrôler une machine virtuelle à distance.

### 3. TP VNC — Déport graphique et chiffrement SSH (`Rapport_TP_VNC.pdf`)
- **Serveur VNC & Bureau :** Déploiement de **TigerVNC** (affichage `:2`, port TCP `5902`) couplé à l'environnement léger **XFCE4** sur Debian 12.
- **Sécurisation par tunnel SSH :** Encapsulation du trafic VNC non chiffré dans un tunnel SSH (`ssh -p 2222 -L 5902:localhost:5902`) avec restriction d'écoute locale (`-localhost yes`).
- **Diagnostic :** Analyse des journaux `~/.vnc/*.log`, gestion des droits d'exécution (`chmod +x ~/.vnc/xstartup`) et résolution des conflits de session D-Bus/GNOME.

---

## Structure des fichiers

```text
.
├── README.md
├── Rapport_TP_SSH.pdf
├── Rapport_TP_RDP.pdf
├── Rapport_TP_noVNC.pdf
└── Rapport_TP_VNC.pdf