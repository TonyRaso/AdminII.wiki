
![Schema_container](https://github.com/TonyRaso/AdminII/assets/107679535/7bff54f5-a383-44cd-81d2-766bc7eac892)


# Explication : 

Dans cet environnement de conteneurisation, nous avons une zone DMZ accessible par internet, qui regroupe quatre conteneurs :

Un conteneur hébergeant le serveur web externe, qui contient 2 pages. Un site de vente b2b dynamique et un site "vitrine" statique. 
Un conteneur hébergeant le serveur de mail, permettant de stocker les données des utilisateurs liées aux courriers électroniques, ainsi que le service de messagerie.
Un conteneur hébergeant le serveur DNS externe.

Ensuite, dans la Trusted Zone, nous disposons de trois conteneurs :

Un conteneur dédié au serveur intranet.
Un conteneur dédié au résolveur interne.
Un conteneur destiné au service Soa.


Nous retrouvons ensuite les différents utilisateurs, répartis dans des conteneurs en fonction de leurs rôles (Direction, Atelier, Entrepot), au sein d'un réseau local (LAN).

Enfin, pour des raisons de sécurité, nous avons positionné la base de données dans une zone interne distincte. Elle est hébergée dans un conteneur spécifique, qui ont pour objectif de sauvegarder et stocker les données essentielles aux différents services.
