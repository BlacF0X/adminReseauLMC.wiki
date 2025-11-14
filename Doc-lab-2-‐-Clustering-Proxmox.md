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

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/1ae432eb-d96c-4268-ad0b-7bb9692ccd7c" />



## 1. Identifier mes interfaces
Je vais dans Réseau et je repère les noms des interfaces physiques qui sont connectées aux réseaux stuSan, stuMig et stuVmNet.

## 2. Créer les ponts
Dans l'onglet Réseau, je clique sur Créer > Pont Linux pour chacun des ponts suivants :

Pont san

Nom : san

IP : 10.250.0.GID/24 (ou .1GID sur le 2ème serveur)

Interface physique : Le nom de l'interface du réseau stuSan.

MTU : 9000

Pont migration

Nom : migration

IP : 10.250.1.GID/24 (ou .1GID sur le 2ème serveur)

Interface physique : Le nom de l'interface du réseau stuMig.

Pont vmNet

Nom : vmNet

Interface physique : Le nom de l'interface du réseau stuVmNet.

Case à cocher : VLAN aware.

IP : Je ne mets rien.

## 3. Appliquer
Une fois les 3 ponts créés, je clique sur Appliquer la configuration.




