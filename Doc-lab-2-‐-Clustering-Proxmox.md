Students:

    Breitenstein Lucas

    Stocq Martin

    Mertens Corentin

## Network diagram

## Documentation des Procédures du Labo 2

pour ce labo, nous allons lier vos serveurs Proxmox en un cluster, configurer un espace de stockage accessible par tous via un SAN , puis utiliser soit ZFS  pour que Proxmox puisse utiliser cet espace afin d'y stocker vos machines virtuelles.

### pre requis Déploiement du Second Hyperviseur

Afin de former un cluster, il nous fallait un second nœud. Pour cela, j'ai commencé par préparer une nouvelle machine physique et installer proxmox dessus :

Hostname : hyps2702.lab.ephec-ti.be

IP  : 172.31.80.117/24 (nous ajoutons 100 au dernier octet de l'IP du premier hyperviseur).

Gateway et DNS Server restent 172.31.80.254 ( on ne le change pas )

![image](https://github.com/user-attachments/assets/1ae432eb-d96c-4268-ad0b-7bb9692ccd7c)
![image](https://github.com/user-attachments/assets/843c9c82-c714-47bd-9a1b-1ce67ab3854e)


## Tableau des Interfaces Réseau

Le tableau suivant résume les détails des interfaces pour chaque hyperviseur.

| Hyperviseur-1 | Nom Linux | Réseau Logique | MAC Address       | Bridge Proxmox Associé |
| :---------- | :-------- | :------------- | :---------------- | :--------------------- |
| hyps1701    | ens18     | stuMgm         | bc:24:11:5b:2e:59 | vmbr0                  |
| hyps1701    | ens19     | stuVmNet       | bc:24:11:24:8d:4e | vmNet                  |
| hyps1701    | ens20     | stuMig         | bc:24:11:10:fd:5b | mig                    |
| hyps1701    | ens21     | stuSan         | bc:24:11:ee:12:12 | san                    |


| Hyperviseur-2 | Nom Linux | Réseau Logique | MAC Address       | Bridge Proxmox Associé |
| :----------   | :-------- | :------------- | :---------------- | :--------------------- |
| hyps1702      | ens18     | stuMgm         | bc:24:11:64:9c:58 | vmbr0                  |
| hyps1702      | ens19     | stuVmNet       | bc:24:11:ca:1b:f3 | vmNet                  |
| hyps1702      | ens20     | stuMig         | bc:24:11:5e:b4:dc | mig                    |
| hyps1702      | ens21     | stuSan         | bc:24:11:ec:6d:4b | san                    |

## Préparer les réseaux sur chacun des deux hyperviseurs hys1701 et hyps1702 


Objectif : Mettre en place des réseaux "spécialisés". D'après nos conversations précédentes, il s'agit de créer les ponts (bridges) suivants 

Un pont pour le stockage (SAN).

Un pont pour la migration des VMs.

Un pont pour le trafic des machines virtuelles (VMs).

Cette étape est cruciale avant de pouvoir lier les deux serveurs dans un cluster.


### Étape 1 : Créer le Pont de Stockage (`san`)

Ce pont est crucial pour la communication avec le stockage partagé. Il utilisera des *Jumbo Frames* (MTU 9000) pour optimiser les transferts de gros blocs de données.

1.  Allez dans `Réseau` > `Créer` > `Pont Linux`.
2.  Remplissez les champs comme suit :

hyp-1

| Champ                | Valeur              | Rôle                                                 |
| :------------------- | :------------------ | :--------------------------------------------------- |
| **Nom**              | `san`               | Identifiant du pont.                                 |
| **Adresse IP / CIDR**  | `10.250.0.17/24`     | Adresse du serveur sur ce réseau.                    |
| **Ports du pont**      | `ens21`              | L'interface physique connectée au réseau `stuSan`.     |


hyp-2

| Champ                | Valeur              | Rôle                                                 |
| :------------------- | :------------------ | :--------------------------------------------------- |
| **Nom**              | `san`               | Identifiant du pont.                                 |
| **Adresse IP / CIDR**  | `10.250.0.117/24`     | Adresse du serveur sur ce réseau.                    |
| **Ports du pont**      | `ens21`              | L'interface physique connectée au réseau `stuSan`.     |




***

### Étape 2 : Créer le Pont de Migration (`migration`)

Ce réseau sera exclusivement utilisé pour déplacer les machines virtuelles d'un hyperviseur à l'autre. Le fait de l'isoler évite de saturer le réseau de gestion ou de stockage.


1.  Remplissez les champs comme suit :

hyp-1

| Champ                | Valeur              | Rôle                                                 |
| :------------------- | :------------------ | :--------------------------------------------------- |
| **Nom**              | `migration`         | Identifiant du pont.                                 |
| **Adresse IP / CIDR**  | `10.250.1.17/24`     | Adresse du serveur sur ce réseau.                    |
| **Ports du pont**      | `ens20`              | L'interface physique connectée au réseau `stuMig`.     |

hyp-2

| Champ                | Valeur              | Rôle                                                 |
| :------------------- | :------------------ | :--------------------------------------------------- |
| **Nom**              | `migration`         | Identifiant du pont.                                 |
| **Adresse IP / CIDR**  | `10.250.1.117/24`     | Adresse du serveur sur ce réseau.                    |
| **Ports du pont**      | `ens20`              | L'interface physique connectée au réseau `stuMig`.     |

***

### Étape 3 : Créer le Pont pour les VMs (`vmNet`)

Ce pont agira comme un commutateur virtuel pour toutes vos machines virtuelles. En activant l'option "VLAN aware", il pourra trier et diriger le trafic vers les VMs en fonction des étiquettes VLAN. Il n'a pas besoin de sa propre adresse IP, car il ne fait que transmettre le trafic.

1.  Remplissez les champs comme suit :

hyp-1

| Champ                | Valeur              | Rôle                                                 |
| :------------------- | :------------------ | :--------------------------------------------------- |
| **Nom**              | `vmnets`             | Identifiant du pont.                                 |
| **Ports du pont**      | `ens19`              | L'interface physique connectée au réseau `stuVmNet`. |
| **VLAN aware**       | `☑️ (Coché)`         | Permet au pont de comprendre et gérer les VLANs.     |

hyp-2

| Champ                | Valeur              | Rôle                                                 |
| :------------------- | :------------------ | :--------------------------------------------------- |
| **Nom**              | `vmnets`             | Identifiant du pont.                                 |
| **Ports du pont**      | `ens19`              | L'interface physique connectée au réseau `stuVmNet`. |
| **VLAN aware**       | `☑️ (Coché)`         | Permet au pont de comprendre et gérer les VLANs.     |


voici nos linux bridges :

![image1](https://github.com/user-attachments/assets/c1da1b6a-1e31-44dd-a2fb-0e5b8a38eaa5)
![image2](https://github.com/user-attachments/assets/3380167f-472b-4d36-be33-96ad4ba244d3)


***

### Étape 4 : Appliquer la Configuration

Une fois les trois ponts créés, un bouton **"Appliquer la configuration"** apparaîtra en haut. Cliquez dessus pour activer tous les changements réseau. Votre hyperviseur est maintenant prêt.
```

## Création du Cluster

Initialisation sur hyps1701 : Via Datacenter > Cluster > Create Cluster, le cluster cluster-17 a été créé en utilisant le pont migration comme lien de communication.

Jonction de hyps1702 : Les informations de jonction ont été copiées de hyps1701 et utilisées sur hyps1702 (Datacenter > Cluster > Join Cluster) pour lier le second nœud.

Finalisation : Dans Datacenter > Options > Migration Settings, le réseau de migration a été explicitement défini sur 10.250.1.17/24 pour garantir l'utilisation du chemin dédié.

![image](https://github.com/user-attachments/assets/ea92928c-6779-48d3-9b62-6de4722f6e80)

