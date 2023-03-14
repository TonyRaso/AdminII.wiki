# Analyse web

## 1.Fonctionalités demandées dans le cahier des charges
Le client a besoin d'héberger 3 sites : 
* Un site de vitrine statique accessible au public 
* Un site en B2B dynamique pour les revendeurs
* Un ERP dynamique accessible uniquement en interne

## 2.Besoins techniques
On devra donc héberger 3 sites dont deux qui auront besoin d'un accès à une base de données.

Les sites dynamiques se baseront sur les technologies PHP et Mysql. 

Alors que le site statique sera simplement implémenté avec du HTML/CSS.


## 3.Choix des solutions logicielles
### Présentation des logiciels
Apache est un service web gratuit très populaire, de nombreux site sont réalisé car il s'est imposé comme le plus populaire depuis sa création en 1995.
De ce fait de nombreux exemples/tutos et documentations sont disponible.

Nginx est de plus en plus populaire, en 2019 il est même passé devant Apache en terme de popularité. Il est considéré comme un des plus performants grâce à la gestion de ses appels systèmes

Microsoft IIS est un service proposé par Microsoft, il est moins répandu que Apache ou Nginx. Il est tout aussi performant que ses concurrents et est un peu plus sécurisé mais contrairement à eux, son développement n'est pas open source et son utilisation est limité à Windows.

### Comparatifs des logiciels


Solution | Configuration | Utilisation des ressources | Sécurité | Virtual Hosting | Prix | Performance | Documentation
-- | -- | -- | -- | -- | -- | -- | --
Apache | une syntaxe de configuration plus complexe et verbeuse, ce qui peut le rendre plus difficile à configurer et à maintenir | Apache peut consommer plus de ressources système, en particulier lorsqu'il gère un grand nombre de demandes simultanées | Robuste, mais est configuré pour être plus flexible et peut nécessiter une configuration supplémentaire pour renforcer la sécurité | est souvent considéré comme plus convivial pour les débutants | Gratuit | *Statique : Lent *Dynamique : Rapide | Très complète avec plein d'exemples
NGINX | une syntaxe de configuration plus simple et plus rationalisée, ce qui le rend plus facile à configurer et à dépanner. | NGINX a une empreinte mémoire plus petite et peut gérer plus de connexions simultanées avec moins de ressources. | Robuste, souvent préféré dans les environnements hautement sécurisés en raison de sa surface d'attaque plus petite et de sa configuration par défaut plus sécurisée | considéré comme plus efficace et plus sécurisé pour le virtual hosting en raison de son architecture basée sur les événements et de sa configuration flexible | Gratuit | **Léger et très rapide | Complète

### Choix du logiciel
Compte tenu du cadre du projet décris dans le cahier des charges, nous avons choisis d'utiliser Apache. 
Les plus grands avantages étant sa prise en main plus facile, de plus que nous avons déjà un peu d'expérience avec cet outil, sa grande documentation et sa disponibilité sur Ubuntu en plus de son intégration de module gérant le PHP.

[Schéma du réseau](https://github.com/TonyRaso/AdminII/files/10910298/Star.Network.Template.pdf)

## Bibliographie
* [1] Wikipédia, [Serveur web](https://fr.wikipedia.org/wiki/Serveur_web) , mis à jour le 12/02/2023,  consulté le 14/03/23 
* [2] Wikipédia, [Apache HTTP Server](https://fr.wikipedia.org/wiki/Apache_HTTP_Server), mis à jour le 9/02/2023, consulté le 14/03/23 
* [3] Wikipédia, [NGINX](https://fr.wikipedia.org/wiki/NGINX), mis à jour le 30/06/2021, consulté le 14/03/23 
* [4] Hostinger, [NGINX vs Apache – Choosing the Best Web Server in 2023](www.hostinger.com/tutorials/nginx-vs-apache-what-to-use/), publié  le 21/12/2022, consulté le 14/03/23 
* [5] Wikipédia, [Internet_Information_Services](https://fr.wikipedia.org/wiki/Internet_Information_Services), mis à jour le 19/09/2022, consulté le 14/03/23 
* [6] Upguard, [IIS vs Apache: Which is the Best Web Server?](https://www.upguard.com/blog/iis-apache), publié le 10/05/2022, consulté le 14/03/23 
