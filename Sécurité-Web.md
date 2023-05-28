## 1. Les assets du web
* La base de données

  La DB peut contenir des informations sensibles, c'est pourquoi il est impératif que son accès soit sécurisé.

* La réputation de l'entreprise

  Le site vitrine de l'entreprise est le premier contact qui est fait avec un client. Il faut qu'il soit bien celui voulu par l'entreprise.

* Le service web

  Il faut être sûr que la page internet de l'entreprise ne soit presque jamais hors service.


## 2. Les risques
* Accès extérieur à la DB par injections SQL

Le but des injections SQL est d'exploiter des vulnérabilités dans les requêtes SQL pour exécuter des commandes malveillantes. Et ainsi avoir accès aux données, les modifier ou supprimer, et l'exécution de commandes sur le système de base de données.

* Attaque par dénis de service 

Cette attaque consiste à surcharger un service avec des fausses requêtes afin de le rendre inaccessible. 

* Attaque par bruteforce

Une attaque par bruteforce peut trouver un mot de passe "simplement" par essai erreur un grand nombre de fois. Pour contrer cela, il faut imposer des mots de passe long et complexe.
 
* Man in the middle

Si la communication entre l'utilisateur et le serveur web ne sont pas bien sécurisé et pas chiffré, un pirate pourrait essayer d'intercepter la communication et de lire les données échangées, comme par exemple un mot de passe.

* Failles de sécurité entre le serveur et la base de données 

Les applications web et les API peuvent contenir des failles de sécurité. Ces failles peuvent venir de mauvaises pratiques de développement, de configurations incorrectes ou de l'utilisation de logiciels non mis à jour ou déprécié.

* Stockage non sécurisé des données

Les données les plus sensibles, telles que les informations d'identification, de paiements et de données personnelles peuvent être stockées de manière non sécurisée sur le serveur web/Db, ce qui pourrait permettre à un attaquant d'accéder à ces données.

Menace | Probabilité | Impact | Estimation du risque | Contre-mesure | 
-- | -- | -- | -- | -- | 
Injection SQL | Faible | Fort | Moyen | Formatage des données de l'utilisateur | 
bruteforce | Fort| Fort| Fort| Mot de passe complexe | 
DOS | Moyen | Très Fort | Fort | Limiter le trafic | 
Man in the middle | Fort | Fort | Fort | Communication chiffrée |
Failles de sécurité dans la communication entre le serveur et la base de données | Moyen | Fort | Très Fort | Logiciels mis à jour, Tests en développement |
Accès aux données sensibles | Moyen | Très Fort | Très Fort | cryptage des données sensibles |

## Classement des risques
1. Failles de sécurité
2. DOS
3. Man in the middle
4. Accès aux données sensibles
5. Injection SQL
6. Bruteforce
## 3. Les Contre-Mesures à mettre en place 

* Formater les données encodées par l'utilisateur 

Afin de se protéger contre les attaques par injection SQL, il suffit de formater les données reçues par le client pour qu'elles ne soient pas directement envoyées à la DB. 

* Analyser les requêtes reçues 

Il est presque impossible de lutter contre les attaques de dos absolument efficacement. 
Ce que l'on peut faire est d'analyser le trafic en temps réel et installer un pare-feu.

* Chiffrer les communications et les données sensibles

* Mettre des mots de passe complexe chez les comptes clients

* HTTPS 

HTTPS est la version sécurisé du protocole HTTP avec le chiffrement TLS (Transport Layer Security). HTTPS permet, entre autre, de vérifier l'authenticité d'un site via un certificat 




## 4. Risques résiduels
* Avec l'évolution de la puissance de calcul continue, les méthodes de cryptages doivent être mis à jour régulièrement

* Risques physique : 

Si un pirate trouve les serveurs physiques, il ne doit pas pouvoir avoir accès facilement aux serveurs. Ces derniers doivent être sécurisés des risques naturel et volontaire.( Incendie, effraction, tremblement de terre, ... )

## 5. La maintenance

* Utiliser des logiciels mis à jour 
  Garder à jours les outils qu'on utilise réduit les chances que les hackers puissent trouver des failles

* Supprimer les composants inutiles 
  Il est important que seul les composants inutiles soient supprimé, car ils représentent une menace supplémentaire.

* Monitoring 
  Continuer à surveiller les logs du site pour détecter une éventuelle connexion suspecte. 

## 6. Validation

* Revue de la configuration et des paramètres de sécurité
* Tests de pénétration pour identifier d'éventuelles failles
* Si Https est en place, un logo de cadenas doit apparaître à gauche de l'url
* Tester les contre-mesures en faisant des simulations d'attaques

***

Rasoamanana Tony 



