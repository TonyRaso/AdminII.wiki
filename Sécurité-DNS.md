## 1. Les assets

* Serveur DNS de l'entreprise
* Confidentialité des requêtes DNS

## 2. Identification des risques

Le DNS existait déjà avant même que l'on pense à mettre en place les premières sécurité en informatique et sur le réseau Internet. Il a donc depuis toutes ces années été étudié et exploité par pleins de personnes différentes à des fins malveillantes. Des attaques existent donc, mais nous verrons que des contre-mesures ont été créées et mises en place.

Dans les différentes attaques qui peuvent se produire, nous avons : 

* ID Spoofing : Pour faire simple, l'ID Spoofing est tout simplement un terme utilisé pour parler d'usurpation d'identité électronique. Une personne qui compte s'introduire dans un réseau, avoir accès à un service restreint ou autre pourrait facilement faire croire à ceux-ci qu'il est quelqu'un de confiance. Pour y arriver, il va tout simplement utiliser une adresse IP qui n'est pas la sienne et ainsi se faire passer pour quelqu'un d'autre ou encore même un autre service. Le trafic de donnée ou encore les fichiers de configuration des différents service du réseau seraient alors en danger.

* Cache Poisoning : Cette attaque consiste en un empoisonnement du cache du service DNS. L'attaquant va envoyer des requêtes DNS frauduleuse et en donnant des informations de réponses falsifiées. Le serveur DNS empoisonné donnera alors ces informations aux clients qui leur envoient des requêtes pour le domaine donné. Cela pourrait donc rediriger le client vers un site malveillant qui ressemble au site que celui-ci voulait rejoindre de base. Il y a donc de gros risques de vol d'informations financières ainsi que des données personnelles.

* DDoS : Déni de service en français, le DDoS consiste à rendre un service indisponible. Pour ce faire, l'attaquant va simplement envoyer une quantité énorme de trafic en même temps, ce qui va le faire saturer et du coup planter. 

## 3. Contre-mesures

Bien évidemment, il existe maintenant des moyens pour bien sécuriser notre service DNS et ainsi éviter ce genre d'attaques décrites juste au dessus.  
Des premières solutions qu'on pourrait décrire comme simples et efficaces seraient de : 

* Patcher les failles de sécurité en mettant à jour nos logiciels régulièrement
* Configurer des access lists sur les serveurs afin de restreindre l'acceptation des requêtes
* S'assurer d'une bonne architecture réseau et d'une bonne isolation entre le publique et le privé
* La mise en place d'un Pare-feu.

Il existe également le DNSSEC (Domain Name System Security Extensions) qui est un protocole de sécurité qui va garantir l'intégrité et l'authenticité des réponses DNS. Ce protocole utilise la cryptographie à l'aide d'une clé publique pour signer numériquement les enregistrements DNS. On aura donc les mêmes réponses DNS au début de l'envoi et à leur arrivée.

Menace| Probabilité | Impact | Estimation du risque | Contre-mesure |
-- | -- | -- | -- | -- |
ID Spooging | Elevé | Fort | Moyen | Pare-feu |
Cache Poisoning | Elevé | Fort | Moyen | DNSSEC |
DDoS | Moyen | Fort | Fort | Pare-feu |