# Lab 5 Documentation - Group 17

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
```
systemctl restart snmpd
systemctl enable snmpd
```

---

## Step 3: Add Proxmox Hosts to LibreNMS

### 1. Add via the Web Interface

In LibreNMS, go to **Devices → Add Device** and register your Proxmox hosts for monitoring.

<img alt="image" src="https://github.com/user-attachments/assets/53150365-f911-446e-8011-f55c7712459e" />

---

## Synthèse des Concepts SNMP


### OID and MIB

To start, MIB stands for Management Information Base, and OID stands for Object Identifier.

First, you need to know that every piece of information regarding a device's state (such as CPU temperature) possesses a specific numerical address. This address is a long sequence of numbers (e.g., 1.4.5.6.4.3.2...) called the OID. It allows for locating a variable within the equipment's hierarchy. However, since this sequence of numbers is quite complicated to remember, we use a text file named MIB. The MIB acts as a dictionary or translator; its role is to convert the incomprehensible numeric OID into a readable name. For example, it tells us that the OID .1.3.6.1.2.1.1.3.0 actually corresponds to sysUpTime. Therefore, without the MIB, we cannot understand what the OID data corresponds to.

### Authentication and Community

SNMP operates on a trust system called a "community string." Concretely, this is a sort of shared password passed from the supervision server to the equipment to obtain the right to read or write information. There are two types of rights: Read-only and Read-write (which allows for configuration changes).

The major problem with this system is that this community string travels across the network. Therefore, anyone capable of intercepting the traffic can read the password and potentially take control of the equipment.

### The Benefits of SNMPv3

Version 3 (SNMPv3) was added to address critical security flaws, finally bringing principles of integrity, authentication, and confidentiality. Unlike v2, which used a simple shared string, v3 introduces the concept of real users (User-based Security Model), where each connection is authenticated by a username and password.

However, its major asset lies in its ability to encrypt exchanges, rendering the data unreadable. Basically, where SNMPv2 is fast but risky, SNMPv3 is secure and indispensable for any exposed environment.

### SNMP Traps

Most of the time, SNMP functions in a "Polling" mode: the server regularly queries the equipment. However, if a serious event occurs between two queries, the equipment cannot wait for the next question to report it: it spontaneously sends a packet called a Trap.

A Trap is an unsolicited message sent by the agent to the manager to signal an immediate alert. It is a bit like a fire alarm: you don't wait for the firefighters to call to tell them the building is burning; the building warns the firefighters. Note that a standard Trap (UDP) does not await a response, unlike an "Inform," which requires an acknowledgment of receipt to ensure the alert was truly received.



### Capture SNMPv2c :

<img alt="image" src="https://github.com/user-attachments/assets/4f1695cd-2cab-4cd0-b1d1-5f9570daf9b1" />

As shown in the selected area within the packet details (at the bottom), the community string travels in clear text over the network. Here, we can distinctly read the password 'public'.

### Capture SNMPv3 :

<img alt="image" src="https://github.com/user-attachments/assets/3525cd0e-f637-4db6-88e0-45ec98169a4b" />

By analyzing the packet details (lower section), we can observe that Wireshark is unable to decode the actual content of the request (OID, values). The data is masked behind the privKey Unknown field, which proves that encryption (Privacy) is active and protects sensitive information against network eavesdropping.

### Capture to illustrate the concept of TRAP :

<img alt="Capture d’écran du 2025-12-09 00-29-43" src="https://github.com/user-attachments/assets/13b1ec44-5572-4e58-bf01-3bef728b8176" />

This capture illustrates an SNMP Trap sent spontaneously by the agent to port 162 (visible at the bottom). The ICMP error that follows confirms that it was indeed the agent that took the initiative to send this alert without waiting to be polled by the server.