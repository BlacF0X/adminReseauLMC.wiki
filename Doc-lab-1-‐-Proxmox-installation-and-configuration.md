Welcome to the adminReseauLMC wiki!

Names of students : 

- Breitenstein Lucas
- Stocq Martin 
- Mertens Corentin 


Installation de pfsense : 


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


Apres cela nous nous connectons a pfsense sur notre jump server :


