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



![alt text](image-1.png)

On se connecte avec nos identifiants. 

![alt text](<Screenshot from 2025-10-23 15-35-52.png>)


Maintenant que nous somme connecter à pfsense, on peut passer à la configuration de l'interface VLAN. 

In the Interfaces > Assignments > VLANs menu create a VLAN with GID0 as VLAN tag.
Attach it to VMNet(OPT1).

![alt text](image-2.png)

On crée le VLAN sur l'interface vtnet2 avec le TAG 170.

![alt text](image-3.png)

Maitenant, on crée l'interface OPT2 basée sur le VLAN 170.

Configuration : 

- IP : __10.17.0.254__ **(ATTENTION en /24)**
- IPV4 Configuration Type : __Static IPV4__

![alt text](image-4.png)

Maintenant dans Firewall, Rules, OPT2. On configure la "règle" du firewall. 

![alt text](image-5.png)

Et enfin, le serveur DHCP qui aura une pool range de 10.17.0.50 à 10.17.0.100.

ATTENTION à bien changer le DHCP Backend en Kea DHCP (dans advanced/networking).

![alt text](image-19.png)

![alt text](image-6.png)

Le Firewall est bien configuré et prêt. 





## Installation de Proxmox sur hyps1701


![alt text](image-7.png)


Attention à bien mettre la target disk en 8.00 GB

![alt text](image-8.png)

Créer son mot de passe et adresse mail. 

![alt text](<Screenshot from 2025-10-23 16-18-21.png>)

Management Network Configuration 

Attention à bien changer le hostname(FQDN) et l'ip address.

![alt text](image-9.png)

Récapitulatif des informations de configuration : 


![alt text](image-10.png)


On se connecte à la nouvelle adresse donnée juste après l'installation dans le terminal 

![alt text](image-11.png)

Un fois connecté à l'adresse via pfsense (172.31.80.17:8006).  
Se connecter mettant root comme identifiant et en laissant linux PAM.

![alt text](image-12.png)

Création d'un linux bridge sur l'hyperviseur.

![alt text](image-13.png)

Configuration du stockage en mirroir 

![alt text](image-14.png)

Aller dans le disque local de l'hyperviseur
On télécharge l'image de l'ISO sur la machine même. 

![alt text](image-15.png)

Création du linux vlan 

![alt text](image-17.png)

Ping de 10.17.0.254

![alt text](image-18.png)

Création de la VM 


![alt text](image-20.png)