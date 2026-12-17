# Travaux Pratiques — Services Réseaux Avancés

**Établissement :** École Supérieure Polytechnique (ESP) — Département Génie Informatique (DGI)  
**Filière :** Licence 3 — Génie Logiciel et Systèmes d'Information (L3 GLSI-B)  
**Année universitaire :** 2026–2027  
**Encadrants :** Dr. GUEYE, M. Elhadji Ibra Diagne  
**Binôme :**
- Boji Mikhaël Mboungou
- Marlyatou Diallo

---

## Présentation du dépôt

Ce dépôt regroupe les comptes rendus des travaux pratiques consacrés à la mise en place, l'administration et la sécurisation de services réseaux et d'accès à distance, entre environnements **Windows 11** et **Linux (Ubuntu / Debian)** sous **VirtualBox**.

---

## Contenu du dépôt

| N° | Thème du TP | Technologies & Protocoles | Rapport PDF |
| :- | :--- | :--- | :--- |
| **01** | **Mise en place et sécurisation de SSH** | OpenSSH, clés RSA, `scp`, tunnels `ssh -L`, Apache2, MariaDB | [Rapport_TP_SSH.pdf](./Rapport_TP_SSH.pdf) |
| **02** | **Configuration et utilisation de RDP** | RDP (TCP 3389), Bureau à distance, Remmina, VirtualBox VRDP | [Rapport_TP_RDP.pdf](./Rapport_TP_RDP.pdf) |
| **03** | **VNC avec tunnel SSH** | TigerVNC (port 5902), XFCE4, tunnel SSH | [Rapport_TP_VNC.pdf](./Rapport_TP_VNC.pdf) |
| **04** | **Accès VNC par navigateur** | noVNC, websockify (port 6080) | [Rapport_TP_noVNC.pdf](./Rapport_TP_noVNC.pdf) |
| **05** | **Serveur DHCP** | Kea DHCPv4, plages et options réseau | [Rapport_TP_DHCP.pdf](./Rapport_TP_DHCP.pdf) |
| **06** | **Infrastructure DNS** | BIND9, Kea, TSIG, UFW | [Rapport_TP_DNS.pdf](./Rapport_TP_DNS.pdf) |

---

## Résumé des manipulations réalisées

### 1. TP SSH — Administration sécurisée et tunnels (`Rapport_TP_SSH.pdf`)
- **Serveur & réseau :** installation et vérification d'OpenSSH (port TCP `22`) sur Ubuntu 22.04.5 LTS via un réseau privé hôte VirtualBox (`192.168.216.3`).
- **Authentification forte :** génération d'une paire de clés RSA 3072 bits, transfert de la clé publique avec `scp` et configuration de `~/.ssh/authorized_keys` (`chmod 700` / `600`).
- **Tunnels chiffrés (`ssh -L`) :** depuis Windows vers les services internes du serveur :
  - `127.0.0.1:1024` → **Apache2** (`127.0.0.1:80`) ;
  - `127.0.0.1:3307` → **MariaDB** (`127.0.0.1:3306`).

### 2. TP RDP — Bureau à distance (`Rapport_TP_RDP.pdf`)
- **Serveur Windows 11 Pro :** activation du Bureau à distance, autorisation des utilisateurs et vérification des règles du pare-feu (port TCP `3389`).
- **Clients RDP :** connexion avec `mstsc` (Windows) et **Remmina** (Linux).
- **VirtualBox VRDP :** contrôle d'une machine virtuelle à distance.

### 3. TP VNC — Déport graphique et chiffrement SSH (`Rapport_TP_VNC.pdf`)
- **Serveur VNC & bureau :** **TigerVNC** (affichage `:2`, port TCP `5902`) avec **XFCE4** sur Debian 12.
- **Sécurisation :** trafic VNC encapsulé dans un tunnel SSH (`ssh -p 2222 -L 5902:localhost:5902`) avec écoute locale (`-localhost yes`).
- **Diagnostic :** journaux `~/.vnc/*.log`, droits de `~/.vnc/xstartup` et conflits de session D-Bus/GNOME.

### 4. TP noVNC — Contrôle à distance par navigateur (`Rapport_TP_noVNC.pdf`)
- **Passerelle web :** **websockify** relie le navigateur au serveur VNC (port `6080`).
- **Accès :** bureau distant depuis un navigateur, sans client VNC à installer.

### 5. TP DHCP — Attribution automatique des adresses (`Rapport_TP_DHCP.pdf`)
- **Serveur :** configuration de **Kea DHCPv4** sur l'interface du réseau interne.
- **Clients :** obtention automatique de l'adresse et des paramètres réseau.

### 6. TP DNS — BIND9, Kea et sécurisation (`Rapport_TP_DNS.pdf`)
- **DNS primaire :** cache récursif, zones directe et inverse du domaine `groupe10.lab`.
- **Intégration Kea :** distribution des serveurs DNS et du nom de domaine.
- **DNS secondaire :** réplication des zones et continuité de service quand `ns1` est arrêté.
- **Sécurité :** transferts signés par TSIG, version de BIND masquée, port 53 filtré et analyse des journaux.

---

## Structure des fichiers

```text
.
├── README.md
├── Rapport_TP_SSH.pdf
├── Rapport_TP_RDP.pdf
├── Rapport_TP_VNC.pdf
├── Rapport_TP_noVNC.pdf
├── Rapport_TP_DHCP.pdf
└── Rapport_Exercice_DNS.pdf
```