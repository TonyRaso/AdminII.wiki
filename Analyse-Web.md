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

* Nginx est de plus en plus populaire[3], en 2019 il est même passé devant Apache en terme de popularité. Il est considéré comme un des plus performants[7].

* Microsoft IIS est un service proposé par Microsoft, il est moins répandu que Apache ou Nginx. Il est tout aussi performant[8] que ses concurrents mais contrairement à eux, son développement n'est pas open source et son utilisation est limité à Windows[6].

### Comparatifs des logiciels

Pour comparer les différentes solution, nous nous sommes basé sur quatre critères principaux : 
### Le Prix
C'est un critère qui est très important à prendre en compte, puisque les licences payantes peuvent rajouter des problème de budget pour le client.

### La performance
Cela tombe sous le sens, quand on met un site en ligne, on ne veut pas qu'il soit lent. Cependant bien que certaines solutions apportent une performance nettement supérieur à d'autre sur les benchmarks, dans notre cas les site web ne seront pas de taille suffisamment importante pour impacter la performance. C'est pourquoi ce critère n'est pas éliminatoire. 

### Système d'exploitation
Ce critère est primordial. Car un service qui ne tournerait pas sur un système d'exploitation précis rendrait le choix de serveurs plus compliqué.  

### Support de PHP

Ce critère est très important puisque dans notre entreprise, les sites dynamiques doivent être écrits en PHP. Il est donc évident qu'une solution qui ne rendrait la mise en place plus difficile d'apache serait un énorme désavantage.


Solution | Prix | Performance | Documentation | Système d'exploitation | PHP
-- | -- | -- | -- | -- | -- 
Apache | Gratuit | Mauvaise performance en statique[7], meilleur en dynamique[8] | Bonne documentation | Linux et Windows | Support intégré dans les modules d'apache 
NGINX | Gratuit | Très bonne performance[7,8] | Bonne documentation | Linux et Windows | installation supplémentaire[10]
Microsoft IIS | Gratuit | Performances moyenne[9]| documentation officielle par Microsoft| Uniquement Windows | installation supplémentaire [11]

### Arguments supplémentaires

* Nginx permet de gérer les requêtes bien plus rapidement que ses concurrents ce qui est un atout majeur dans une grande entreprise qui s'attend à de nombreuses visites. 

## 4.Architecture de la solution

Au vu du besoin d'héberger plusieurs site. Nous devons envisager une architecture spécifique pour notre entreprise.
Nous aurons besoin de deux serveurs : 
* Un premier serveur qui supportera le site interne. Celui-ci ne devra être accessible que depuis le réseaux interne.

* Le deuxième serveur lui sera en plus accessible depuis l'extérieur. De plus, il devra présenter deux pages différentes, la page statique (vitrine) et la page dynamique (b2b). 
Pour ce faire, il est possible de le faire par Virtual hosting. Par exemple, Apache rend possible le Virtual hosting par nom. Il est alors facile d'héberger sur le même serveur deux pages différentes en les nommant différemment et en le précisant dans les fichiers de configuration apache. 

## 5.Choix du logiciel

Après la comparaison des logiciels, nous pouvons éliminer Microsoft IIS car il n'est pas utilisable sous linux mais uniquement sous Windows.

Il reste à départager Apache et Nginx. D'un point de vu professionnel Nginx serait la meilleur solution car il est tout aussi complet que Apache mais peut gérer de nombreuses requêtes en même temps et de manière plus efficace[4], plus l'entreprise est importante plus la question de la performance sera importante. 

Une nuance peut tout de même être faite entre une page statique et une dynamique. Dans le premier cas, Nginx est beaucoup plus performants en ayant des temps de réponse plus de deux fois plus rapide que Apache tout en utilisant moins de mémoire. Néanmoins, sur une page dynamique le fait que Nginx ne puisse pas supporter du contenu dynamique nativement et doit alors faire appel à un processus externe et attendre sa réponse réduit grandement les performances. Toujours est-il, les temps de réponses de Nginx reste tout de même égaux aux performances de Apache sur des sites dynamique. [9]

Par contre, l'installation et l'utilisation de PHP est plus facile sur un serveur Apache grâce à sa prise en charges de nombreux modules. Bien que l'installation de PHP reste possible sur Nginx.

Au final, dans notre cadre de projet d'étudiant, nous allons utilisé Apache car ses modules pour gérer le 
PHP en plus de l'expérience des membres du groupe sont des avantages de plus grandes valeur dans le cade de notre projet. De plus que dans notre projet, nous n'allons pas devoir gérer de nombreuses requêtes, ce qui réduit l'impact de l'avantage principal de Nginx.

## Bibliographie
* [1] Wikipédia, [Serveur web](https://fr.wikipedia.org/wiki/Serveur_web) , mis à jour le 12/02/2023,  consulté le 14/03/23 
* [2] Wikipédia, [Apache HTTP Server](https://fr.wikipedia.org/wiki/Apache_HTTP_Server), mis à jour le 9/02/2023, consulté le 14/03/23 
* [3] Wikipédia, [NGINX](https://fr.wikipedia.org/wiki/NGINX), mis à jour le 30/06/2021, consulté le 14/03/23 
* [4] Hostinger, [NGINX vs Apache – Choosing the Best Web Server in 2023](www.hostinger.com/tutorials/nginx-vs-apache-what-to-use/), publié  le 21/12/2022, consulté le 14/03/23 
* [5] Wikipédia, [Internet_Information_Services](https://fr.wikipedia.org/wiki/Internet_Information_Services), mis à jour le 19/09/2022, consulté le 14/03/23 
* [6] Upguard, [IIS vs Apache: Which is the Best Web Server?](https://www.upguard.com/blog/iis-apache), publié le 10/05/2022, consulté le 14/03/23 
* [7] [Benchmark Apache et Nginx](https://www.rootusers.com/linux-web-server-performance-benchmark-2016-results/), publié le 09/03/2016, consulté le 14/03/2023
* [8] [Benchmark IIS](https://www.rootusers.com/windows-iis-speed-test-benchmark-2017-results/), publié le 10/01/2017, consulté le 14/03/2023
* [9] [Analyse entre Apache et Nginx](https://hackr.io/blog/nginx-vs-apache#:~:text=2.-,Performance,-Apache%20vs%20NGINX), publié le 13/12/2022, consulté le 14/03/2023
* [10] [Installation de PHP sur Nginx](https://www.rosehosting.com/blog/how-to-install-php-7-4-with-nginx-on-ubuntu-20-04/), publié le 31/03/2021, consulté le 05/06/2023
* [11] [Installation de PHP sur Microsoft IIS](https://learn.microsoft.com/en-us/iis/application-frameworks/install-and-configure-php-on-iis/install-and-configure-php), publié le 16/03/2022, consulté le 05/06/2023