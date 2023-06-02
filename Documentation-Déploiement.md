# Déploiement Général  
  
Pour la réalisation de ce projet, tous nos containers sont créés à l'aide d'un Docker-Compose.yml afin d'avoir une plus grande facilité au lancement de tout le réseau.
    
Ce docker-compose se situe à la racine du dossier afin qu'il ai facilement accès aux différents dossiers des services tels que le DNS, le Mail, le SOA, le Web, etc. 
  
![image](https://user-images.githubusercontent.com/117582919/234247775-b05c1ea5-a179-48fc-ad46-d5094cdb06c3.png)

Dans ce docker-compose, nous retrouvons les différents services avec le chemin vers leur DockerFile, le nom de leur container, le réseau sur lequel ils vont être déployés et leur adresse IPv4.
Voici un exemple de configuration d'un service dans le docker-compose : 

![image](https://user-images.githubusercontent.com/117582919/234248996-453950a0-0626-4567-a0b1-c8bd470037ad.png)

Le réseau WoodyToys quant à lui, est créé dans le bas du docker-compose et est représenté comme ci-dessous:

![image](https://user-images.githubusercontent.com/117582919/234250102-15969b8d-76a3-4bec-bbca-9ecb4c72345d.png)

# Déploiement Réseau interne

## Déploiement Resolver

Pour la mise en place du Resolver dans un container, nous avons dû faire un Dockerfile qui sera récupéré par le docker-compose.yml afin de mettre en place le container, ainsi que d'un fichier de configuration (named.conf) qui servira à la configuration du Resolver.

![image](https://user-images.githubusercontent.com/117582919/234252839-da1ae24b-f7d1-4f2e-b6c7-2e37318e9604.png)

Dans le Dockerfile, nous retrouvons les différentes commandes qui seront exécutées lors du lancement du docker-compose.

![image](https://user-images.githubusercontent.com/117582919/234253395-75394afa-cc9c-4829-a09d-36b6795796df.png)

Nous pouvons apercevoir le fichier de configuration named.conf qui est copié et l'exposition des ports 53 en TCP et UDP. La commande "named -g" permettra l'execution du Resolver.
Le fichier de configuration contient quant à lui les zones dont il a besoin pour le bon fonctionnement de celui-ci.

## Deploiement SOA

La création du container pour le SOA se fait également à l'aide d'un Dockerfile qui reprendra toutes les commandes à exécuter pour la mise en place du SOA (Détails dans l'image ci-dessous).

![image](https://user-images.githubusercontent.com/117582919/234308221-ff060ca6-105b-45e5-abc6-4321716a9dbd.png)

Comme pour le Resolver, le SOA a aussi besoin d'un fichier de configuration (named.conf) qui reprendra les différentes zones utiles au bon fonctionnement de celui-ci.
Le SOA aura également besoin d'un fichier woodytoys.lab qui va donner les différents RR (Resource Records). Grâce à celle-ci, le SOA va pouvoir reconnaître un nom par rapport à une adresse donnée et reconnaître l'existence d'un service mail (grâce au MX).

![image](https://user-images.githubusercontent.com/117582919/234875401-d6748e7b-c70e-4e41-ab2b-7366983d7d7f.png)

Et un fichier woodytoys.lab.reverse qui aura le même rôle mais en "reverse" puisqu'il va pouvoir reconnaître une adresse par rapport à un nom donné (ex: mail.woodytoys.lab).

![image](https://user-images.githubusercontent.com/117582919/234875491-dc201457-4243-4e25-ae31-f589dbef67d5.png)

## Ajout et suppression d'un service

* Pour ajouter un nouveau domaine connu au SOA publique, il suffit de lui injecter une ligne dans son fichier de configuration "l1-4.ephec-ti.be" qui se trouve à la racine du dossier du dossier soa_publique. Par exemple, si nous décidons d'ajouter un nouveau serveur mail,il faudra rajouter la ligne suivante : 

`mail_2    IN    A     @adresse_ip_serveur`

* Pour supprimer un domaine il suffit simplement de faire l'inverse : supprimer la ligne correspondant au service que nous ne souhaitons plus conserver.


## Mise à jour du service

Pour ce service, peu de mise à jour est nécessaire, une simple mise à jour régulière de bind et des outils de troubleshooting sont suffisent. Les mise à jour se mettent à jour lors du re-build du container mais peuvent être faites manuellement à l'aide par exemple des commandes `sudo apt upgrade bind9` `apt update -y` `apt-get install net-tools`

## Troubleshooting

En cas de disfonctionnement du service, il est possible de lire les logs du container avec la commande `docker logs soa`. Mais ces messages sont limité.

Si le problème ne vient pas du container mais directement du service, il faut aller lire les logs dans le dossier /var/log/

Une fois les logs analyser il est aussi important d'utiliser des outils afin de déterminer le problème. 
On peut ainsi utiliser les commandes
* `dig` : permet de vérifier les enregistrements DNS
* `nslookup` : permet d'effectuer des requêtes DNS interactives
* `named-checkconf` :  Vérifie la syntaxe du fichier de configuration Bind.

## Erreurs courantes 

* Erreur de syntaxe dans les fichiers de configuration:

Des erreurs de syntaxe, telles que des oublis de points à la fin des noms de domaine complets ou une mauvaise structure des entrées DNS, est vite arrivé.

Pour résoudre ce problème, il est essentiel de vérifier que toutes les entrées sont correctement formatées:

on peut utiliser l'outil `named-checkconf` mentionné plus haut. Et relire les fichiers pour vérifier que les noms de domaines ont été écris correctement.

* Adresses IP 

Il est toujours bon de vérifier que nous avons indiqué les bonnes adresse ip pour chacun des services, simplement inverser deux adresses dans le RR peut rendre un serveur inatteignable.


## Déploiement Mail
Le serveur mail permet aux utilisateurs interne de woodytoys de s'envoyer des emails. Pour cela, il utilise les technologies dovecot et postfix pour les protocoles POP3/IMAP et SMTP via le Dockerfile suivant

![image](https://github.com/TonyRaso/AdminII/assets/107679535/227b709a-195a-49e3-b836-7f3170ed3a58)

Ensuite, pour pouvoir envoyer des mails, il faut tout d'abord créer des utilisateurs via la commande 'adduser' qui pourront chacun se connecter via leur machine connecté au réseau interne.  

## Ajout et Suppression d'un utilisateur

* Ajout d'un utilisateur

Pour ajouter un utilisateur mail, il suffit de se rendre dans le serveur mail, avec la commande `docker exec -it mail bash`. Ensuite simplement en utilisant la commande `adduser [nom du user]` on peut rajouter un utilisateur.

* Suppression d'un utilisateur

Pour supprimer un utilisateur, cet aussi simple que pour l'ajout. La seul différence est qu'il faut utiliser la commande `deluser`

## Utilisation du service par un utilisateur interne

Pour tester notre service de mail depuis un utilisateur, nous devons lancer un conteneur qui servira de poste de test sur le réseau. Pour ce faire, une fois que le conteneur du poste est lancé, nous devons accéder au terminal du conteneur et ajouter des utilisateurs. Pour ce faire, nous utilisons la même commande que lors de la création d'un user sur le serveur mail. Notez qu'il faut créer le même nom d'utilisateur et le même mot de passe sur le poste test que sur le serveur mail.

Une fois cette étape terminée, nous allons créer un fichier ".muttrc" qui sera un fichier de configuration permettant d'utiliser le service Mutt pour envoyer et consulter les e-mails reçus sur notre conteneur de messagerie.

Le fichier .muttrc pour un utilisateur "momo" :

![image](https://github.com/TonyRaso/AdminII/assets/107679535/987e1086-159a-4789-a745-d2316779f112)

## Mise à jour du service

Pour mettre à jour les logiciels utilisé par le serveur mail, dovecot et postfix. Il suffit de les mettre à jour avec la commande `apt upgrade postfix/dovecot`

## Troubleshooting

Comme d'habitude, il est possible d'accéder aux logs du conteneurs via la commande `docker logs mail_publique`.
Il y a aussi les logs des outils dovecot et postifx que l'on peut retrouver dans le dossier /var/log du serveur mail. Qui donneront plus de détail concernant leur fonctions.
Il est aussi utile d'utiliser les outils de débogage tel que MxTools. Et simplement tester les services mail par des utilisateurs internes et externes.

## Erreurs courantes 

* Les serveur mail publique hébergé sur une VM azure ne permet pas d'envoyer ni de recevoir les mails

En effet, ceux-ci sont bloqué par Azure afin de ne pas servir de serveur générateur de spam. Avec un abonnement étudiant il est impossible d'envoyer des mails depuis une VM azure, mais il est possible de le faire en faisant une demande auprès d'Azure en tant qu'entreprise et de vérifier certaines conditions. 

* Les ports du conteneur

Il arrive que les bon ports ne soient pas ouvert et cela compromet évidemment le bon fonctionnement du service mail. On peut le vérifier avec un `docker ps`

* L'adresse du résolveur chez les utilisateurs interne

L'adresse du résolveur interne n'est pas immédiatement bien reçue lors du démarrage d'un utilisateur sur conteneur. Afin de changer l'adresse connue  par l'utilisateur, il suffit de modifier le ficher /etc/resolv.conf avec la bonne adresse.


## Déploiement Web

![image](https://user-images.githubusercontent.com/117582919/235456440-46e8dad6-3c33-4a0f-b94d-d7618296d0af.png)

Le Dockerfile du Web sera un peu différent des autres puisqu'il va se baser sur une image Apache. Il y aura également des commandes qui seront exécutées afin de mettre à jour certains packages de cet OS et d'autres commandes qui vont installer certains packages qui seront utiles pour le web. Exemple avec l'extension PHP nécessaire à la connexion à notre DB MariaDB.
Nous irons aussi copier les différents fichiers et les placer au bon endroit dans notre conteneur Web.

![image](https://user-images.githubusercontent.com/117582919/235457933-35396e70-58d1-459d-aa6e-9ea97bd5e930.png)

Nous aurons donc une simple page HTML, tout ce qu'il y a de plus basique, ainsi qu'un PHP. 

![image](https://user-images.githubusercontent.com/117582919/235458167-0357fd30-c9c2-4a09-8de4-a038ce9c29f0.png)

Dans le PHP, nous avons la communication avec la DB à l'aide de l'ip de celle-ci, et les différents identifiants de connexion. Une fois la connexion à la DB établie, nous faisons une requête SQL. Dans ce cas-ci, nous allons sélectionner toutes les données dans la table "employee" et nous allons les incorporer dans un langage HTML pour pouvoir les afficher sur notre page Web.

## Ajout et suppression d'un site web

* Modification d'un page web

Pour modifier le contenu d'une page existante, il suffit de modifier les fichiers dédiés. Dans le dossier web_publique, nous avons un dossier par site. 
Si, par exemple nous voulons modifier le site de b2b, nous devons nous rendre dans le fichier b2b et directement modifier le fichier index.php.

* Ajout d'une page web

Il y a plusieurs moyen d'ajouter une nouvelle page web, il est possible de rajouter une page via le virtual hosting sur le serveur existant mais il est aussi possible de créer un autre serveur web qui hébergera la nouvelle page.

La première méthode demande de créer un nouveau de fichier de configuration pour la page ainsi que des fichier logs et bien gérer le virtual hosting.

La seconde est plus simple, en théorie il suffit de dupliquer le container web_publique et de le spécifier au service DNS. En ajustant évidemment les configurations pour apache.

* Suppression d'une page web

Pour supprimer une page de notre conteneur initiale, il suffit de retirer ses fichiers de configuration dans le Dockerfile et de spécifier au service DNS que la page n'existe plus. 


## Mise à jour du service

* Pour mettre à jour les services apache, la commande `apt upgrade apache2 ` est la plus basique mais très efficace. Il est aussi important de vérifier que les services d'apache sont à jour.

* D'un point de vue sécurité, il est important de mettre régulièrement à jour les clés HTTPS. Cela peut se faire via le service certbot qui est installé dans le conteneur.


## Troubleshooting

Comme toujours, il est possible de regarder les logs du conteneurs via la commande `docker logs web_publique`. Bien que limité, cette commande offre un premier aperçu rapide sur le problème.

Ensuite, il est important de vérifier les logs du service web. Chaque page possède ses propres logs, se trouvant dans `/var/www/html/[b2b/www].l1-4.ephec-ti.be/logs` (b2b pour le site b2b et www pour le site vitrine)


## Erreurs courantes 

* Restart du conteneur

Si vous avez modifiez le dockerfile ou simplement les fichiers de configuration un simple restart ou compose down/up ne prendra pas en compte les modifications car l'image restera inchangé. Pour ce faire, il faut absolument supprimer le conteneur `docker rm web_publique`, son image `docker rmi [nom de l'image]`et recréer le tout avec par exemple la commande `docker compose up`

* Exposition des ports

Il semble évident mais facile d'oublier qu'il faut bien vérifier que les ports du conteneur soit bien ouvert et relié au ports de la VM, on peut le vérifier avec un `docker ps`, 
![image](https://github.com/TonyRaso/AdminII/assets/107679535/5014fda8-913c-4a3a-a4e5-9c23bb4c6e60)

et modifier les ports dans le docker-compose.yml

![image](https://github.com/TonyRaso/AdminII/assets/107679535/2e2ced35-7c32-48db-a045-270d6dafcf4e)

Il est possible aussi que d'autres conteneurs (ou autre processus) bloque le port que vous voulez ouvrir.


## Déploiement DB

Pour mettre en place notre container de DB, nous allons partir sur une image MySQL.

![image](https://user-images.githubusercontent.com/117582919/235458939-c0272c1f-d35c-499b-8818-e03aa45d7e05.png)

Les étapes sont relativement simples puisque nous n'avons qu'à lancer une base de donnée, puis d'y attribuer un nom, un user et son mot de passe ainsi que d'un mot de passe pour le user Root. Nous allons alors lui attribuer le fichier setup.sql.

![image](https://user-images.githubusercontent.com/117582919/235459555-5a84ac24-617f-40fe-bcd6-6a8dde90e2d5.png)

Dans ce fichier ce trouve la création de la table "employee" avec un id, un nom, un prénom et un email dans la DB "test". Nous insérons alors différentes données représentant des employés dans la base de donnée.

# Utilisation et TS

## Ajouter un élément dans le réseau

Nous prendrons ici l'ajout d'un deuxième employé pour cet exemple. (Cet exemple sera fait via VSCode, mais les manipulations sont parfaitement faisables via un terminal de commande).

1. Créer un nouveau dossier d'employé et y ajouter un Dockerfile et un resolv.conf.

![image](https://user-images.githubusercontent.com/117582919/235475934-9a0759c0-5630-43d1-8680-5d4e22f06e56.png)

2. Editer ces deux fichiers pour y écrire les différentes commandes à exécuter lors du lancement du container du nouvel employé.

![image](https://user-images.githubusercontent.com/117582919/235476353-a5ff66cb-a35e-40d7-9224-2ab34bba2139.png)

En spécifiant dans le resolv.conf l'adresse du Resolver qui sera attribué à ce nouvel employé.

![image](https://user-images.githubusercontent.com/117582919/235476463-312eec5e-6830-40b9-b3fc-a217f8ad54a9.png)

3. Parcourir le docker-compose.yml et y ajouter le nouvel employé.

![image](https://user-images.githubusercontent.com/117582919/235477300-0a8bc6a8-a504-40c1-a565-558efe3d57f1.png)

Il ne faut évidement pas oublier de spécifier son adresse IPv4 dans le réseau ainsi que le réseau auquel il va appartenir.
Une fois que tout ceci est fait, il faudra relancer le docker-compose afin de créer ce nouveau container et le tour est joué!

## Problèmes connus

1. Pour le moment, l'utilisation des commandes Docker doivent se faire avec l'utilisation du "sudo" en début de commandes. ex: "sudo docker compose up -d". Sans cette commande de privilège, vous rencontrerez une erreur qui vous dira que vous n'avez pas les permissions nécessaires à l'exécution de commandes Docker.

2. Lors de l'utilisation d'un user, il se pourrait qu'il n'arrive pas à contacter un service du réseau, quel qu'il soit. Il y a de fortes chances que cette erreur soit due à une mauvaise adresse renseignée dans le fichier resolv.conf du user. Il vous suffira alors simplement d'aller changer cette adresse pour y mettre celle du résolveur --> 192.168.0.6
Pour y parvenir, il suffit de suivre les étapes comme dans la capture d'écran ci-dessous:

![image](https://user-images.githubusercontent.com/117582919/235654103-6a2867b7-7bdc-44a3-919d-b5f6e7646139.png)

Il vous suffira d'éditer le fichier resolv.conf avec la commande nano, une fois dedans, vous modifiez l'adresse et vous enregistrez la modification avec ctrl+x.

![image](https://user-images.githubusercontent.com/117582919/235654416-82477be7-fcd0-46d4-8113-125105117e2d.png)
![image](https://user-images.githubusercontent.com/117582919/235654519-f13559a3-1576-4a55-a594-5b811336da5a.png)

Cette opération est valable pour tous les users.


# Déploiement réseau externe

## Hébergement cloud
Nous avons choisis une VM azure pour servir d'hébergement. Pour se faire, nous avons pris un abonnement chez Azure via notre compte étudiant. 

Nous avons ensuite été attribuer d'une machine virtuelle possédant une adresse ip publique. 
Nous pouvons nous y connecter via ssh depuis n'importe quel machine possédant la clé. 

Ensuite, il nous a suffis de clone le github pour récupérer tous nos fichiers et directement lancer nos conteneurs à l'aide du fichier docker-compose.

## SOA Publique
Le SOA publique a pour devoir de gérer les requêtes reçues sur le port 53 de notre machine virtuelle, sur l'ip publique 20.50.193.52, et de résoudre les noms de machines pour notre domaine, l1-4.ephec-ti.be. 

### Fichiers de configuration
Pour cela, le SOA est configuré à l'aide de deux fichiers, un fichier named.conf qui autorise les requêtes de n'importe qui sur le port 53 et qui spécifie la zone forward "l1-4.ephec-ti.be"

![image](https://github.com/TonyRaso/AdminII/assets/107679535/c85e5334-f3c7-417f-92e4-d28d7bec5141)


Pour cette zone, nous spécifions le fichier l1-4.ephec-ti.be(.signed pour la sécurisation) qui désignera les quatre services publiques. Qui ont tous évidemment la même adresse ip car ils sont hébergés sur la même machine virtuelle.

![image](https://github.com/TonyRaso/AdminII/assets/107679535/513f92bd-f5ed-4c2a-bad8-65590d2ca1e4)

## Web Publique

Le serveur web publique a pour but d'héberger deux sites disponible sur internet. Le premier, b2b.l1-4.ephec-ti.be, est un site dynamique relié à la base de donnée écrit en php. Le second, www.l1-4.ephec-ti.be, est un site statique réalisé simplement avec du html et css.
Les deux sites étant hébergé sur le un seul container dispose de la même adresse ip, mais sont différenciable grâce au virtual Hosting. 

Le conteneur est généré par le Dockerfile suivant 

![image](https://github.com/TonyRaso/AdminII/assets/107679535/b432b927-80e6-464e-af35-a21bdea15e5b)

Il permet d'installer les outils nécessaire au bon déploiement de serveurs apache sur la machine. De créer des dossiers de stockage pour les logs et de copier les fichiers de configurations des sites.

## Mail publique

Nous avons rencontré des problèmes lors de l'implémentation du service Mail, principalement parce que nous hébergeons nos containers depuis une VM Azure, qui bloque les ports utilisés. Cependant, le service fonctionne en interne et un utilisateur hors du réseaux interne peut se connecter à sa boite mail par internet. 
Son développement est rigoureusement le même que le service mail interne, si ce n'est que nous le rendons accessible sur internet.
