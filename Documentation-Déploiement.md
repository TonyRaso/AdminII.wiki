# Déploiement Général  
  
Pour la réalisation de ce projet, tous nos containers sont créés à l'aide d'un Docker-Compose.yml afin d'avoir une plus grande facilité au lancement de tout le réseau.
    
Ce docker-compose se situe à la racine du dossier afin qu'il ai facilement accès aux différents dossiers des services tels que le DNS, le Mail, le SOA, le Web, etc. 
  
![image](https://user-images.githubusercontent.com/117582919/234247775-b05c1ea5-a179-48fc-ad46-d5094cdb06c3.png)

Dans ce docker-compose, nous retrouvons les différents services avec le chemin vers leur DockerFile, le nom de leur container, le réseau sur lequel ils vont être déployés et leur adresse IPv4.
Voici un exemple de configuration d'un service dans le docker-compose : 

![image](https://user-images.githubusercontent.com/117582919/234248996-453950a0-0626-4567-a0b1-c8bd470037ad.png)

Le réseau WoodyToys quant à lui, est créé dans le bas du docker-compose et est représenté comme ci-dessous:

![image](https://user-images.githubusercontent.com/117582919/234250102-15969b8d-76a3-4bec-bbca-9ecb4c72345d.png)
