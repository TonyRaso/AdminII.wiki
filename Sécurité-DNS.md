## 1. Les assets

* Serveur DNS de l'entreprise, Le serveur DNS de l'entreprise comprend plusieurs composants, notamment :
  * DNS public : Fournit des enregistrements DNS accessibles depuis Internet pour les domaines de l'entreprise.
  * SOA (Start of Authority) Internet : Fait autorité sur la zone DNS de l'entreprise et fournit des informations de base sur la zone.
  * Résolveur : Répond aux requêtes DNS émises par les clients internes de l'entreprise.
* Confidentialité des requêtes DNS : Les requêtes DNS sont généralement transmises en clair, ce qui signifie que les informations qu'elles contiennent peuvent être interceptées et lues par des attaquants.

## 2. Identification des risques

Le DNS existait déjà avant même que l'on pense à mettre en place les premières sécurité en informatique et sur le réseau Internet. Il a donc depuis toutes ces années été étudié et exploité par pleins de personnes différentes à des fins malveillantes. Des attaques existent donc, mais nous verrons que des contre-mesures ont été créées et mises en place.

Dans les différentes attaques qui peuvent se produire, nous avons : 

* ID Spoofing : Pour faire simple, l'ID Spoofing est tout simplement un terme utilisé pour parler d'usurpation d'identité électronique. Une personne qui compte s'introduire dans un réseau, avoir accès à un service restreint ou autre pourrait facilement faire croire à ceux-ci qu'il est quelqu'un de confiance. Pour y arriver, il va tout simplement utiliser une adresse IP qui n'est pas la sienne et ainsi se faire passer pour quelqu'un d'autre ou encore même un autre service. Le trafic de donnée ou encore les fichiers de configuration des différents service du réseau seraient alors en danger.

* Cache Poisoning : Cette attaque consiste en un empoisonnement du cache du service DNS. L'attaquant va envoyer des requêtes DNS frauduleuse et en donnant des informations de réponses falsifiées. Le serveur DNS empoisonné donnera alors ces informations aux clients qui leur envoient des requêtes pour le domaine donné. Cela pourrait donc rediriger le client vers un site malveillant qui ressemble au site que celui-ci voulait rejoindre de base. Il y a donc de gros risques de vol d'informations financières ainsi que des données personnelles.

* DDoS : Déni de service en français, le DDoS consiste à rendre un service indisponible. Pour ce faire, l'attaquant va simplement envoyer une quantité énorme de trafic en même temps, ce qui va le faire saturer et du coup planter. 

## 3. Contre-mesures

Bien évidemment, il existe maintenant des moyens pour bien sécuriser notre service DNS et ainsi éviter ce genre d'attaques décrites juste au dessus.  
Des premières solutions qu'on pourrait décrire comme simples et efficaces seraient de : 

* Patcher les failles de sécurité en mettant à jour nos logiciels régulièrement, y compris les mises à jour spécifiques liées aux contrôles d'accès sur les différents serveurs DNS.
* Configurer des access lists sur les serveurs afin de restreindre l'acceptation des requêtes. Par exemple, le serveur DNS publique (SOA publique) ne devrait pas effectuer de résolution ou transfert de zone, mais uniquement accepter les requêtes Internet.
* S'assurer d'une bonne architecture réseau et d'une bonne isolation entre le publique et le privé. S'assurer d'une segmentation claire entre les réseaux publiques et privés, en utilisant des sous-réseaux spécifiques pour les serveurs DNS internes.
* La mise en place de règles de Pare-feu spécifiques pour chaque serveur DNS en tenant compte des spécificités et contrôles d'accès requis de chacun. Par exemple, le résolveur devrait uniquement autoriser la récursion depuis les sous-réseaux internes autorisés.

Il existe également le DNSSEC (Domain Name System Security Extensions) qui est un protocole de sécurité qui va garantir l'intégrité et l'authenticité des réponses DNS. Ce protocole utilise la cryptographie à l'aide d'une clé publique pour signer numériquement les enregistrements DNS. On aura donc les mêmes réponses DNS au début de l'envoi et à leur arrivée.

Menace| Probabilité | Impact | Estimation du risque | Contre-mesure |
-- | -- | -- | -- | -- |
Confidentialité DNS | Moyen | Fort | Moyen | DoH/DoT |
ID Spooging | Elevé | Fort | Moyen | DNSSEC |
Cache Poisoning | Elevé | Fort | Moyen | DNSSEC |
DDoS | Moyen | Fort | Fort | Pare-feu |

Voici donc les contre-mesures en fonction des menaces : 

* Confidentialité des requêtes DNS :
  * Utilisation du DNS over HTTPS (DoH) ou du DNS over TLS (DoT) : Ces protocoles chiffrent les requêtes DNS, renforçant ainsi la confidentialité et empêchant leur interception et leur lecture par des tiers.
* Protection contre l'ID Spoofing :
  * Mise en place d'une politique stricte de filtrage des adresses IP au niveau du pare-feu pour restreindre l'accès aux services DNS aux adresses IP autorisées.
  * Mise en œuvre de l'authentification et de l'identification des utilisateurs pour accéder aux services DNS, ce qui réduit les risques d'usurpation d'identité.
* Protection contre le Cache Poisoning :
  * Mise en œuvre de DNSSEC : Le DNSSEC garantit l'intégrité et l'authenticité des réponses DNS en utilisant des signatures numériques. Cela empêche les attaquants de falsifier les réponses DNS et de rediriger les utilisateurs vers des sites malveillants.
* Protection contre les attaques DDoS :
  * Mise en place d'une infrastructure de mitigation des DDoS : L'utilisation de services de protection DDoS tiers peut aider à détecter et à atténuer les attaques DDoS en filtrant le trafic malveillant et en maintenant la disponibilité des services DNS.

## 4. Risques résiduels

* Confidentialité des requêtes DNS :
  * Risque résiduel : Bien que l'utilisation du DNS over HTTPS (DoH) ou du DNS over TLS (DoT) renforce la confidentialité des requêtes DNS, il faut s'assurer de la bonne mise en place et la compatibilité de ces protocoles avec les clients et serveurs DNS. Une mauvaise configuration pourrait entraîner une exposition potentielle des requêtes DNS.

* Protection contre l'ID Spoofing :
  * Risque résiduel : Bien que le filtrage des adresses IP au niveau du pare-feu et l'authentification des utilisateurs puissent réduire le risque d'ID Spoofing, il est possible qu'une attaque réussisse si l'attaquant parvient à compromettre les adresses IP autorisées ou à obtenir des informations d'identification légitimes. Une surveillance continue et des procédures d'authentification solides sont donc nécessaires.

* Protection contre le Cache Poisoning :
  * Risque résiduel : Si la configuration ou la gestion des clés DNSSEC est incorrecte, cela peut introduire des vulnérabilités et engendrer une moins bonne efficacité du DNSSEC. Une gestion rigoureuse des clés et des mécanismes de mise à jour est essentielle.

* Protection contre les attaques DDoS :
  * Risque résiduel : Malgré les protections qui peuvent être mise en place, il faut savoir qu'il reste possible de subir une attaque DDoS si celle-ci est plus sophistiquée, ce qui pourrait paralyser partiellement ou complètement les services DNS. Une surveillance et des tests de résistances aux attaques DDoS et des mises à jour régulières des mécanismes de défense sont donc vivement recommandés.

## 5. Validation
Afin d'avoir une validation constante de notre sécurité DNS, nous listons ici de bonnes pratiques à considérer : 

* Analyser les logs des serveurs afin de surveiller les activités suspectes, tentatives d'attaque.
* S'assurer de la bonne compatibilité entre les protocoles de sécurité et les serveurs DNS utilisés.
* Faire des tests de pénétration et d'attaques simulées pour voir si tout est mis en place comme il faut.
* Repasser en revue les fichiers de configuration des serveurs DNS, y compris les access lists, politiques de Pare-Feu, etc.


## 6. Maintenance

Afin de s'assurer d'un bon fonctionnement et d'une bonne sécurité maintenue pour le service DNS, voici quelques points qui sont à respecter : 

* Faire régulièrement les mises à jour et patch de sécurité des seerveurs DNS
* Rester à l'affut sur de nouvelles menaces éventuelles et vulnérabilités qui pourraient voir le jour.
* Offrir régulièrement des formations de bonnes pratiques de sécurité DNS au personnel responsable.
* Simuler des attaques afin d'en corriger les éventuelles failles.