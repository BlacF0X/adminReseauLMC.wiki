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


## Vlans
Nous allons créés les vlans pour isoler le server et la station cliente :




## Installation des Machines Virtuelles (VM)
Nous avons déployé deux machines virtuelles distinctes situées dans des sous-réseaux différents pour simuler un routage réel.

**Configuration commune :**
*   Disque dur : 50 Go maximum (pour économiser le stockage).
*   Pilotes : Utilisation des pilotes *virtio* pour de meilleures performances (ISO `virtio-win` monté durant l'installation).

| Machine | Rôle | OS |
| :--- | :--- | :--- |
| **SRV-AD-01** | Contrôleur de Domaine (DC) | Windows Server 2025 |
| **CLI-WIN-01** | Poste Client | Windows Server 2025 / 10 / 11 |

## Configuration du Domaine

### Préparation du Serveur
Sur la machine serveur, nous avons effectué les configurations initiales suivantes :
*   Attribution d'un nom de serveur cohérent (ex: `AD-SRV-01`).
*   Configuration du fuseau horaire.
*   Mise en place d'une **adresse IP statique** correspondant à notre plan d'adressage.

### Installation des Rôles
Nous avons installé les rôles nécessaires via le Gestionnaire de serveur :
*    AD DS (Active Directory Domain Services)
*    DNS
*    DHCP
*    Partage de fichiers

### Promotion du Contrôleur de Domaine
Une fois les rôles installés :
1.  Nous avons promu le serveur en tant que **Contrôleur de Domaine**.
2.  Nous avons créé une nouvelle forêt avec un domaine racine en `.lab` (ex: `mondomaine.lab`).
3.  Après redémarrage, nous avons validé la santé du domaine avec les commandes :
    ```
    dcdiag
    dcdiag /test:DNS
    ```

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

## 🛡️ Stratégies de Groupe (GPO)
Nous avons centralisé la gestion des configurations via les GPO. Nous avons créé et lié des stratégies pour :

*    **NTP :** Harmoniser l'heure sur tout le parc.
*    **Mots de passe :** Définir une politique de complexité stricte.
*    **RDP :** Autoriser la connexion Bureau à distance spécifiquement pour les membres du groupe `Students`.

***



