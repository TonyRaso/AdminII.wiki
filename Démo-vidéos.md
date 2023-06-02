# WEB

https://github.com/TonyRaso/AdminII/assets/107679535/54b4c616-9aae-43f7-8f4f-7afcc1ddd125

Les deux sites sont accessibles aux adresses suivants : 
* https://www.l1-4.ephec-ti.be/
* https://b2b.l1-4.ephec-ti.be/

Le site b2b est relié à notre db et les deux sites sont sécurisé par https

https://github.com/TonyRaso/AdminII/assets/107679535/b2f6ab02-3ffb-4b67-bf58-b7936a2f05b8

Les sites publiques sont bien accessibles par les utilisateurs interne de l'entreprise.  

# Sécu dns

https://github.com/TonyRaso/AdminII/assets/107679535/b5c2372c-9afb-4919-83aa-b84ff09dc687


Grâce au site dnssec-analyser de Verisign Labs, on peut voir que le DNSSEC est correctement implémenté


# Mail publique


https://github.com/TonyRaso/AdminII/assets/107679535/07d638a9-3c92-401f-8690-a6993d5f99b8

Il est possible de se connecter depuis un ordinateur connecté à internet à un compte existant dans l'entreprise via Thunderbird avec un chiffrement SMTP et IMAP. Il est aussi possible d'envoyer et recevoir des emails avec d'autres comptes de l'entreprise. Malheureusement il n'est pas possible d'en envoyer vers des adresses externes.

# Sécu Mail publique


https://github.com/TonyRaso/AdminII/assets/107679535/5ab66885-52ae-44cb-af83-accc2ccb5ed1

Le site MXToolbox nous permet de vérifier que nous avons bien mis en place les mécanismes SPF/DKIM/DMARK.

