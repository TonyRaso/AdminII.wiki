# Analyse Cloud
## 1. Fonctionnalités demandées dans le cahier des charges

- Délocalisation des services dans le Cloud.
- Accès sécurisé aux services. 

L'accès sécurisé est particulièrement important dans le sens où tout le monde ne doit pas avoir accès aux services de l'entreprise. Etant donné que les services seront délocalisés sur un Cloud ils seront donc hébergés à distance, ce qui veut dire que l'accès à ceux-ci peut très vite être mal géré. Une solution d'accès via un VPN sera alors envisagée. 

## 2. Identification des besoins techniques

Afin de répondre à la délocalisation des services WoodyToys, il faudra passer par un Cloud qui n'est autre qu'un service d'hébergement. Il en existe énormément et chacun ont leurs avantages et inconvénients. A voir celui qui sera le plus optimisé à notre projet.  
Ensuite, afin de mettre en place une connexion sécurisée aux services, il sera important de bien démarquer les différents services dans des "zones" différentes.
1.  Une zone DMZ, qui sera la zone dite Publique étant donné que celle-ci sera accessible par les clients depuis l'extérieur tout autant que par les employés. Pour sécuriser la DMZ un minimum, un pare-feu sera mis en place et on donnera à la zone une adresse IP Publique (172.16.0.0). Cette DMZ contiendra le serveur Web(.1), le Mail(.2) et le SOA publique(.3).
2.  Une zone interne, qui sera seulement accessible par les employés. Pour faire croire à la zone que l'employé est connecté dans le même réseau, il faudra établir un VPN (Virtual Private Network). Ce VPN sera une route sécurisée de n'importe quel réseau, vers le réseau dit interne. Cette zone aura une adresse (172.16.1.0). Celle-ci contiendra le SOA(.1), l'intranet(.2) et le Résolveur(.3).  
3.  Une troisième zone sera celle qui reprendra les "bureaux" et les différents appareils qui s'y trouvent, les appareils users en gros. L'adresse de cette zone est (172.16.4.0).  
  
Chacune de ces zones seront protégées par un pare-feu. Et la DB quant à elle sera individuelle et sera aussi protégée par un pare-feu. Elle aura l'adresse (172.16.3.1).

## 3. Identification des choix architecturaux

[1] Pour notre projet, deux des principales architectures peuvent nous intéresser.
* PaaS - Platform as a Service : Le fournisseur de services Cloud donne les réseaux, les serveurs et le stockage. Il ne restera plus qu'à monter les images Docker sur le Cloud.
* IaaS - Infrastructure as a Service : Pas besoin d'acheter des serveurs, des réseaux ou du stockage de part l'infrastructure nécessaire. Une simple installation de machine virtuelle avec l'installation des services Docker devrons être fait. Suivi de la configuration de la zone interne et DMZ.  
  
Pour ce projet, nous partirons sur une architecture IaaS. En effet, partir sur une Virtual Machine pour la mise en place de nos services à plusieurs avantages : 

* La liberté de configuration : environnements personnalisés avec des configurations spécifiques.
* Optimisation des ressources matérielles : une architecture IaaS nous donne la possibilité de payer pour ce dont on a besoin, si par exemple une machine mono-coeur avec 1Go de RAM est suffisante, alors partons la dessus et ne payons pas plus !
* Migration et évolutivité : Les VM nous donne la possibilité de les évoluer pour une configuration plus importante, dans le cas où les demandes en ressources deviendraient plus grandes qu'au tout début. Et il est facile de récupérer les configurations et autres services pour migrer vers un autre environnement !
* Sécurité : Un système de pare-feu peut très facilement être mis en place sur une VM ainsi que des politiques de sécurité spécifiques, ce qui donne déjà une belle première base en terme de sécurité pour nos services.
* La facilité : Un moyen facile pour la mise en place de nos services. Mise en place de la VM, suivi de l'exécution du Docker Compose pour lancer tous les services et le tour sera joué. Plus facile, plus rapide.

## 4. Choix de l'hébergeur Cloud et justification

### Critères sur lesquels se baser : 

* La sécurité
* Support des réseaux de containers
* L'évolution
* Le développement durable
* Le prix

Tous ces critères sont respectés par un système par Virtual Machine. De plus, cela nous permettra dans un début de faire une belle mise en place des services à moindre coûts et nous permettre de facilement les modifier ou faire les évoluer en fonction des besoins futures. Ce qui confirme la mise en place de nos services via une architecture IaaS. Reste à savoir quel hébergeur choisir.


### Comparaisons des hébergeurs de VM: 

Pour le choix des hébergeurs, c'est évident qu'ils se font tous concurrence, et ce qui nous intéresse c'est d'avoir les services qui nous sont utiles à moindre prix.

Nom | Nom VPS | CPU Virtuel | RAM | Stockage | Internet | Prix*
--- | ------- | ----------- | --- | -------- | -------- | ----
[2] OVH | Value | 1vCore | 2Go | 40Go | 250 Mbits/s Illimité | 5,80€
[3] Azure VM | B1s | 1vCore | 1Go | 4Go | Non mentionné | 7,70€
[4] Hostinger | KVM 1 | 1vCore | 4Go | 50Go | Limité à 1To | 9,99€
* Les prix sont affichés sans engagements, il n'y a donc pas d'avantage affiché si on prend un abonnement sur 1 an par exemple.

### Choix pour l'entreprise

Pour l'entreprise de Woodytoys, nous recommanderions de partir sur un service professionnel tel que Azure. Celui-ci offre énormément de possibilités et d'extensions en fonction des besoins. L'interface est très complète et permet aux professionnels d'aller chercher dans les détails. Un service client est d'ailleurs accessible et permet d'être aidé en cas de problème ou de services inaccessible.
  
Il implémente une interface de monitoring "Azure Monitor" qui permet une gestion plus facile de notre installation et ce à n'importe quel moment. De part son expérience, Microsoft fournit également une très bonne sécurité dans ses services. Nous apprécierons également leur Azure FireWall qui nous sera bien utile pour la mise en place de nos pare-feu.  

Point également important mentionné dans le CdC, Azure est excellent et donne une haute importante dans le développement durable et énergies vertes. Pour exemple, Azure certifie le "Zéro déchet" d'ici 2030 et 100% d'énergies renouvelables d'ici 2025. Autre point sympa, leur "Aquapositif" qui certifie qu'ils reconstituerons plus d'eau qu'ils n'en consommerons d'ici 2030. [5]

### Le choix pour notre projet

Pour notre projet, nous partirons sur une VM Azure dû à un abonnement offert avec notre student pack git. La documentation de ce service nous donne l'avantage et nous permet de bien comprendre les différents points à suivre. 

[EDIT] : Nous aurons vu cependant plus tard que l'utilisation d'Azure pour le projet n'était pas optimale. Le port 25 étant bloqué pour les comptes students et particuliers, cela ne nous permettait pas de faire fonctionner notre Mail Publique correctement. Le côté fort complet et professionnel peut vite nous déstabiliser aussi. (Celui-ci peut être ouvert sur demande d'une entreprise comme WoodyToys. Dans le cadre d'un projet réel, ce ne sera donc pas un problème).
La mise en place de pare-feu est une option qui peut vite grimper en prix, et en tant qu'étudiant, ce n'est pas le but..  

## Bibliographie
Ci-dessous les sites qui ont permis d'avoir plus de détails pour cette analyse.  
  
[1] VMWare - [Qu'est-ce que l'architecture Cloud ?](https://www.vmware.com/fr/topics/glossary/content/cloud-architecture.html), Publié le 14/03/2023, consulté le 14/03/2023  
[2] OVHcloud - [Tarifs OVH](https://www.ovhcloud.com/fr/vps/), Publié le 05/06/2023, consulté le 05/06/2023  
[3] Microsoft - [Tarifs Azure](https://azure.microsoft.com/fr-fr/pricing/details/virtual-machines/linux/#pricing), Publié le 05/06/2023, consulté le 05/06/2023  
[4] Hostinger - [Tarifs Hostinger](https://www.hostinger.fr/vps), Publié le 05/06/2023, consulté le 05/06/2023  
[5] Microsoft - [Durabilité Azure](https://azure.microsoft.com/fr-fr/explore/global-infrastructure/sustainability/#environmental-impact), Publié le 14/03/2023, consulté le 14/03/2023 

Aucune aide ou utilisation d'une intelligence artificielle de type ChatGPT n'a été requise pour la réalisation de cette analyse.

***
Devos Bryan - 2TL1-4
***
