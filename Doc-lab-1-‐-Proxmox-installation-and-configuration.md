Welcome to the adminReseauLMC wiki!

Names of students : 

- Breitenstein Lucas
- Stocq Martin 
- Mertens Corentin 


## Installation de pfsense : 


On se rend dans la console du Firewall (fnws1701) via l'Hyp04. On procède à l'installation de pfsense sur celui-ci. 
On configure l'ip statique : _**172.31.90.17**_, la default gateway et DNS sont similaires : **_172.31.90.254_**.

<img width="995" height="552" alt="image" src="https://github.com/user-attachments/assets/ee027c50-75ac-4e35-9363-3d2ea903d2a0" />

Arrivé à ce terminal on peut assigner et configurer chaque interfaces (WAN, LAN, OPT1).

<img width="995" height="552" alt="image" src="https://github.com/user-attachments/assets/b14c4469-b97b-401a-9526-1e9d95b820f7" />

En choississant l'option 2 on peut voir les interfaces disponibles. Et ensuite sélectionner celle que l'ont veut configurer.

**WAN** : 

- IP : 172.31.90.17/24
- Default gateway : _Yes_
- IPV6 : _No_
- New IPV6 address : _Enter_
- DHCP Server : _No_
- Revert to HTTP : _No_

**LAN** : 

- DHCP : _No_
- IP : _172.31.80.217/24_
- IPV6 : _No_
- DHCP Server : _No_
- Revert to HTTP : _No_

Maintenant nous avons accès au pfsens à l'adresse : 

En étant sur Linux, nous avons donc du installer Remmina qui donne la possibilité de se connecter à un bureau distant. 
https://remmina.org/

<img width="1559" height="591" alt="image" src="https://github.com/user-attachments/assets/483263a0-87f4-431d-8668-f0f067765524" />
<img width="733" height="520" alt="image" src="https://github.com/user-attachments/assets/0c048007-bb3b-4afd-8e62-5e1b20b4fe70" />

Nous somme connecté sur le jumpserver via notre identifiant _stu17_ et notre mot de passe.

<img width="1920" height="1080" alt="image-1" src="https://github.com/user-attachments/assets/7be229b8-28c4-4ee4-8be8-ac98dd858703" />

On se connecte avec nos identifiants. 

<img width="1920" height="1042" alt="Screenshot from 2025-10-23 15-35-52" src="https://github.com/user-attachments/assets/ca7a6c79-a4c8-43f0-95a5-8f993278cd95" />

Maintenant que nous somme connecter à pfsense, on peut passer à la configuration de l'interface VLAN. 

In the Interfaces > Assignments > VLANs menu create a VLAN with GID0 as VLAN tag.
Attach it to VMNet(OPT1).

<img width="1920" height="1080" alt="image-2" src="https://github.com/user-attachments/assets/eca27ab1-c2c6-497c-9552-3bd71046d5ea" />

On crée le VLAN sur l'interface vtnet2 avec le TAG 170.

<img width="1920" height="1080" alt="image-3" src="https://github.com/user-attachments/assets/829611e7-4d80-419a-a28d-9e85e656830f" />

Maitenant, on crée l'interface OPT2 basée sur le VLAN 170.

Configuration : 

- IP : __10.17.0.254__ **(ATTENTION en /24)**
- IPV4 Configuration Type : __Static IPV4__

<img width="1920" height="1080" alt="image-4" src="https://github.com/user-attachments/assets/163a507d-c0e3-43aa-bdf3-fddd7475fb28" />

Maintenant dans Firewall, Rules, OPT2. On configure la "règle" du firewall. 

<img width="902" height="798" alt="image-5" src="https://github.com/user-attachments/assets/db64210f-3a5f-4b7a-a37a-66e1d2165058" />

Et enfin, le serveur DHCP qui aura une pool range de 10.17.0.50 à 10.17.0.100.

ATTENTION à bien changer le DHCP Backend en Kea DHCP (dans advanced/networking).

<img width="1870" height="846" alt="image-19" src="https://github.com/user-attachments/assets/3e35c494-aadd-4ab9-b011-d70d5bc03627" />

<img width="1920" height="1001" alt="image-6" src="https://github.com/user-attachments/assets/bcd03c74-6f8f-4252-9ef3-458bdfe5d1cc" />

Le Firewall est bien configuré et prêt. 





## Installation de Proxmox sur hyps1701

<img width="1920" height="811" alt="image-7" src="https://github.com/user-attachments/assets/00001e1c-d353-43a8-8344-4d8f9e7cefe6" />

Attention à bien mettre la target disk en 8.00 GB

<img width="882" height="554" alt="image-8" src="https://github.com/user-attachments/assets/5edbede3-8f39-4f24-ad3d-f7b85d09f115" />

Créer son mot de passe et adresse mail. 

<img width="1822" height="1077" alt="Screenshot from 2025-10-23 16-18-21" src="https://github.com/user-attachments/assets/5257df3a-4523-4ae6-8c89-2bc96aa9c4d5" />

Management Network Configuration 

Attention à bien changer le hostname(FQDN) et l'ip address.

<img width="1822" height="1077" alt="image-9" src="https://github.com/user-attachments/assets/2e7fbacb-6e8a-460e-98cc-12327d84e99c" />

Récapitulatif des informations de configuration : 

<img width="1822" height="1077" alt="image-10" src="https://github.com/user-attachments/assets/1f11becf-e7b5-4c71-be25-c0c64f870d7c" />

On se connecte à la nouvelle adresse donnée juste après l'installation dans le terminal 

<img width="1822" height="1077" alt="image-11" src="https://github.com/user-attachments/assets/7b61e211-63ca-4cf7-b1f1-a25c0d184f3f" />

Un fois connecté à l'adresse via pfsense (172.31.80.17:8006).  
Se connecter mettant root comme identifiant et en laissant linux PAM.

<img width="1920" height="1080" alt="image-12" src="https://github.com/user-attachments/assets/acd47cf3-4fdf-4605-88e5-caca423a26f0" />

Création d'un linux bridge sur l'hyperviseur.

<img width="1920" height="1080" alt="image-13" src="https://github.com/user-attachments/assets/1a641f51-46e1-4565-9879-18f793d07935" />

Configuration du stockage en mirroir 

<img width="1920" height="1080" alt="image-14" src="https://github.com/user-attachments/assets/c88dc63f-d9c8-4e57-a186-ec9fe876f24d" />

Aller dans le disque local de l'hyperviseur
On télécharge l'image de l'ISO sur la machine même. 

<img width="1920" height="1080" alt="image-15" src="https://github.com/user-attachments/assets/3eb4dc3c-409d-4ba2-b280-d2f01ac11326" />

Création du linux vlan 

<img width="1920" height="1080" alt="image-17" src="https://github.com/user-attachments/assets/3e8eaa45-1902-48b4-b097-babacc716aef" />

Ping de 10.17.0.254

<img width="1870" height="846" alt="image-18" src="https://github.com/user-attachments/assets/e033eaae-6455-45db-b004-e8045f765032" />

Création de la VM 

<img width="1920" height="1080" alt="image-20" src="https://github.com/user-attachments/assets/4f757cdf-d918-4bf4-8a33-a8958eeaed4d" />
