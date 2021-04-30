* Evolution de la base de données ==>  éviter de créer base de données en local **et ** en ligne
* Migration de structure de données et migration de données

Fichier migré : **20200809023435_action_entite.db**

20200809023435 --> date et heure de de la commande (timestamp)



migration -> 

```cmd
rails g migration CreatePostsTable title:string content:text
```

* créé une sous-classe de la classe **ActiveRecord::Migration** avec une méthode change qui effectue une action sur la bdd

* Au lieu d'utiliser la méthode change, on peut également créer deux méthodes : **up** pour ajouter une modification de la base de données et **down** pour retirer cette modification de la base de données

* la classe est créée dans db/migrate/

  

```cmd
rails db:migrate
```

* met à jour la bdd en ligne en effectuant les migrations 

```cmd
rails db:rollback
```

* inverser dernière migration -> Create table devient Drop table

  ```cmd
  rails db:rollback VERSION=X
  ```

* Remet la base données à l'état ou elle était à lla version X demandée (X étant le timestamp de dernier fichier voulu)

  ```cmd
  rails db:rollback STEP=2
  ```

* Inverse les deux dernières migrations



* **Bien penser à faire des migrations reversibles** : Active Record sait comment inverser certaines migration mais pas toutes ! Il est donc important de créer les méthodes **up** et **down** au cas où la migration que l'on souhaite effectuer est complexe. Par exemple, si la migration est **remove_column** dans une méthode **change**, si l'on fait un rollback, cela va ajouter une colonne mais **vide**. Dans ce cas, il est important de créer une méthode **up** (qui va enlever la colonne voulue) et une méthode **down** qui va créer une colonneavec ce que l'on veut à l'interieur en cas de roolback.

* Si l'on veut supprimer une migration, **attention** ! il ne faut pas supprimer le fichier à la main, il vaut mieux faire une nouvelle migration. Supprimer une table en faisant appel à la fonction remove_table par exemple.

* Active Record fournit des méthodes qui permettent de définir des tâches de modification de la structure de la base de données.

  

* ```ruby
  class CreateContacts < ActiveRecord::Migration
      def self.up
        create_table :contacts do |t|
          t.string :name
          t.string :email
        end
      end
  
      def self.down
        drop_table :contacts
      end
    end
  ```

  Cette migration ajoute une table **contacts**, possédant deux colonnes **name** et **email** de type texte

  avec la méthode **down**

  

  en ruby :

  ```ruby
  t.string :name
  ```

  est en fait la contraction de 

  ```ruby
  t.column :string, :name
  ```

  

  ### Quelques méthodes fournies par Active Record :



#### Création :

​	create_table

​	add_index

​	add_column



		#### Modification :

​	change_column

​	change_table

​	rename_table

​	rename_index

​	rename_column



	#### Suppression :

​	drop_table

​	remove_column

​	remove_index	





