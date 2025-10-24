Welcome to the adminReseauLMC wiki!

Names of students : 

- Breitenstein Lucas
- Stocq Martin 
- Mertens Corentin 

## Installation de pfsense : 

On se rend dans la console du Firewall (fnws1701) via l'Hyp04. On procède à l'installation de pfsense sur celui-ci. 
On configure l'ip statique : _**172.31.90.17**_, la default gateway et DNS sont similaires : **_172.31.90.254_**.

<img src="https://github.com/user-attachments/assets/ee027c50-75ac-4e35-9363-3d2ea903d2a0" alt="image" style="max-width:800px; width:100%; height:auto; display:block; margin:auto;" />

Arrivé à ce terminal on peut assigner et configurer chaque interfaces (WAN, LAN, OPT1).

<img src="https://github.com/user-attachments/assets/b14c4469-b97b-401a-9526-1e9d95b820f7" alt="image" style="max-width:800px; width:100%; height:auto; display:block; margin:auto;" />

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
[https://remmina.org/](https://remmina.org/)

<img src="https://github.com/user-attachments/assets/483263a0-87f4-431d-8668-f0f067765524" alt="image" style="max-width:800px; width:100%; height:auto; display:block; margin:auto;" />
<img src="https://github.com/user-attachments/assets/0c048007-bb3b-4afd-8e62-5e1b20b4fe70" alt="image" style="max-width:800px; width:100%; height:auto; display:block; margin:auto;" />

Nous somme connecté sur le jumpserver via notre identifiant _stu17_ et notre mot de passe.

<img src="https://github.com/user-attachments/assets/7be229b8-28c4-4ee4-8be8-ac98dd858703" alt="image-1" style="max-width:800px; width:100%; height:auto; display:block; margin:auto;" />

On se connecte avec nos identifiants. 

<img src="https://github.com/user-attachments/assets/ca7a6c79-a4c8-43f0-95a5-8f993278cd95" alt="Screenshot from 2025-10-23 15-35-52" style="max-width:800px; width:100%; height:auto; display:block; margin:auto;" />

Maintenant que nous somme connecter à pfsense, on peut passer à la configuration de l'interface VLAN. 

In the Interfaces > Assignments > VLANs menu create a VLAN with GID0 as VLAN tag.
Attach it to VMNet(OPT1).

<img src="https://github.com/user-attachments/assets/eca27ab1-c2c6-497c-9552-3bd71046d5ea" alt="image-2" style="max-width:800px; width:100%; height:auto; display:block; margin:auto;" />

On crée le VLAN sur l'interface vtnet2 avec le TAG 170.

<img src="https://github.com/user-attachments/assets/829611e7-4d80-419a-a28d-9e85e656830f" alt="image-3" style="max-width:800px; width:100%; height:auto; display:block; margin:auto;" />

Maitenant, on crée l'interface OPT2 basée sur le VLAN 170.

Configuration : 

- IP : __10.17.0.254__ **(ATTENTION en /24)**
- IPV4 Configuration Type : __Static IPV4__

<img src="https://github.com/user-attachments/assets/163a507d-c0e3-43aa-bdf3-fddd7475fb28" alt="image-4" style="max-width:800px; width:100%; height:auto; display:block; margin:auto;" />

Maintenant dans Firewall, Rules, OPT2. On configure la "règle" du firewall. 

<img src="https://github.com/user-attachments/assets/db64210f-3a5f-4b7a-a37a-66e1d2165058" alt="image-5" style="max-width:800px; width:100%; height:auto; display:block; margin:auto;" />

Et enfin, le serveur DHCP qui aura une pool range de 10.17.0.50 à 10.17.0.100.

ATTENTION à bien changer le DHCP Backend en Kea DHCP (dans advanced/networking).

<img src="https://github.com/user-attachments/assets/3e35c494-aadd-4ab9-b011-d70d5bc03627" alt="image-19" style="max-width:800px; width:100%; height:auto; display
