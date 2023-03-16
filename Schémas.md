
![image](https://user-images.githubusercontent.com/107679535/225643853-f1834e06-8249-480e-9264-88000170e07c.png)

## Le réseaux est divisé en 3 zones:
-La DMZ : zone séparée du reste parce que internet doit y avoir accès. Il faut donc le mettre accèsible au public mais pas en lien direct pour des raisons de sécurité tout en gardant un accès à la DB.

-La Trusted Zone: zone privée accèsible uniquement par le réseau interne et en même temps avoir accès à la DB. 

-Users: zone des utilisateurs interne, qui auront accès à la Trusted Zone.

La DB n'est à l'intérieur d'aucune zone car elle doit être accessible à la fois par la DMZ et par la Trusted Zone. Afin de ne pas avoir de lien direct entre ces deux zones, nous avons donc choisis de la mettre à "mi chemin".