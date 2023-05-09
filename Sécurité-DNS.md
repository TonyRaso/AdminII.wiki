## Identification des risques

Le DNS existait déjà avant même que l'on pense à mettre en place les premières sécurité en informatique et sur le réseau Internet. Il a donc depuis toutes ces années été étudié et exploité par pleins de personnes différentes à des fins malveillantes. Des attaques existent donc, mais nous verrons que des contre-mesures ont été créées et mises en place.

Dans les différentes attaques qui peuvent se produire, nous avons : 

* ID Spoofing : Pour faire simple, l'ID Spoofing est tout simplement un terme utilisé pour parler d'usurpation d'identité électronique. Une personne qui compte s'introduire dans un réseau, avoir accès à un service restreint ou autre pourrait facilement faire croire à ceux-ci qu'il est quelqu'un de confiance. Pour y arriver, il va tout simplement utiliser une adresse IP qui n'est pas la sienne et ainsi se faire passer pour quelqu'un d'autre ou encore même un autre service. Le trafic de donnée ou encore les fichiers de configuration des différents service du réseau seraient alors en danger.

* Cache Poisoning : Cette attaque consiste en un empoisonnement du cache du service DNS. L'attaquant va envoyer des requêtes DNS frauduleuse et en donnant des informations de réponses falsifiées. Le serveur DNS empoisonné donnera alors ces informations aux clients qui leur envoient des requêtes pour le domaine donné. Cela pourrait donc rediriger le client vers un site malveillant qui ressemble au site que celui-ci voulait rejoindre de base. Il y a donc de gros risques de vol d'informations financières ainsi que des données personnelles.

* DDoS : Déni de service en français, le DDoS consiste à rendre un service indisponible. Pour ce faire, l'attaquant va simplement envoyer une quantité énorme de trafic en même temps, ce qui va le faire saturer et du coup planter. 