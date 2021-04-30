



# ActiveRecords ? Kesako ?



## qu'est ce que ActiveRecord ?



### sommaire

* [introduction](#intro)
* [object relationnal mapping](orm)
* [utilités](#utils)
* [convention et configuration](#convAndConf)
* [création d'un modèle ActiveRecord](#creation)
* [crud](#crud)
* [validations](#validation)
* [callback](#callback)
* [migrations](#migration)
* [conclusion](#conclusion)

<div id="intro" />

### introduction

Si vous utilisez rails vous avez surement remarqué que tous vos model sont extends de votre objet ApplicationRecord se trouvant dans le fichier `application_record.rb`qui lui même est enfant de l'objet ActiveRecords. On est donc en droit de se demander mais qu'est ce que cette objet ActiveRecord s'agit-il de magie noir ou bien d'un coup de génie de la part des développeur de rails.



Cet article devrait répondre à certains questionnements quant au fonctionnement de cet objet incontournable de rails.



Dans rails ActiveRecords (en français enregistrement actif)  représente le **M** de **MVC** il est responsable de la représentation de la données et de la logique métier. Voilà c'est tout, ou pas. Il facilite la création et l'utilisation d'objets métier dont les données nécessitent un enregistrement en base de données. Il s'agit d'une description d'un système de mappage relationnel objet. Mais quelle est cette sorcellerie !?

<div id="orm" />

### object relationnal mapping (ORM)

Le mapping d'objet relationnel consiste à déclarer une association entre une (ou plusieurs) classe et une table, chaque attribut de cette classe correspond à un champ de la table associé (il ne s'agit donc pas de sorcellerie) . En utilisant ORM, les propriétés et les relations des objets peuvent être facilement stockées et récupérées à partir d'une base de données sans écrire directement du SQL et avec moins de code global d'accès à la base de données. Pour faire simple, il s'agit d'un programme qui permet de simuler une base de données orientée objets.

<div id="utils" />

### utilités

Dans ActiveRecords les objets transportent à la fois des données et des comportements qui opère sur ces données. Il nous offrent des focntionnalités très intéréssantes tel que:

- La représentation des modèles et de leur données
- La représentation des relation entre ces modèles
- La validation des modèles avant qu'ils ne soient conservés dans la base de données
- Effectuer des opérations à la manière de l'orientée objet

<div id="convAndConf" />

## convention et configuration

L’utilisation d’un framework ORM demande souvent pas mal de configuration. Cependant, si vous suivez les conventions adoptées par rails vous aurez très peu de configuration à écrire (dans certains cas aucune configuration) lors de la création de modèles ActiveRecord.



Par défaut ActiveRecord utilise certaines conventions de nommage pour savoir comment créer le mappage entre les modèles et les différentes tables. Rails mettra vos noms de classes au pluriel afin de trouver la table de base de données correspondantes. En suivant cette logique une classe du nom de `User` devrait avoir une table du nom de `users`. Les outils de pluralisation de Rails sont très puissants, ils peuvent pluraliser ou singulariser des mots réguliers et irréguliers. Lorsque vous utilisez des noms de classe composés de deux mots ou plus, le nom de la classe doit suivre les conventions de Ruby en utilisant le **CamelCase** tandis que le nom de la table doit contenir les mots séparés d’un trait de soulignement (**snake_case**). Exemple :

<div align="center">

| Model / Class | Table / Schema |
| ------------- | -------------- |
| User          | ursers         |
| Article       | articles       |
| BookCategory  | book_categorys |

</div>

Il existe aussi des conventions de nommage pour les colonnes dans les tables en base de données.



* Clés étrangère : Ces champs doivent être nommées en fonction du modèle par exemple pour une table `books` qui à un modèle `Book` on utilisera le pattern `book_id`
* Clés primaire : par défaut ActiveRecords utilisera un entier nommé id comme clé primaire



Il existe également des noms de colonnes facultatifs qui ajoutent des fonctionnalités supplémentaires aux instances ActiveRecord :



* created_at : obtient automatiquement la date et l’heure actuelles lorsque l’enregistrement est créé pour la première fois.
* updated_at : obtient automatiquement la date et l’heure chaque fois que l'enregistrement est mis à jour.



Il en existe encore pas mal d'autres mais nous ne les verrons pas tous en détail ici je vous invite à aller voir la doc de Rails pour avoir plus de détails, et prendre connaissance des ses noms de colonnes contenant déjà des fonctionnalités implémentées dans ActiveRecord.



**Bon à savoir** : Il es possible de modifier ou d'ignorer les conventions de nommages ce qui peut être utilie si on utilise une base de données déjà faites, nous ne verrons pas comment ignorer ces conventions je vous invite (encore) à aller voir la doc de Rails pour avoir plus de détails.

<div id="creation" />

## création d'un modèle ActiveRecord



Pour créer des modèles ActiveRecord, sous-classez la classe `ApplicationRecord` et c'est tout vous êtes prêt à utiliser ActiveRecord.

```ruby
class Book < ApplicationRecord
end
```



Cela créera un modèle de `Book`, mappé à une table `books`. Suite à ça vous pourrez mapper les colonnes de chaque ligne de cette table avec lees attributs de votre modèle. Imaginons que la table `books` est été crée comme ça :

```sql
CREATE TABLE books (
  id int(11) NOT NULL auto_increment,
  name varchar(255),
  PRIMARY KEY  (id)
);
```



Le moreceau de code ci-dessus créera une table `Books` contenant un `id` et un  `name` grâce à l'ActiveRecord nous pouvons écrire du code tel que :

```ruby
b = Book.new
b.name = "a book"
puts b.name # expected "a book"
```

<div id="crud" />

## crud

### create

Les objets ActiveRecord peuvent être créés à partir d'un hachage, d'un bloc ou avoir leurs attributs définis manuellement après la création. Pour l'exemple nous utiliseront des pokemon qui auront deux attributs un `name` et un `type` l'appel à la méthode `create` sauvegardera un nouvel enregistrement :

```ruby
pokemon = Pokemon.create(name: "pikachu", type: "electric")
```

 

SI à la place vous utilisez juste la méthode `new` vous instancierez  votre objets dans l'enregistrer

```ruby
pokemon = Pokemon.new
pokemon.name = "pikachu"
pokemon.type = "electric"
```



il faudra appelé la méthode `pokemon.save` pour valider l'enregistrement.



### read

ActiveRecord fournit une API riche pour acceder au données. quelques méthodes comme exemple :

```ruby
pokemons = Pokemon.all
```

```ruby
pokemon = Pokemon.first
```

```ruby
pikachu = Pokemon.find_by(name: "pikachu")
```

```ruby
electric_pokemon = Pokemon.where(type: "electric").order(created_at: :desc)
```



vous pouvez avoir encore plus d'exemple en allant sur [ActiveRecord Query](https://guides.rubyonrails.org/active_record_querying.html)



### update

comme pour la lecture de donnée la mis à jour comporte aussi lusieur méthode intéréssante :

```ruby
pikachu = Pokemon.find_by(name: "pikachu")
pikachu.name = "raichu"
pikachu.save
```

```ruby
pikachu = Pokemon.find_by(name: "pikachu")
pikachu.update(name: "raichu")
```



### delete

De la même manière nous puvons suppprimer un enregistrement en base de données, pour l'exemple nous allons supprimer ratata car tout le monde déteste ratata :

```ruby
ratata = Pokemon.find_by(name: "ratata")
ratata.destroy
```

```ruby
Pokemon.destroy_by(name: "ratata")
```

et voilà une bonne chose de faites, si nous voulons supprimer tout les pokemon on peut utiliser :

```ruby
Pokemon.destroy_all
```

<div id="validation" />

## validations

ActiveRecord permet aussi de valider le contenu de vos modèles avant de les envoyer en base de données, il contientt pas mal de méthode encore une fois qui permettent de verifier si la valeur d'un attribut n'est pas vide si il suit un format spécifique indiqué ou bien si il est unique il va vérifier si il n'est pas déjà enregistrer. ActiveRecord renverra false si la données ne lui parait pas correct :

```ruby
class Pokemon < ApplicationRecord
  validates :name, presence: true
end
```

```ruby
irb> pikachu = Pokemon.new
irb> pikachu.save
=> false
irb> pikachu.save!
```

Pour en savoir plus vous pouvez aller voir sur [ActiveRecord validations guide](https://guides.rubyonrails.org/active_record_validations.html)

<div id="callback" />

## callbacks

les `CallBacks` de ActiveRecord vous permettent de lier du code à certains événement dy cycle de vie de vos modèles comme la  création d'un nouvel enregistrement la suppresion ou autre. vous pouvez en savoir plus sur les callbacks en allan voir sur [ActiveRecord callbacks](https://guides.rubyonrails.org/active_record_callbacks.html).

<div id="migration" />

## migrations

Rails nous permes aussi de gérer un schéma de base de données appelé migrations. Les migrations sont des fichiers indiquant le schéma d'une table qui peut être prit en charge sur n'importe qu'elle base de donnée utilisnt ActiveRecord. Petit exemple :

```ruby
class CreatePokemon < ActiveRecord::Migration[6.0]
  def change
    create_table :pokemons do |poke|
      poke.string :name
      poke.string :type
      poke.text :description
      poke.integer :hp
    end
  end
end
```



Pour créer la table exécutez :

```shell
rails db:migrate
```



Pour la réstaurer exécutez :

```shell
rails db:rollback
```

<div id="conclusion" />

## conclusion

Pour conclure nous pouvons dire que l'ActiveRecord est quand même bien pratique si l'on pouvait tout résumer on dirait qu'il est le M de MVC qu'il s'occupe de la gestion des tables il apporte tout un tas de fonctionnnalités permettant de traiter les données à la façon orienté objet.



J'éspère que cette article vous sera utiles, si le sujet vous intéressent vous trouverez encore plus d'information sur la documentation officiel de Rails.
