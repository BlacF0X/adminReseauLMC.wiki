# Students

- Breitenstein Lucas
- Stocq Martin
- Mertens Corentin

## Network diagram

## Documentation des Procédures du Labo 2

Pour ce labo, nous allons lier vos serveurs Proxmox en un cluster, configurer un espace de stockage accessible par tous via un SAN, puis utiliser ZFS afin que Proxmox puisse exploiter cet espace pour héberger vos machines virtuelles.

### Prérequis : Déploiement du Second Hyperviseur

Afin de former un cluster, il a fallu un second nœud. Pour cela, une nouvelle machine physique a été préparée puis Proxmox a été installé :
- Hostname : `hyps2702.lab.ephec-ti.be`
- IP : `172.31.80.117/24` (en ajoutant 100 au dernier octet de l’IP du premier hyperviseur)
- Gateway et DNS Server restent `172.31.80.254`

![image](https://github.com/user-attachments/assets/1ae432eb-d96c-4268-ad0b-7bb9692ccd7c)
![image](https://github.com/user-attachments/assets/843c9c82-c714-47bd-9a1b-1ce67ab3854e)

---

## Tableau des Interfaces Réseau

Le tableau suivant résume les interfaces de chaque hyperviseur.

| Hyperviseur-1 | Nom Linux | Réseau Logique | MAC Address       | Bridge Proxmox Associé |
| :------------ | :-------- | :------------- | :---------------- | :--------------------- |
| hyps1701      | ens18     | stuMgm         | bc:24:11:5b:2e:59 | vmbr0                  |
| hyps1701      | ens19     | stuVmNet       | bc:24:11:24:8d:4e | vmNet                  |
| hyps1701      | ens20     | stuMig         | bc:24:11:10:fd:5b | mig                    |
| hyps1701      | ens21     | stuSan         | bc:24:11:ee:12:12 | san                    |

| Hyperviseur-2 | Nom Linux | Réseau Logique | MAC Address       | Bridge Proxmox Associé |
| :------------ | :-------- | :------------- | :---------------- | :--------------------- |
| hyps1702      | ens18     | stuMgm         | bc:24:11:64:9c:58 | vmbr0                  |
| hyps1702      | ens19     | stuVmNet       | bc:24:11:ca:1b:f3 | vmNet                  |
| hyps1702      | ens20     | stuMig         | bc:24:11:5e:b4:dc | mig                    |
| hyps1702      | ens21     | stuSan         | bc:24:11:ec:6d:4b | san                    |

---

## Préparer les réseaux sur chaque hyperviseur

**Objectif :** mettre en place trois ponts :
- Un pont pour le stockage (SAN)
- Un pont pour la migration des VMs
- Un pont pour le trafic des machines virtuelles (VMs)

Cette étape est cruciale avant de lier les deux serveurs dans un cluster.

### Étape 1 : Créer le Pont de Stockage (`san`)

Ce pont est essentiel pour la communication avec le stockage partagé. MTU 9000 (Jumbo Frames) recommandé.

1. Aller dans `Réseau > Créer > Pont Linux` puis remplir comme suit :

**hyp-1**

| Champ                | Valeur           | Rôle                                        |
| :------------------- | :--------------- | :------------------------------------------- |
| Nom                  | san              | Identifiant du pont                          |
| Adresse IP / CIDR    | 10.250.0.17/24   | Adresse du serveur sur ce réseau             |
| Ports du pont        | ens21            | Interface physique connectée au réseau SAN   |

**hyp-2**

| Champ                | Valeur            | Rôle                                        |
| :------------------- | :---------------- | :------------------------------------------- |
| Nom                  | san               | Identifiant du pont                          |
| Adresse IP / CIDR    | 10.250.0.117/24   | Adresse du serveur sur ce réseau             |
| Ports du pont        | ens21             | Interface physique connectée au réseau SAN   |

---

### Étape 2 : Créer le Pont de Migration (`migration`)

Utilisé uniquement pour déplacer les VM d’un hyperviseur à l’autre (évite la saturation des autres réseaux).

**hyp-1**

| Champ                | Valeur           | Rôle                                              |
| :------------------- | :--------------- | :------------------------------------------------ |
| Nom                  | migration        | Identifiant du pont                                |
| Adresse IP / CIDR    | 10.250.1.17/24   | Adresse du serveur sur ce réseau                   |
| Ports du pont        | ens20            | Interface physique connectée au réseau stuMig      |

**hyp-2**

| Champ                | Valeur            | Rôle                                              |
| :------------------- | :---------------- | :------------------------------------------------ |
| Nom                  | migration         | Identifiant du pont                                |
| Adresse IP / CIDR    | 10.250.1.117/24   | Adresse du serveur sur ce réseau                   |
| Ports du pont        | ens20             | Interface physique connectée au réseau stuMig      |

---

### Étape 3 : Créer le Pont pour les VMs (`vmNet`)

Ce pont joue le rôle de commutateur virtuel. Option VLAN aware à activer. Pas d’IP nécessaire.

**hyp-1**

| Champ         | Valeur    | Rôle                                                   |
| :------------ | :-------- | :----------------------------------------------------- |
| Nom           | vmnets    | Identifiant du pont                                    |
| Ports du pont | ens19     | Interface physique connectée à stuVmNet                |
| VLAN aware    | (Coché) | Permet la gestion et le tri du trafic VLAN             |

**hyp-2**

| Champ         | Valeur    | Rôle                                                   |
| :------------ | :-------- | :----------------------------------------------------- |
| Nom           | vmnets    | Identifiant du pont                                    |
| Ports du pont | ens19     | Interface physique connectée à stuVmNet                |
| VLAN aware    | (Coché) | Permet la gestion et le tri du trafic VLAN             |

Voici les bridges Linux configurés :

![image1](https://github.com/user-attachments/assets/c1da1b6a-1e31-44dd-a2fb-0e5b8a38eaa5)
![image2](https://github.com/user-attachments/assets/3380167f-472b-4d36-be33-96ad4ba244d3)

---

### Étape 4 : Appliquer la configuration

Cliquez sur **"Appliquer la configuration"** dans Proxmox pour activer tous les changements.

---

## Création du Cluster

Initialisation sur hyps1701 :  
Via `Datacenter > Cluster > Create Cluster`, le cluster cluster-17 a été créé en utilisant le pont migration (10.250.1.17/24) comme lien de communication.

![image](https://github.com/user-attachments/assets/ea92928c-6779-48d3-9b62-6de4722f6e80)
<img alt="image" src="https://github.com/user-attachments/assets/ba8c7f3d-98e3-4aff-9c29-270c1d44b7e6" />
<img  alt="image" src="https://github.com/user-attachments/assets/a7684184-f7e5-4a02-8998-23a2d983fa90" />

Ensuite : configurer le cluster pour utiliser le réseau de migration lors d'une migration :  
`centre de données > Options > Paramètres de migration`

<img  alt="image" src="https://github.com/user-attachments/assets/cbf0ccd3-1333-4c92-a087-360bb82a5307" />

---

## Configuration du SAN

### 1. Créer une nouvelle cible iSCSI

- Aller dans `Centre de données > Stockage > Ajouter > iSCSI`
- Saisir "Portal" : `10.250.0.204`
- Vérifier que "Nœuds" est sur `Tous (Aucune restriction)`

<img  alt="image" src="https://github.com/user-attachments/assets/172c79fb-2dab-4d43-947a-70e620413dbf" />

### 2. Créer un LVM basé sur l’iSCSI

- `Centre de données > Stockage > Ajouter > LVM`
- Sélectionner le disque iSCSI comme stockage de base
- Volume : `17`
- Activer `Partagé`
- "Nœuds" : `Tous (Aucune restriction)`

<img  alt="image" src="https://github.com/user-attachments/assets/1fab928b-ff55-4960-b072-a6aa726481cf" />

---

### Tests à réaliser

- Vérifier que les machines peuvent se ping
- Migrer une des deux machines vers le nouvel hyperviseur : Clic droit > Migrer

---


_This document has been proofread and corrected (spelling & syntax) with the assistance of artificial intelligence _