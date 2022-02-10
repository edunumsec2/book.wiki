# Introduction 

Un pull request est une requête dont le destinateur est la branche qui souhaite amener une modification, et le destinataire est la branche sur laquelle on souhaite que cette modification soit apportée. En d'autres termes, c'est une demande que l'utilisateur d'une branche adresse à l'administrateur d'une autre branche pour que celle-ci "tire vers soi", un certain nombre de modifications contenues dans la branche. 

Le cas le plus fréquent est celui dans lequel l'utilisateur d'une branche "amélioration_X" demande au master de "tirer vers soi" l'amélioration apportée par la branche. 

## Créer un pull request à partir d'une branche

À partir du moment où une branche a été créée, et que cette branche contient des modifications par rapport à la branche d'origine, un pull request est possible. 

![pullrequest1](https://github.com/edunumsec2/book/blob/master/docs/wiki/media/pullrequest1.png)

## Créer un pull request à partir d'un commit

Pour un utilisateur ne possédant pas les droits d'écriture sur le master, si ce dernier souhaite apporter une modification précise et ponctuelle à un document source du master, il peut directement *soumettre* sa modification en créant un pull request. 

![pullrequest](https://github.com/edunumsec2/book/blob/master/docs/wiki/media/pullrequest.png)
