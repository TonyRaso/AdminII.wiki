# Analyse Cloud
## 1. Fonctionnalités demandées dans le cahier des charges

- Délocalisation des services dans le Cloud.
- Accès sécurisé aux services. 

L'accès sécurisé est particulièrement important dans le sens où tout le monde ne doit pas avoir accès aux services de l'entreprise. Etant donné que les services seront délocalisés sur un Cloud ils seront donc hébergés à distance, ce qui veut dire que l'accès à ceux-ci peut très vite être mal géré. Une solution d'accès via un VPN sera alors envisagé. 

## 2. Identification des besoins techniques

Afin de répondre à la délocalisation des services WoodyToys, il faudra passer par un Cloud qui n'est autre qu'un service d'hébergement. Il en existe énormément et chacun ont leurs avantages et inconvénients. A voir celui qui sera le plus optimisé à notre projet.  
Ensuite, afin de mettre en place une connexion sécurisée aux services, il sera important de bien démarquer les différents services dans des "zones" différentes.
1.  Une zone DMZ, qui sera la zone dite Publique étant donné que celle-ci sera accessible par les clients depuis l'extérieur tout autant que par les employés. Pour sécuriser la DMZ un minimum, un pare-feu sera mis en place et on donnera à la zone une adresse IP Publique (172.16.0.0). Cette DMZ contiendra le serveur Web(.1), le Mail(.2) et le SOA publique(.3).
2.  Une zone interne, qui sera seulement accessible par les employés. Pour faire croire à la zone que l'employé est connecté dans le même réseau, il faudra établir un VPN (Virtual Private Network). Ce VPN sera une route sécurisée de n'importe quel réseau, vers le réseau dit interne. Cette zone aura une adresse (172.16.1.0). Celle-ci contiendra le SOA(.1), l'intranet(.2) et le Résolveur(.3).  
3.  Une troisième zone sera celle qui reprendra les "bureaux" et les différents appareils qui s'y trouvent, les appareils users en gros. L'adresse de cette zone est (172.16.4.0).  
  
Chacune de ces zones seront protégées par un pare-feu. Et la DB quant à elle sera individuelle et sera aussi protégée par un pare-feu. Elle aura l'adresse (172.16.3.1).

## 3. Identification des choix architecturaux

Pour notre projet, deux des principales architectures peuvent nous intéresser.
* PaaS - Platform as a Service : Le fournisseur de services Cloud donne les réseaux, les serveurs et le stockage. Il ne restera plus qu'à monter les images Docker sur le Cloud.
* IaaS - Infrastructure as a Service : Pas besoin d'acheter des serveurs, des réseaux ou du stockage de part l'infrastructure nécessaire. Une simple installation de machine virtuelle avec l'installation des services Docker devrons être fait. Suivi de la configuration de la zone interne et DMZ.  
  
Pour ce projet, nous partirons sur une architecture IaaS. Mise en place de la VM, suivi de l'exécution du Docker Compose pour lancer tous les services et le tour sera joué. Plus facile, plus rapide.

## 4. Choix de l'hébergeur Cloud et justification
Plusieurs alternatives sont possibles : 

Les services d'hébergement cloud les plus connus sont AWS, Azure, Heroku.
Chacun présente ses avantages et inconvénients. Nous mettrons en avant que Azure est fortement optimisé pour la mise en place de containers Docker. Il répond donc déjà parfaitement à notre solution de délocalisation par voie de containers sur un Cloud.
  
Azure est un service de Microsoft et il est noté comme le deuxième plus grand hébergeur Cloud au monde. Comme dit précédemment, il profite d'une documentation très riche et est un service qui sera très utile dans la gestion de containeurs Docker.  
Il implémente une interface de monitoring "Azure Monitor" qui permet une gestion plus facile de notre installation et ce à n'importe quel moment. De part son expérience, Microsoft fournit également une très bonne sécurité dans ses services. Il contient aussi certaines fonctionnalités intéressantes comme l'auto-nettoyage et guérison pour les containeurs inutilisés et insalubres. Nous apprécierons également leur Azure FireWall qui nous sera bien utile pour la mise en place de nos pare-feu.  
  
Point également important mentionné dans le CdC, Azure est excellent et donne une haute importante dans le développement durable et énergies vertes. Pour exemple, Azure certifie le "Zéro déchet" d'ici 2030 et 100% d'énergies renouvelables d'ici 2025. Autre point sympa, leur "Aquapositif" qui certifie qu'ils reconstituerons plus d'eau qu'ils n'en consommerons d'ici 2030.

## Bibliographie
Ci-dessous les sites qui ont permis d'avoir plus de détails pour cette analyse.  
  
Microsoft - [Durabilité Azure](https://azure.microsoft.com/fr-fr/explore/global-infrastructure/sustainability/#environmental-impact)  
Geekflare - [8 meilleures plates-formes Docker](https://geekflare.com/fr/docker-hosting-platforms/)  
VMWare - [Qu'est-ce que l'architecture Cloud ?](https://www.vmware.com/fr/topics/glossary/content/cloud-architecture.html)

Aucune aide ou utilisation d'une intelligence artificielle de type ChatGPT n'a été requise pour la réalisation de cette analyse.

***
Devos Bryan - 2TL1-4
***
