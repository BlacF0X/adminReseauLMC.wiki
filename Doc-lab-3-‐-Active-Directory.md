# Students

- Breitenstein Lucas
- Stocq Martin
- Mertens Corentin

# Rapport Labo 3 : Mise en place de l'Active Directory


## Introduction
Dans ce laboratoire, nous explorons le déploiement et la configuration des services Active Directory (AD) sous Windows Server 2025. Nous mettons en place une architecture client-serveur sécurisée et structurée.

## Prérequis et Stockage
Avant de commencer l'installation, nous avons préparé l'environnement de virtualisation sur nos hyperviseurs Proxmox.

### Modification du stockage
Pour gérer les images ISO volumineuses nécessaires à Windows Server :
1.  **Nettoyage :** Nous avons vidé et supprimé les espaces de stockage ZFS précédemment créés sur les disques locaux pour libérer de l'espace.

2. **Nettoyage (Wipe)** des disques physiques correspondants.

3.  **Création de Directory :** Nous avons créé un nouvel espace de stockage de type "Directory" directement sur l'hyperviseur, puis nous l'avons référencé au niveau du Datacenter pour y stocker les ISOs.

<img alt="image" src="https://github.com/user-attachments/assets/30675766-fadb-4e46-b068-abc18fb9e7a1" />

<img alt="image1" src="https://github.com/user-attachments/assets/33abb364-ecd1-4a41-9be4-70f4e33f772d" />

<img alt="image3" src="https://github.com/user-attachments/assets/6140ad37-61ab-4e02-80ad-6aedf0b95d72" />



## Vlans
Nous allons créés les vlans pour isoler le server et la station cliente :

vlan 171 : server ( 10.17.1.0/24 ) 
vlan 172 : client ( 10.17.2.0/24 ) 

Server :

<img alt="image4" src="https://github.com/user-attachments/assets/b1f71a45-a533-48ca-92df-586317dc67a1" />
<img alt="image5" src="https://github.com/user-attachments/assets/b8ea2eda-2e08-43c3-98d5-fa6b83cf376d" />

Client : 

<img alt="image5" src="https://github.com/user-attachments/assets/bf287a9a-d845-4f7c-b46a-9016b6c473c0" />



Apres Nous allons configurer nos vlans sur pfsenses ( activé dhcp , regle firewall pass any any : 


<img alt="image7" src="https://github.com/user-attachments/assets/2da21545-dd56-493d-a0e6-2281c3bfb576" />

<img alt="image8" src="https://github.com/user-attachments/assets/bf55e97a-5e02-46e1-81dc-34387742ee92" />

<img alt="image9" src="https://github.com/user-attachments/assets/24031ff3-f84d-4259-b12f-ba4560937e05" />

## ISO Téléchargement 

Nous allons telcharger les deux images iso dans le stockage proxmos 

**L'ISO d'installation de Windows Server 2025.**
**L'ISO des pilotes VirtIO **

<img alt="image9" src="https://github.com/user-attachments/assets/11f49e66-0afe-48fb-8719-b3f46a007edd" />



## Installation des Machines Virtuelles (VM)
Nous avons déployé deux machines virtuelles distinctes situées dans des sous-réseaux différents pour simuler un routage réel.

**Configuration commune :**
*   Disque dur : 50 Go maximum (pour économiser le stockage).
*   Pilotes : Utilisation des pilotes *virtio* pour de meilleures performances (ISO `virtio-win` monté durant l'installation).

<img alt="Screenshot_from_2025-11-24_17-15-37" src="https://github.com/user-attachments/assets/eb6ab304-48bd-48be-8180-942f6615847f" />

<img alt="Screenshot_from_2025-11-24_17-15-35" src="https://github.com/user-attachments/assets/b9336577-5094-4586-94e8-8d2bcf542ff5" />

<img alt="Screenshot_from_2025-11-24_17-15-42" src="https://github.com/user-attachments/assets/f497853b-4a0a-406c-8ebe-68302363765e" />

Les pilotes pour le réseau NetKVM et la gestion de la mémoire Balloon ont  été installés.

<img alt="Capture d’écran du 2025-11-24 17-23-39" src="https://github.com/user-attachments/assets/c7b3a8ec-a752-4a21-b547-39535f7bc810" />

<img alt="9" src="https://github.com/user-attachments/assets/f9357986-36f6-40c7-aae1-74b4083dd8c7" />



### Préparation du Serveur
Sur la machine serveur, nous avons effectué les configurations initiales suivantes :

*   Attribution d'un nom de serveur cohérent 
*   Configuration du fuseau horaire.
*   Mise en place d'une **adresse IP statique** correspondant à notre plan d'adressage.

<img  alt="90" src="https://github.com/user-attachments/assets/db9e87c7-ce01-46e8-b697-e9e98c379020" />


<img  alt="99" src="https://github.com/user-attachments/assets/74ea8000-e36b-4d03-9cb8-3f8311a565da" />

### Installation des Rôles
Nous avons installé les rôles nécessaires via le Gestionnaire de serveur :
*    AD DS (Active Directory Domain Services)
*    DNS
*    DHCP
*    Partage de fichiers

<img alt="80" src="https://github.com/user-attachments/assets/584f00bb-690f-4300-82ee-3737daa90590" />



### Promotion du Contrôleur de Domaine
Une fois les rôles installés :
1.  Nous avons promu le serveur en tant que **Contrôleur de Domaine**.
2.  Nous avons créé une nouvelle forêt avec un domaine racine en `.lab` (ex: `mondomaine.lab`).
3.  Après redémarrage, nous avons validé la santé du domaine avec les commandes :
    ```
    dcdiag
    dcdiag /test:DNS

    ```


<img  alt="00" src="https://github.com/user-attachments/assets/ef59b315-75ab-4668-92f7-c02988c023e1" />

<img alt="image" src="https://github.com/user-attachments/assets/49b40fd7-5d7a-4f74-9b54-ffac876e4757" />


## Gestion des Objets (ADUC)
Nous utilisons la console *Utilisateurs et ordinateurs Active Directory* pour structurer notre annuaire.

### Structure des Unités d'Organisation (OU)
Pour éviter d'utiliser les conteneurs par défaut, nous avons créé une hiérarchie propre :
*    **Utilisateurs** (Pour les comptes personnes)
*    **Groupes** (Pour les groupes de sécurité/distribution)
*    **Ordinateurs** (Pour les machines jointes au domaine)

### Création des entités
1.  **Utilisateur :** Nous avons créé un compte utilisateur nominatif dans l'OU *Utilisateurs*.
2.  **Groupe :** Nous avons créé un groupe de sécurité nommé `Students` dans l'OU *Groupes*.
3.  **Association :** Nous avons ajouté notre utilisateur au groupe `Students`.

##  Jonction au Domaine (Poste Client)
Sur la machine cliente :
1.  Nous avons configuré le DNS de la carte réseau pour pointer vers l'IP de notre Contrôleur de Domaine.
2.  Nous avons joint la machine au domaine `.lab`.
3.  Une fois redémarrée, nous avons déplacé l'objet ordinateur de la machine cliente vers l'OU *Ordinateurs* sur le serveur.
4.  Nous avons testé la connexion avec l'utilisateur créé précédemment.

## Stratégies de Groupe (GPO)
Nous avons centralisé la gestion des configurations via les GPO. Nous avons créé et lié des stratégies pour :

*    **NTP :** Harmoniser l'heure sur tout le parc.
*    **Mots de passe :** Définir une politique de complexité stricte.
*    **RDP :** Autoriser la connexion Bureau à distance spécifiquement pour les membres du groupe `Students`.

***



