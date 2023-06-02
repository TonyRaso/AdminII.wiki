# Le DNS
Accessible dans la page "Documentation Déploiement".

# Le Web

## Ajout et suppression d'un site web

* Modification d'un page web

Pour modifier le contenu d'une page existante, il suffit de modifier les fichiers dédiés. Dans le dossier web_publique, nous avons un dossier par site. 
Si, par exemple, nous voulons modifier le site de b2b, nous devons nous rendre dans le fichier b2b et directement modifier le fichier index.php.

* Ajout d'une page web

Il y a plusieurs moyen d'ajouter une nouvelle page web, il est possible de rajouter une page via le Virtual Hosting sur le serveur existant mais il est aussi possible de créer un autre serveur web qui hébergera la nouvelle page.

La première méthode demande de créer un nouveau fichier de configuration pour la page ainsi que des fichiers logs et bien gérer le Virtual Hosting.

La seconde est plus simple, en théorie il suffit de dupliquer le container web_publique et de le spécifier au service DNS. En ajustant évidemment les configurations pour apache.

* Suppression d'une page web

Pour supprimer une page de notre conteneur initial, il suffit de retirer ses fichiers de configuration dans le Dockerfile et de spécifier au service DNS que la page n'existe plus. 


## Mise à jour du service

* Pour mettre à jour les services apache, la commande `apt upgrade apache2 ` est la plus basique mais très efficace. Il est aussi important de vérifier que les services d'apache sont à jour.

* D'un point de vue sécurité, il est important de mettre régulièrement à jour les clés HTTPS. Cela peut se faire via le service certbot qui est installé dans le conteneur.


## Troubleshooting

Comme toujours, il est possible de regarder les logs du conteneurs via la commande `docker logs web_publique`. Bien que limité, cette commande offre un premier aperçu rapide sur le problème.

Ensuite, il est important de vérifier les logs du service web. Chaque page possède ses propres logs, se trouvant dans `/var/www/html/[b2b/www].l1-4.ephec-ti.be/logs` (b2b pour le site b2b et www pour le site vitrine)


## Erreurs courantes 

* Restart du conteneur

Si vous avez modifiez le dockerfile ou simplement les fichiers de configuration, un simple restart ou compose down/up ne prendra pas en compte les modifications car l'image restera inchangé. Pour ce faire, il faut absolument supprimer le conteneur `docker rm web_publique`, son image `docker rmi [nom de l'image]`et recréer le tout avec, par exemple, la commande `docker compose up`

* Exposition des ports

Il semble évident mais facile d'oublier qu'il faut bien vérifier que les ports du conteneur soient bien ouverts et reliés au ports de la VM, on peut le vérifier avec un `docker ps`, 
![image](https://github.com/TonyRaso/AdminII/assets/107679535/5014fda8-913c-4a3a-a4e5-9c23bb4c6e60)

et modifier les ports dans le docker-compose.yml

![image](https://github.com/TonyRaso/AdminII/assets/107679535/2e2ced35-7c32-48db-a045-270d6dafcf4e)

Il est possible aussi que d'autres conteneurs (ou autre processus) bloquent le port que vous voulez ouvrir.

# Le Mail

## Ajout et Suppression d'un utilisateur

* Ajout d'un utilisateur

Pour ajouter un utilisateur mail, il suffit de se rendre dans le serveur mail, avec la commande `docker exec -it mail_publique bash. Ensuite simplement en utilisant la commande `adduser [nom du user]` on peut rajouter un utilisateur.

* Suppression d'un utilisateur

Pour supprimer un utilisateur, c'est aussi simple que pour l'ajout. La seule différence est qu'il faut utiliser la commande `deluser`.

## Mise à jour du service

Pour mettre à jour les logiciels utilisés par le serveur mail, dovecot et postfix. Il suffit de les mettre à jour avec la commande `apt upgrade postfix/dovecot`

## Troubleshooting

Comme d'habitude, il est possible d'accéder aux logs du conteneur via la commande `docker logs mail_publique`.
Il y a aussi les logs des outils dovecot et postifx que l'on peut retrouver dans le dossier /var/log du serveur mail, qui donneront plus de détails concernant leurs fonctions.
Il est aussi utile d'utiliser les outils de débogage tel que MxTools, et simplement tester les services mail par des utilisateurs internes et externes.

## Erreurs courantes 

* Les serveurs mail publiques hébergés sur une VM azure ne permettent pas d'envoyer ni de recevoir les mails

En effet, ceux-ci sont bloqués par Azure afin de ne pas servir de serveurs générateurs de spam. Avec un abonnement étudiant il est impossible d'envoyer des mails depuis une VM azure, mais il est possible de le faire en faisant une demande auprès d'Azure en tant qu'entreprise et de vérifier certaines conditions. 

* Les ports du conteneur

Il arrive que les bons ports ne soient pas ouverts et cela compromet évidemment le bon fonctionnement du service mail. On peut le vérifier avec un `docker ps`

* L'adresse du résolveur chez les utilisateurs internes

L'adresse du résolveur interne n'est pas immédiatement bien reçue lors du démarrage d'un utilisateur sur conteneur. Afin de changer l'adresse connue  par l'utilisateur, il suffit de modifier le ficher /etc/resolv.conf avec la bonne adresse.

