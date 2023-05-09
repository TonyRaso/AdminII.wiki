## 1. Les assets du web
* La base de donnée

  La DB peut contenir des informations sensibles, c'est pourquoi il est impératif que son accès soit sécurisé.

* La réputation de l'entreprise

  Le site vitrine de l'entreprise est le premier contact qui est fait avec un client. Il faut qu'il soit bien celui voulu par l'entreprise.

* Le service web

  Il faut être sûr que la page internet de l'entreprise ne soit presque jamais hors service.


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
DOS | moyen | Très Fort | Fort | Limiter le trafic | 


## 3. Les Contre-Mesures à mettre en place 

* Formater les données encodées par l'utilisateur 

Afin de se protéger contre les attaques par injection SQL, il suffit de formaté les données reçu par le client pour qu'elle ne soient pas directement envoyé à la DB. 

* Analyser les requêtes reçues 

Il est presque impossible de lutter contre les attaques de dos absolument efficacement. 
Ce que l'on peut faire est analyser le trafic en temps réel et installer un pare-feu.


## 4. La maintenance

* Utiliser des logiciels mis à jour 
  Garder à jours les outils qu'on utilise réduit les chances que les hackers puissent trouver des failles

* Supprimer les composants inutiles 
  Il est important que seul les composants inutiles soient supprimé, car ils représentent une menace supplémentaire

* Monitoring 
  Continuer à surveiller les logs du sites pour détecter une éventuelle connexion suspecte. 

***

Rasoamanana Tony 