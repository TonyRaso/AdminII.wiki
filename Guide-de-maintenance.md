# Le DNS

## Ajout et suppression d'un service

* Pour ajouter un nouveau domaine connu au SOA publique, il suffit de lui injecter une ligne dans son fichier de configuration "l1-4.ephec-ti.be" qui se trouve à la racine du dossier du dossier soa_publique. Par exemple, si nous décidons d'ajouter un nouveau serveur mail,il faudra rajouter la ligne suivante : 

`mail_2    IN    A     @adresse_ip_serveur`

* Pour supprimer un domaine il suffit simplement de faire l'inverse : supprimer la ligne correspondant au service que nous ne souhaitons plus conserver.


## Mise à jour du service

Pour ce service, peu de mise à jour est nécessaire, une simple mise à jour régulière de bind et des outils de troubleshooting sont suffisent. Les mise à jour se mettent à jour lors du re-build du container mais peuvent être faites manuellement à l'aide par exemple des commandes `sudo apt upgrade bind9` `apt update -y` `apt-get install net-tools`

## Troubleshooting

En cas de disfonctionnement du service, il est possible de lire les logs du container avec la commande `docker logs soa_publique`. Mais ces messages sont limité.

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

# Le Web

## Ajout et suppression d'un site web


