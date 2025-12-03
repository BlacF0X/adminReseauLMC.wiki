# Documentation du Labo 5 - Groupe 27

**Auteurs** : Martin Stocq  


---

## Infrastructure

### 1. Introduction et Objectif

Ce document décrit le déploiement d'une solution de monitoring d'infrastructure à l'aide de [LibreNMS](https://www.librenms.org/). L'objectif est de mettre en place une supervision centralisée de notre cluster Proxmox, en utilisant le protocole SNMP (*Simple Network Management Protocol*) pour collecter les métriques de performance et l'état des serveurs.


## Étape 1 : Installation du Serveur LibreNMS

### 1. Préparation du Système

Déploiement d'une VM Ubuntu 24.04 LTS (2vCPU, 4GB RAM, 40GB disque) et mise à jour du système.

sudo apt update && sudo apt upgrade -y

text

### 2. Installation des Dépendances

Installation de la pile web et des outils nécessaires.

sudo apt install -y nginx mariadb-server mariadb-client php-fpm php-cli
php-mysql php-gd php-snmp php-curl php-json php-mbstring php-xml
snmp snmpd python3-pymysql python3-dotenv python3-redis
python3-setuptools python3-pip rrdtool git

text

### 3. Configuration de MariaDB

Sécurisation de la base de données et création de l'utilisateur pour LibreNMS.

sudo mysql_secure_installation
sudo mysql -u root -p

text
undefined
CREATE DATABASE librenms CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'librenms'@'localhost' IDENTIFIED BY 'MotDePasseSecurise';
GRANT ALL PRIVILEGES ON librenms.* TO 'librenms'@'localhost';
FLUSH PRIVILEGES;
EXIT;

text

### 4. Installation de LibreNMS

Clonage du dépôt et configuration des permissions.

sudo useradd librenms -d /opt/librenms -M -r -s /usr/bin/bash
cd /opt
sudo git clone https://github.com/librenms/librenms.git
sudo chown -R librenms:librenms /opt/librenms
sudo chmod 771 /opt/librenms

text

Installation des dépendances PHP via Composer.

sudo su - librenms
./scripts/composer_wrapper.php install --no-dev
exit

text

### 5. Configuration du Serveur Web (Nginx)

Création du fichier de configuration pour le site LibreNMS.

server {
listen 80;
server_name librenms.groupe-27.lab;
root /opt/librenms/html;
index index.php;

text
location / {
    try_files $uri $uri/ /index.php?$query_string;
}

location ~ \.php$ {
    include fastcgi_params;
    fastcgi_pass unix:/var/run/php/php8.3-fpm.sock;
    fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
}
}

text

Activation et redémarrage des services.

sudo systemctl restart nginx php8.3-fpm

text

### 6. Configuration Initiale via l'Interface Web

Accéder à `http://10.27.1.3` pour suivre l'assistant d'installation web.

---

## Étape 2 : Configuration SNMP sur les Hôtes Proxmox

### 1. Installation du Démon SNMP

Sur chaque hôte Proxmox, installer le service `snmpd`.

apt-get install -y snmpd

text

### 2. Configuration du Service SNMP

Éditer `/etc/snmp/snmpd.conf` pour autoriser le serveur LibreNMS.

Interface d'écoute
agentaddress udp:161

Community string (read-only)
rocommunity public 10.27.1.3

Informations système
syslocation "Datacenter Groupe-27"
syscontact "[admin@groupe-27.lab](mailto:admin@groupe-27.lab)"

text

> **Note** : La directive `rocommunity` définit une communauté en lecture seule (`public`) accessible uniquement depuis l'IP du serveur LibreNMS.

### 3. Activation et Test

Redémarrer et activer le service.

systemctl restart snmpd
systemctl enable snmpd

text

Tester la connectivité depuis le serveur LibreNMS.

snmpwalk -v2c -c public 10.27.1.10 SNMPv2-MIB::sysDescr.0

text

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

*   **OID et MIB** : L'OID est un identifiant numérique unique pour une métrique. La MIB est le "dictionnaire" qui traduit ces OID en noms lisibles.
*   **Authentification et Community** : En SNMPv1/v2c, une `community string` (mot de passe en clair) est utilisée. C'est peu sécurisé.
*   **Avantages de SNMPv3** : Ajoute une sécurité robuste via l'**authentification** (utilisateur/mot de passe haché), le **chiffrement** des données et la vérification de l'**intégrité** des messages.
*   **SNMP Traps** : Alertes envoyées spontanément par un agent vers le serveur pour notifier un événement critique (ex: panne), permettant une réaction immédiate.

---

## Conclusion

Ce laboratoire a permis de déployer une solution de monitoring complète pour notre infrastructure Proxmox. La maîtrise des concepts SNMP est fondamentale pour assurer une supervision efficace et sécurisée.