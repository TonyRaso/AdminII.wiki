# Analyse web

## 1.Fonctionalités demandées dans le cahier des charges
Le client a besoin d'héberger 3 sites : 
un site de vitrine et deux sites connecté à une base de données. 

## 2.Besoins techniques
On devra donc pouvoir héberger 3 sites dont certains qui auront besoin d'un accès à une base de données.
Les sites dynamiques utilisent PHP et Mysql



## 3.Choix des solutions logicielles
### Comparaison des logiciels
Apache est un service web gratuit très populaire, de nombreux site sont réalisé car il s'est imposé comme le plus populaire depuis sa création en 1995.
De ce fait de nombreux exemples/tutos et documentations sont disponible.

Nginx est de plus en plus populaire, en 2019 il est même passé devant Apache en terme de popularité. Il est considéré comme un des plus performants grâce à la gestion de ses appels systèmes

Microsoft IIS est un service proposé par Microsoft, il est moins répandu que Apache ou Nginx. Il est tout aussi performant que ses concurrents et est un peu plus sécurisé mais contrairement à eux, son développement n'est pas open source et son utilisation est limité à Windows.

### Choix du logiciel
Compte tenu du cadre du projet décris dans le cahier des charges, nous avons choisis d'utiliser Apache. 
Les plus grands avantages étant sa prise en main plus facile, de plus que nous avons déjà un peu d'expérience avec cet outil, sa grande documentation et sa disponibilité sur Ubuntu en plus de son intégration de module gérant le PHP.

[Schéma du réseau](https://github.com/TonyRaso/AdminII/files/10910298/Star.Network.Template.pdf)

## Bibliographie
* https://fr.wikipedia.org/wiki/Serveur_web
* https://fr.wikipedia.org/wiki/Apache_HTTP_Server
* https://fr.wikipedia.org/wiki/NGINX
* https://www.hostinger.com/tutorials/nginx-vs-apache-what-to-use/#:~:text=The%20main%20difference%20between%20NGINX,to%20have%20generally%20better%20performance
* https://fr.wikipedia.org/wiki/Internet_Information_Services
* https://www.upguard.com/blog/iis-apache
