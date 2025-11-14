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

| Champ                | Valeur              | Rôle                                                 |
| :------------------- | :------------------ | :--------------------------------------------------- |
| **Nom**              | `san`               | Identifiant du pont.                                 |
| **Adresse IP / CIDR**  | `10.250.0.X/24`     | Adresse du serveur sur ce réseau.                    |
| **Ports du pont**      | `ensX`              | L'interface physique connectée au réseau `stuSan`.     |
| **MTU**              | `9000`              | Active les Jumbo Frames pour de meilleures performances. |

*Note : Remplacez `X` par votre GID (ou 1GID sur le 2ème serveur).*

***

### Étape 2 : Créer le Pont de Migration (`migration`)

Ce réseau sera exclusivement utilisé pour déplacer les machines virtuelles d'un hyperviseur à l'autre. Le fait de l'isoler évite de saturer le réseau de gestion ou de stockage.

1.  Allez dans `Réseau` > `Créer` > `Pont Linux`.
2.  Remplissez les champs comme suit :
| Champ                | Valeur              | Rôle                                                 |
| :------------------- | :------------------ | :--------------------------------------------------- |
| **Nom**              | `migration`         | Identifiant du pont.                                 |
| **Adresse IP / CIDR**  | `10.250.1.X/24`     | Adresse du serveur sur ce réseau.                    |
| **Ports du pont**      | `ensY`              | L'interface physique connectée au réseau `stuMig`.     |

*Note : Remplacez `X` par votre GID (ou 1GID sur le 2ème serveur).*

***