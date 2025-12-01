# Doc lab 4 ‐ Active Directory : Rôles FSMO

### Étudiants :
- **Breitenstein Lucas**
- **Stocq Martin**
- **Mertens Corentin**

# Description des Composants Actifs


(DC1) :
Rôle : Contrôleur de domaine principal, DNS, DHCP.
Détenteur initial des 5 rôles FSMO.

 (DC2) :
Nouveau : Serveur additionnel promu contrôleur de domaine.
Rôle :  DNS secondaire.
IP : 10.17.1.2 (DNS Primaire pointant vers 10.27.1.1).

## Introduction

Dans ce quatrième laboratoire, nous approfondissons notre connaissance des services Active Directory, en nous concentrant spécifiquement sur les rôles **FSMO (Flexible Single Master Operation)**. L'objectif est de comprendre la fonction précise de chaque rôle, d'observer les conséquences de leur indisponibilité et d'apprendre à les transférer entre contrôleurs de domaine.

## Prérequis et Lecture

Avant de débuter les manipulations, nous avons analysé les ressources suivantes pour comprendre le contexte théorique :
- *Qu'est-ce qu'un contrôleur de domaine* (Malwarebytes)
- *Les 5 rôles FSMO dans Active Directory* (Varonis)
- *Les rôles FSMO d'Active Directory dans Windows* (Microsoft)

## Extension de l'Infrastructure

Pour simuler le transfert de rôles et la bascule (failover), nous avons dû étendre notre infrastructure existante en déployant un second Contrôleur de Domaine.

### Configuration du Second Contrôleur de Domaine
Nous avons réutilisé notre machine cliente ou déployé une nouvelle VM pour agir en tant que DC secondaire.

1. **Installation de l'OS :** Windows Server 2025.
2. **Réseau :** Configuré dans le VLAN serveur (10.17.1.2).
3. **Jonction au Domaine :** Joint au domaine existant `.lab`.
4. **Promotion :** Installation des rôles AD DS et promotion du serveur en tant que Contrôleur de Domaine au sein de la forêt existante.

<img  alt="image" src="https://github.com/user-attachments/assets/067b0d9a-06bd-4df3-8e52-4f7e63ae5b7f" />
<img  alt="image" src="https://github.com/user-attachments/assets/3331b2ad-9e57-4543-8af8-6d54e195fde8" />







## Tests des Rôles FSMO

Nous avons réalisé une série de tests en éteignant délibérément le Contrôleur de Domaine détenant des rôles FSMO spécifiques afin d'en observer l'impact.

### 1. Maître de Schéma (Schema Master)
**Scénario :** Le DC détenant le rôle *Maître de Schéma* est hors ligne.

* **Action :** Tentative d'ajout d'un nouvel attribut au schéma Active Directory via **ADSI Edit**.
* **Observation :**
  > *(Insérez votre capture d'écran de l'erreur ici)*
  
  L'opération a échoué. Le Maître de Schéma est le seul DC autorisé à traiter les mises à jour de la structure de l'annuaire (schéma). Sans lui, aucune modification structurelle ne peut être effectuée.

### 2. Maître d'Attribution des Noms de Domaine (Domain Naming Master)
**Scénario :** Le DC détenant le rôle *Maître d'Attribution des Noms de Domaine* est hors ligne.

* **Action :** Tentative d'ajout d'un nouveau domaine à la forêt via **Domaines et approbations Active Directory**.
* **Observation :**
  > *(Insérez votre capture d'écran de l'erreur ici)*
  
  La création a échoué. Ce rôle garantit l'unicité des noms de domaine dans la forêt. Sans lui, la forêt ne peut pas vérifier si le nom du nouveau domaine est valide et unique.

### 3. Maître RID (RID Master)
**Scénario :** Le DC détenant le rôle *Maître RID* est hors ligne.

* **Action :** Tentative de création de 10 nouveaux utilisateurs via **Utilisateurs et ordinateurs Active Directory**.
* **Observation :

<img alt="image" src="https://github.com/user-attachments/assets/5e625cb4-b07e-4253-8f79-70b6b9807129" />

  
  *Note :* La création  fonctionne initialement si le DC local possède encore un pool de RIDs 

### 4. Émulateur PDC (PDC Emulator)

**Scénario :** Le DC détenant le rôle *Émulateur PDC* est hors ligne.

* **Action :** Modification du mot de passe d'un utilisateur et vérification de la propagation.
* **Observation :**
  

<img alt="image" src="https://github.com/user-attachments/assets/cf953281-d71f-41e5-b089-6b3b26b37671" />

  
  L'Émulateur PDC traite immédiatement les changements de mot de passe et gère les verrouillages de compte. Sans lui, la mise à jour des mots de passe peut prendre plus de temps à se répliquer, et des échecs d'authentification peuvent survenir dus à des problèmes de synchronisation horaire (le PDC étant aussi la source de temps).

### 5. Maître d'Infrastructure (Infrastructure Master)
**Scénario :** Le DC détenant le rôle *Maître d'Infrastructure* est hors ligne.

* **Action :** Déplacement d'un utilisateur entre deux domaines différents et vérification des références via **ADSI Edit**.
* **Observation :

Avant nous allons  basculer les rôles FSMO vers le second Contrôleur de Domaine :+1: 

<img  alt="image" src="https://github.com/user-attachments/assets/4ea58c31-48ff-4804-86c0-aad36e3a1455" />

et maitenant le Déplacement d'un utilisateur entre deux domaines différents et vérification des références via **ADSI Edit**.
  
<img alt="image" src="https://github.com/user-attachments/assets/794e3388-8937-41a6-aba6-2d33f7d41862" />
<img alt="image" src="https://github.com/user-attachments/assets/2e6bb65d-e793-4a8f-9acf-ea26ee1f9267" />


  
  Ce rôle est responsable de la mise à jour des références aux objets situés dans d'autres domaines (objets fantômes). Sans lui, les appartenances aux groupes impliquant des utilisateurs d'autres domaines peuvent ne pas s'afficher correctement.

## Procédure de Bascule (Failover)

Nous avons documenté les étapes nécessaires pour basculer les rôles FSMO vers le second Contrôleur de Domaine en cas de maintenance ou de panne.

### Méthode 1 : Interface Graphique (Utilisateurs et ordinateurs AD / Domaines et approbations)

1. Clic droit sur le domaine/icône -> **Maîtres d'opérations**.
2. Sélectionner l'onglet du rôle concerné.
3. Cliquer sur **Modifier**. et modifier le rid , pdc, , infrastructure 

<img alt="image" src="https://github.com/user-attachments/assets/8e20c326-4c71-4e95-a34e-9f253d1c96ba" />


<img alt="image" src="https://github.com/user-attachments/assets/66c41c50-a9d1-4171-89b2-deb57672b303" />

<img  alt="image" src="https://github.com/user-attachments/assets/9dd40daa-862c-4ed2-9566-e7f787da6cdd" />

Pour le rôle Maître d'attribution de noms de domaine :

<img alt="image" src="https://github.com/user-attachments/assets/0046f8a2-c25d-42a4-b0fd-8dd24b4e3424" />



### Méthode 2 : PowerShell (Recommandée)
Nous pouvons utiliser la commande `Move-ADDirectoryServerOperationMasterRole`.

Déplacer tous les rôles vers le serveur spécifié (Exemple : DC01)
Move-ADDirectoryServerOperationMasterRole -Identity "stu" -OperationMasterRole 0,1,2,3,4

les roles avant 

<img  alt="image" src="https://github.com/user-attachments/assets/7bea9c3d-4261-4b08-986c-bad02f1bd9e9" />

les roles apres la commande

<img  alt="image" src="https://github.com/user-attachments/assets/05b05dc8-0d4e-46dd-99ae-e04f6017a4d0" />



*Note : Les chiffres 0-4 correspondent respectivement à PDCEmulator, RIDMaster, InfrastructureMaster, SchemaMaster, et DomainNamingMaster.*

## Analyse et Conclusions

### 1. Impact des pannes FSMO
* **Maître de Schéma / Noms de Domaine :** Faible impact immédiat. Critique uniquement lors de la modification de la structure de la forêt.
* **Maître RID :** Impact moyen. Bloque la création de nouveaux objets une fois le pool local épuisé.
* **Maître d'Infrastructure :** Impact moyen. Affecte les références inter-domaines et les appartenances aux groupes.
* **Émulateur PDC :** Impact élevé/Critique. Affecte l'authentification, les changements de mot de passe, les mises à jour de GPO et la synchronisation horaire.

### 2. Stratégies d'atténuation
Pour minimiser les impacts dans une organisation en production :
* **Redondance :** Toujours maintenir au moins deux Contrôleurs de Domaine.
* **Placement des FSMO :** Bien que le matériel moderne permette d'empiler les rôles, s'assurer que l'Émulateur PDC est sur un serveur robuste est essentiel.
* **Saisie des rôles (Seizing) :** En cas de panne définitive (crash matériel catastrophique), utiliser l'option "Seize" dans PowerShell (`-Force`) pour forcer la reprise des rôles sur le DC survivant.
  * *Avertissement :* L'ancien DC ne doit **jamais** être remis en ligne si ses rôles ont été saisis (seized).


