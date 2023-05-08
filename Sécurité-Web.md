## 1. Les assets du web
* La base de donnée

  La DB peut contenir des informations sensibles, c'est pourquoi il est impératif que son accès soit sécurisé.

* La réputation de l'entreprise

  Le site vitrine de l'entreprise est le premier contact qui est fait avec un client. Il faut qu'il soit bien celui voulu par l'entreprise.

* Déni de service

  Si le serveur reçoit un nombre anormalement grand de requêtes il risque de ne plus fonctionner et d'entrainer une panne du site.

## 2. Les risques
* Accès extérieur à la DB par injections SQL
Si un utilisateur réussi à rentrer en contact avec la DB, il pourrait sortir toutes les données qu'il veut et même en supprimer.

* Usurpation du domaine
Des personnes mal intentionnés pourrait usurper l'identité de notre entreprise et arnaquer les clients. C'est pourquoi il faut être sûr que notre nom de domaine est sécurisé.

* Attaque par dénis de service
Cette attaque consiste à surcharger un service avec des fausses requêtes afin de le rendre inaccessible. 


Menace| Probabilité | Impact | Estimation du risque | Contre-mesure |
-- | -- | -- | -- | -- |
Injection SQL | faible | Fort | moyen | Formatage des données de l'utilisateur |
Usurpation du domaine | faible | Moyen | moyen | ? |
DOS | moyen | Très Fort | Fort | Limiter le traffic |


## 3. Mesures à mettre en place
* Créer un utilisateur non privilégié sur la DB 
* Formater les données encodées par l'utilisateur 
* Analyser les requêtes reçues 

Rasoamanana Tony