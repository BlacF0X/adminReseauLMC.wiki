# Documentation du Labo 5 - Groupe 27

**Auteurs** : Martin Stocq

---

## Infrastructure

### 1. Introduction et Objectif

Ce document décrit le déploiement d'une solution de monitoring d'infrastructure à l'aide de [LibreNMS](https://www.librenms.org/). L'objectif est de mettre en place une supervision centralisée de notre cluster Proxmox, en utilisant le protocole SNMP (*Simple Network Management Protocol*) pour collecter les métriques de performance et l'état des serveurs.

### 2. Préparation du Système

Déploiement d'une VM  Mise à jour du système après configuration de l'IP statique (`10.17.0.100`) avec la passerelle (`10.17.0.254`)


## Étape 1 : Installation Docker

### 1. Commande pour installer docker compose et docker engine 
``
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

### 2. Installation des Dépendances

Installation de la pile web (Nginx, PHP) et des outils SNMP.

```
sudo apt install -y nginx mariadb-server mariadb-client php-fpm php-cli \
php-mysql php-gd php-snmp php-curl php-json php-mbstring php-xml \
snmp snmpd python3-pymysql python3-dotenv python3-redis \
python3-setuptools python3-pip rrdtool git
```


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

Installation des dépendances PHP via Composer.

```
sudo su - librenms
./scripts/composer_wrapper.php install --no-dev
exit
```

### 5. Configuration du Serveur Web (Nginx)

Création du fichier de configuration pour le site LibreNMS.

```
server {
    listen 80;
    server_name librenms.groupe-27.lab;
    root /opt/librenms/html;
    index index.php;

    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    location ~ \.php$ {
        include fastcgi_params;
        fastcgi_pass unix:/var/run/php/php8.3-fpm.sock;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
    }
}
```

Activation et redémarrage des services.

```
sudo systemctl restart nginx php8.3-fpm
```

### 6. Configuration Initiale via l'Interface Web

Accès à `http://10.27.1.3` pour suivre l'assistant d'installation web.

---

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
