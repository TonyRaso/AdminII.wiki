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
* Apache est un service web gratuit très populaire, de nombreux site sont réalisé car il s'est imposé comme le plus populaire[1] depuis sa création en 1995. De ce fait de nombreux exemples/tutos et documentations sont disponible.

* Nginx est de plus en plus populaire[3], en 2019 il est même passé devant Apache en terme de popularité. Il est considéré comme un des plus performants¹.

* Microsoft IIS est un service proposé par Microsoft, il est moins répandu que Apache ou Nginx. Il est tout aussi performant² que ses concurrents mais contrairement à eux, son développement n'est pas open source et son utilisation est limité à Windows[6].

### Comparatifs des logiciels

Pour comparer les différentes solution, nous nous sommes basé sur trois critères principaux : 
### Le Prix
C'est un critère qui est très important à prendre en compte, puisque les licences payantes peuvent rajouter des problème de budget pour le client.

### La performance
Cela tombe sous le sens, quand on met un site en ligne, on ne veut pas qu'il soit lent. Cependant bien que certaines solutions apportent une performance nettement supérieur à d'autre sur les benchmarks, dans notre cas les site web ne seront pas de taille suffisamment importante pour impacter la performance. C'est pourquoi ce critère n'est pas éliminatoire. 

### Système d'exploitation
Ce critère est primordial. Car un service qui ne tournerait pas sur un système d'exploitation précis rendrait le choix de serveurs plus compliqué.  

Solution | Prix | Performance | Documentation | Système d'exploitation
-- | -- | -- | -- | --
Apache | Gratuit | Mauvaise performance en statique¹, meilleur en dynamique² | Bonne documentation | Linux et Windows
NGINX | Gratuit | Très bonne performance¹² | Bonne documentation | Linux et Windows
Microsoft IIS | Gratuit | Performances moyenne³| documentation officielle par Microsoft| Uniquement Windows

### Arguments supplémentaires
* Apache et sa prise en charges de nombreux modules dont celui de PHP est dans ce projet un atout majeur car il rend l'implémentation de PHP plus simple, de plus l'utilisation de PHP est imposée.

* Nginx permet de gérer les requêtes bien plus rapidement que ses concurrents ce qui est un atout majeur dans une grande entreprise qui s'attend à de nombreuses visites. 

## 4.Choix du logiciel

Après la comparaison des logiciels, nous pouvons éliminer Microsoft IIS car il n'est pas utilisable sous linux mais uniquement sous Windows.

Il reste à départager Apache et Nginx. D'un point de vu professionnel Nginx serait la meilleur solution car il est tout aussi complet que Apache mais peut gérer de nombreuses requêtes en même temps et de manière plus efficace[4], plus l'entreprise est importante plus la question de la performance sera importante. 

Cependant dans notre cadre de projet d'étudiant, nous allons utilisé Apache car ses modules pour gérer le 
PHP en plus de l'expérience des membres du groupe sont des avantages de plus grandes valeur dans le cade de notre projet. De plus que dans notre projet, nous n'allons pas devoir gérer de nombreuses requêtes, ce qui réduit l'impact de l'avantage principal de Nginx.

## Bibliographie
* [1] Wikipédia, [Serveur web](https://fr.wikipedia.org/wiki/Serveur_web) , mis à jour le 12/02/2023,  consulté le 14/03/23 
* [2] Wikipédia, [Apache HTTP Server](https://fr.wikipedia.org/wiki/Apache_HTTP_Server), mis à jour le 9/02/2023, consulté le 14/03/23 
* [3] Wikipédia, [NGINX](https://fr.wikipedia.org/wiki/NGINX), mis à jour le 30/06/2021, consulté le 14/03/23 
* [4] Hostinger, [NGINX vs Apache – Choosing the Best Web Server in 2023](www.hostinger.com/tutorials/nginx-vs-apache-what-to-use/), publié  le 21/12/2022, consulté le 14/03/23 
* [5] Wikipédia, [Internet_Information_Services](https://fr.wikipedia.org/wiki/Internet_Information_Services), mis à jour le 19/09/2022, consulté le 14/03/23 
* [6] Upguard, [IIS vs Apache: Which is the Best Web Server?](https://www.upguard.com/blog/iis-apache), publié le 10/05/2022, consulté le 14/03/23 

## Benchmark

¹[Benchmark Apache et Nginx](https://www.rootusers.com/linux-web-server-performance-benchmark-2016-results/)

²[Benchmark IIS](https://www.rootusers.com/windows-iis-speed-test-benchmark-2017-results/)

³[Analyse entre Apache et Nginx](https://hackr.io/blog/nginx-vs-apache#:~:text=2.-,Performance,-Apache%20vs%20NGINX)