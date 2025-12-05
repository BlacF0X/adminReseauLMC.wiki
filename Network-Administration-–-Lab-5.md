# Lab 5 Documentation - Group 27

**Author:** Martin Stocq  , Lucas Breitenstein , Corentin Mertens 

---

## Infrastructure

### 1. Introduction and Objective

This document describes the deployment of an infrastructure monitoring solution using [LibreNMS](https://www.librenms.org/).  
The goal is to set up centralized monitoring of the **Proxmox** cluster using **SNMP** (*Simple Network Management Protocol*) to collect performance metrics and server status data.

### 2. System Preparation

Deploy a **Debian** virtual machine, then update the system after configuring a static IP address (`10.17.0.100`) and gateway (`10.17.0.254`).

---

## Step 1: Docker Installation

### 1. Install Docker Engine and Docker Compose

1. Download and run the official installation script:

```
curl -fsSL https://get.docker.com/ | sudo sh
```

2. Add your user to the Docker group (to avoid using sudo):

```
sudo usermod -aG docker $USER
```



3. Update the system:
```
sudo apt update
```
4. Install Docker from Debian/Ubuntu repositories :

```
sudo apt install -y docker.io docker-compose-v2
```

5. Enable and start the Docker service:
```
sudo systemctl enable --now docker
```

6. Add your user to the Docker group if not already done:
```
sudo usermod -aG docker $USER
```


<img alt="image" src="https://github.com/user-attachments/assets/43954cb8-14c4-43a8-8361-0d32d96701b6" />

---

### 2. Install LibreNMS

Clone the official repository and configure permissions:

```
sudo useradd librenms -d /opt/librenms -M -r -s /usr/bin/bash
cd /opt
sudo git clone https://github.com/librenms/librenms.git
sudo chown -R librenms:librenms /opt/librenms
sudo chmod 771 /opt/librenms
```

launch your docker comsose 

```
docker compose up -d
```

Finalize installation (wait 1–2 minutes)

```
docker compose exec --user librenms librenms php /opt/librenms/lnms migrate --force
```
Validate installation
´´´
docker compose exec --user librenms librenms php validate.php
´´´


---

## Step 2: SNMP Configuration on Proxmox Hosts

### 1. Install the SNMP Daemon
```
apt-get install -y snmpd
```

### 2. Configure SNMP Service

Edit the `/etc/snmp/snmpd.conf` file to allow access from the LibreNMS server:

```
rocommunity public 10.17.0.2 
sysLocation "EPHEC - Labo Reseaux"
sysContact m.stocq@students.ephec.be

```


### 3. Enable and Restart SNMP Service

systemctl restart snmpd
systemctl enable snmpd


---

## Step 3: Add Proxmox Hosts to LibreNMS

### 1. Add via the Web Interface

In LibreNMS, go to **Devices → Add Device** and register your Proxmox hosts for monitoring.

<img alt="image" src="https://github.com/user-attachments/assets/53150365-f911-446e-8011-f55c7712459e" />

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
