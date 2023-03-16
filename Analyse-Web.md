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


Solution | Prix | Performance | Documentation | Système d'exploitation
-- | -- | -- | -- | --
Apache | Gratuit | Mauvaise performance en statique¹, meilleur en dynamique² | Bonne documentation | Linux et Windows
NGINX | Gratuit | Très bonne performance¹² | Bonne documentation | Linux et Windows
Microsoft IIS | Gratuit | Performances moyenne³| documentation officielle par Microsoft| Uniquement Windows

Pour comparer les différentes solution, nous nous sommes basé sur trois critères principaux : 
### Le Prix
C'est un critère qui est très important à prendre en compte, puisque les licences payantes peuvent rajouter des problème de budget pour le client.

### La performance
Cela tombe sous le sens, quand on met un site en ligne, on ne veut pas qu'il soit lent. Cependant bien que certaines solutions apportent une performance nettement supérieur à d'autre sur les benchmarks, dans notre cas les site web ne seront pas de taille suffisamment importante pour impacter la performance. C'est pourquoi ce critère n'est pas éliminatoire. 


1.[Benchmark Apache et Nginx](https://www.rootusers.com/linux-web-server-performance-benchmark-2016-results/)

2.[Benchmark IIS](https://www.rootusers.com/windows-iis-speed-test-benchmark-2017-results/)

3.[Analyse entre Apache et Nginx](https://hackr.io/blog/nginx-vs-apache#:~:text=2.-,Performance,-Apache%20vs%20NGINX)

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
