Le modèle d’architecture MVC ou Model – View – Controller est un design pattern qui a pour particularité la structuration des interfaces graphiques autour de trois entités. C’est un modèle d’architecture qui prône la séparation des responsabilités. Il est très utilisé pour les applications web car il facilite la séparation des attentes par une organisation du code. Les trois piliers autour de ce système de communication sont : le Modèle, la Vue et le Contrôleur. 

**LE MODELE**

Cœur de l’application, il représente l’état de l’application, ainsi que la logique métier ou les opérations à effectuer. Il est composé des données du programme, des algorithmes, la configuration de l’application, la logique. Son rôle est d'aller récupérer les informations « brutes » dans la base de données, de les organiser et de les assembler pour qu'elles puissent ensuite être traitées par le contrôleur. On y trouve donc entre autres les requêtes SQL.

**LA VUE**

C’est l’interface Homme Machine. Elle est responsable de la présentation du contenu via l’interface utilisateur. Elle contient des éléments visuels ainsi que la logique nécessaire pour afficher les données provenant du modèle. Elle se contente donc de récupérer des variables pour savoir ce qu'elle doit afficher. Elle est essentiellement composée de code HTML.

**LE** **CONTROLEUR**

C’est la logique du code pour la prise de décision. C’est le composant qui gère l’interaction avec l’utilisateur, fonctionne avec le modèle et, au final, sélectionne une vue à afficher. Après avoir récupérée les données avec le modèle, il les analyse, prend une décision et renvoie le texte à afficher à la vue. Il est la pièce maîtresse du modèle car c’est lui qui contrôle la réponse de l’application face à une requête.Il est possible d’avoir plusieurs modèles, vues et contrôleurs dans la même application.

La représentation ci-dessous illustre les relations entre les composants du modèle MVC. 

![](https://raw.githubusercontent.com/greta-code-pizza/lobsters/master/.wiki/architecture-mvc.jpg)


**Implémentation du modèle MVC dans Ruby on Rails**

Le modèle MVC est l'architecture système au cœur du framework Rails pour le développement de logiciels.

Ruby on Rails est une plateforme permettant le développement d’applications Web à partir du langage Ruby, où une séparation très marquée entre les trois composantes de l’architecture MVC est directement inscrite dans la mécanique de la plateforme. Par exemple, avec Ruby on Rails, il est possible d’utiliser une base de données SQL et de générer automatiquement la base d’une application Web à partir des schémas de la base de données. Ainsi, pour chaque table, on peut créer un Modèle en Ruby, une Vue permettant d’afficher et de modifier les données du Modèle et un Contrôleur. Les développeurs peuvent ensuite modifier cette base de code à leur gré. Il existe bien d’autres plateformes utilisant l’approche MVC comme cadre de développement, dont Apache Struts en Java et Django en Python.

**Le MODÈLE DANS RAILS : ActiveRecord**

Le composant qui gère le modèle dans Rails est appelé ActiveRecord. Il maintient la relation entre l’objet et la base de données, et s’occupe de la validation, de l’association et des transactions. Il maintiendra une relation extrême avec la base de données. Chaque **modèle** peut représenter une table de base de données (dans les bases de données SQL). Cet objet, en héritant de la classe *ActiveRecord-Rails*) bénéficie de capacité pour récupérer, sauvegarder, éditer et supprimer des données de la table de base de données. On utilise les objets **modèle** comme couche entre notre application et la base de données. Le **modèle** peut aussi créer des validations et des associations entre les **modèles**.Le **modèle** dans Rails utilise un nom singulier, et leurs tables de base de données correspondantes utilisent un nom pluriel. Le **modèle** permet de créer des migrations dans la base de données.

L’ActiveRecord offre plusieurs mécanismes qui sont  la capacité de:

- Représenter les modèles et leurs données.
- Représentez les associations entre ces modèles.
- Représentez les hiérarchies d'héritage via des modèles associés
- Valider les modèles avant qu'ils ne soient conservés dans la base de données

**La VUE dans Rails**

Elle affiche juste les informations qu’elle reçoit du contrôleur. Cette présentation peut être un grand nombre de type de format (*PDF, HTML, JSON, etc…*). Le résultat d’une **vue** **est** probablement une interface utilisateur.

**Le CONTRÔLEUR DANS Rails : ApplicationController**

ApplicationRecord est le composant qui joue le rôle de contrôleur dans Ruby on Rails.La classe contrôleur est une classe héritée donc d’ApplicationController. Lorsque l’application reçoit une demande, le routage détermine le contrôleur et l’action à exécuter, puis le framework rails crée une instance de ce contrôleur et exécute la méthode portant le mème nom que l’action. 

Exemple :

**Conclusion**

Le modèle MVC présente de nombreux avantages qui sont entre autres :

- ​	Une facilité pour retrouver les différents modules ou fonctions de votre code
- ​	Un débogage plus rapide
- ​	Un gain de temps à la modification ou ajout de nouvelles fonctionnalités
- ​	Un confort pour le développement, par vous-même ou un futur collaborateur
- ​	Une séparation entre la logique métier, les interfaces graphiques et la modélisation des données de telle sorte à ce que la modification de l'un ne casse pas l'autre

Malgré ces nombreux atouts, il reste des applications pour lesquelles l’architecture MVC n’est pas adapté. 

Quant à Ruby, le modèle MVC implémenté à travers le framework Rails lui offre une facilité de personnalisation du code et favorise le test des fonctionnalités à tout moment. 