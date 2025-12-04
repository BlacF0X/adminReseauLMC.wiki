# Documentation du Labo 5 - Groupe 27

**Auteurs** : Martin Stocq

---

## Infrastructure

### 1. Introduction et Objectif

Ce document décrit le déploiement d'une solution de monitoring d'infrastructure à l'aide de [LibreNMS](https://www.librenms.org/). L'objectif est de mettre en place une supervision centralisée de notre cluster Proxmox, en utilisant le protocole SNMP (*Simple Network Management Protocol*) pour collecter les métriques de performance et l'état des serveurs.

### 2. Préparation du Système

Déploiement d'une VM debian Mise à jour du système après configuration de l'IP statique (`10.17.0.100`) avec la passerelle (`10.17.0.254`)


## Étape 1 : Installation Docker

### 1. Commande pour installer docker compose et docker engine 
``` 
# 1. Télécharge et lance le script d'install officiel
curl -fsSL https://get.docker.com | sudo sh

# 2. Ajoute ton user au groupe (pour ne pas taper sudo à chaque fois)
sudo usermod -aG docker $USER

# 1. Mise à jour
sudo apt update

# 2. Installation directe (docker.io est le nom du paquet dans les dépôts Debian/Ubuntu)
sudo apt install -y docker.io docker-compose-v2

# 3. Active et démarre le service (parfois nécessaire avec cette méthode)
sudo systemctl enable --now docker

# 4. Ajoute ton user au groupe
sudo usermod -aG docker $USER

```

<img alt="image" src="https://github.com/user-attachments/assets/43954cb8-14c4-43a8-8361-0d32d96701b6" />




### 3. Installation de LibreNMS

Clonage du dépôt et configuration des permissions.

```
sudo useradd librenms -d /opt/librenms -M -r -s /usr/bin/bash
cd /opt
sudo git clone https://github.com/librenms/librenms.git
sudo chown -R librenms:librenms /opt/librenms
sudo chmod 771 /opt/librenms


docker compose up -d

##Finalisation de l'installation (après avoir attendu 1-2 minutes) :

docker compose exec --user librenms librenms php /opt/librenms/lnms migrate --force


docker compose exec --user librenms librenms php validate.php
```
Partie 5 : Configuration des hôtes Proxmox pour le monitoring

A. Mise à jour des dépôts Proxmox
Pour pouvoir installer les paquets nécessaires au monitoring, les deux hyperviseurs (hyps1701 et hyps1702) ont été basculés sur les dépôts publics gratuits de Proxmox (dépôt pve-no-subscription).​

Désactivation des dépôts “Enterprise”
Depuis l’interface web Proxmox (Updates → Repositories), toutes les entrées pointant vers enterprise.proxmox.com ont été désactivées sur chaque nœud, ce qui revient à commenter les fichiers /etc/apt/sources.list.d/pve-enterprise.sources et /etc/apt/sources.list.d/ceph.sources.​

Ajout du dépôt “No-Subscription”
Toujours dans Updates → Repositories, un dépôt Proxmox VE no-subscription a été ajouté, ce qui crée un fichier de configuration /etc/apt/sources.list.d/proxmox.sources contenant le dépôt pve-no-subscription pointant vers http://download.proxmox.com/debian/pve.​
Les dépôts Ceph en no-subscription sont restés désactivés, car Ceph n’est pas utilisé dans ce labo.​

Mise à niveau complète des hôtes
Une fois les dépôts configurés, une mise à jour complète a été réalisée sur chaque hyperviseur :

bash
apt clean
apt update
apt dist-upgrade -y
apt autoremove -y
reboot

## Étape 2 : Configuration SNMP sur les Hôtes Proxmox

### 1. Installation du Démon SNMP

Sur chaque hôte Proxmox, installation du service `snmpd`.

```
apt-get install -y snmpd
```

### 2. Configuration du Service SNMP

Édition du fichier `/etc/snmp/snmpd.conf` pour autoriser le serveur LibreNMS.

```
# Interface d'écoute
agentaddress udp:161

# Community string (read-only)
rocommunity public 10.27.1.3

# Informations système
syslocation "Datacenter Groupe-27"
syscontact "admin@groupe-27.lab"
```

> **Note** : La directive `rocommunity` définit une communauté en lecture seule (`public`) accessible uniquement depuis l'IP du serveur LibreNMS.

### 3. Activation et Test

Redémarrage et activation du service.

```
systemctl restart snmpd
systemctl enable snmpd
```

Test de connectivité depuis le serveur LibreNMS.

```
snmpwalk -v2c -c public 10.27.1.10 SNMPv2-MIB::sysDescr.0
```

---

## Étape 3 : Ajout des Hôtes dans LibreNMS

### 1. Ajout via l'Interface Web

Dans LibreNMS, aller dans **Devices → Add Device**.

*   **Hostname or IP** : `10.27.1.10`
*   **SNMP Version** : `v2c`
*   **Community** : `public`
*   **Port** : `161`

### 2. Vérification

Après ajout, vérifier que le statut de l'hôte est "Up" et que les informations sont correctement découvertes. Répéter l'opération pour le second hôte (`10.27.1.11`).

---

## Synthèse des Concepts SNMP

### OID et MIB

*   **OID (Object Identifier)** : Identifiant numérique unique d'une métrique (ex: `1.3.6.1.2.1.1.1.0`).
*   **MIB (Management Information Base)** : Base de données hiérarchique qui traduit les OID en noms lisibles.

### Authentification et Community

*   **SNMPv1/v2c** utilise une **community string** (mot de passe en clair) pour l'authentification.
    *   `rocommunity` : Read-only (lecture seule).
    *   `rwcommunity` : Read-write (lecture/écriture).

### Les Avantages de SNMPv3

SNMPv3 apporte la sécurité manquante aux versions précédentes :
*   **Authentification** forte (MD5/SHA) avec noms d'utilisateurs.
*   **Chiffrement** (AES/DES) pour la confidentialité des données.
*   **Intégrité** des messages pour éviter leur modification en transit.

### SNMP Traps

Un **Trap** est une notification envoyée activement par l'agent (Proxmox) vers le serveur (LibreNMS) lorsqu'un événement survient (ex: panne disque), sans attendre que le serveur l'interroge. C'est un mécanisme "push" qui permet une réactivité immédiate.

---

## Conclusion

Ce laboratoire a permis de déployer une solution de monitoring complète pour notre infrastructure Proxmox. La maîtrise des concepts SNMP est fondamentale pour assurer une supervision efficace et sécurisée.
```
