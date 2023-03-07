# Analyse Cloud
## 1. Fonctionnalités demandées dans le cahier des charges

- Délocalisation des services dans le Cloud.
- Accès sécurisé aux services

## 2. Identification des besoins techniques

Afin de répondre à la délocalisation des services WoodyToys, il faudra passer par un Cloud qui n'est autre qu'un service d'hébergement. Il en existe énormément et chacun ont leurs avantages et inconvénients. A voir celui qui sera le plus optimisé à notre projet.  
Ensuite, afin de mettre en place une connexion sécurisée aux services, il sera important de bien démarquer les différents services dans des "zones" différentes.
1.  Une zone DMZ, qui sera la zone dite Publique étant donné que celle-ci sera accessible par les clients depuis l'extérieur tout autant que par les employés. Pour sécuriser la DMZ un minimum, un pare-feu sera mis en place et on donnera à la zone une adresse IP Publique.
2.  Une zone interne, qui sera seulement accessible par les employés. Pour faire croire à la zone que l'employé est connecté dans le même réseau, il faudra établir un VPN (Virtual Private Network). Ce VPN sera une route sécurisée de n'importe quel réseau, vers le réseau dit interne.

## 3.Identification des choix architecturaux à poser

Plusieurs alternatives sont possibles : 

Les services d'hébergement cloud les plus connus sont AWS, Azure; Heroku.
Chacun présente ses avantages et inconvénients, cependant avec les services offerts par GitHub Student, il est possible d’obtenir un version de test pour étudiant de plusieurs de ces services, comme Azure.  En plus d’être gratuit pour nous, cela nous permet de garder un choix professionnel avec plus de documentation et d’aide qu’un service gratuit.


