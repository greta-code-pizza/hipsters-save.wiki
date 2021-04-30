Avant de vous parler de *story.rb*, il est de mon devoir de revenir un peu en arrière !

Pour mieux le comprendre, il faut avoir de bonnes bases ! Donc parlons un peu de Ruby et de Rails.

En gros Ruby c'est : " un [langage de programmation](https://fr.wikipedia.org/wiki/Langage_de_programmation) [libre](https://fr.wikipedia.org/wiki/Logiciel_libre). Il est [interprété](https://fr.wikipedia.org/wiki/Interprète_(informatique)), [orienté objet](https://fr.wikipedia.org/wiki/Programmation_orientée_objet) et multi-[paradigme](https://fr.wikipedia.org/wiki/Paradigme_(programmation))." d'après Wikipédia.

Et Rails alors ? C'est tout simplement un framework écrit en Ruby sur la base du MVC. Pous savoir comment on installe Rails => https://www.tutorialspoint.com/ruby-on-rails/rails-installation.htm

Euh c'est quoi un framework ? En regardant un peu la traduction de ce mot, frame = cardre et work= travail, on comprend vite que c'est un outil permettant de coder à l'aide avec une architecture déjà établie.

Et le MVC ça se mange ? Modèle-vue-contrôleur, pour en savoir plus, je vous conseille de jeter un oeil ou deux au Wiki de Grace !



## Père Castor racontes nous une histoire...



Il était une fois... *story.rb*. Voilà.

Plus sérieusement, ouvrons un peu nos chakras et regardons ensemble.

Donc nous avons Rails, le framwork de Ruby, qui est construit en MVC.  Et Story.rb est le M de MVC.

Enfin c'est plutôt un des M de MVC car on peut en créer plusieurs ! 

Vous l'aurey compris *story.rb* est un Model.  En gros, le Model gère les données. Il les récupère et les organise. C'est tout simplement ici que l'on fait les requêtes SQL !



Dans Rails, il y a une manière de créer vos fichiers Models grâce à l'invite de commande :

```ruby
$rails generate scaffold Story title:string content:text
```

En faisant cela nous obtenons : 

```
invoke  active_record
create    db/migrate/20180205103508_create_stories.rb
create    app/models/story.rb
invoke    test_unit
create      test/models/story_test.rb
create      test/fixtures/stories.yml
invoke  resource_route
route    resources :stories
invoke  scaffold_controller
create    app/controllers/stories_controller.rb
invoke    erb
create      app/views/stories
create      app/views/stories/index.html.erb
create      app/views/stories/edit.html.erb
create      app/views/stories/show.html.erb
create      app/views/stories/new.html.erb
create      app/views/stories/_form.html.erb
invoke    test_unit
create      test/controllers/stories_controller_test.rb
invoke    helper
create      app/helpers/stories_helper.rb
invoke      test_unit
invoke    jbuilder
create      app/views/stories/index.json.jbuilder
create      app/views/stories/show.json.jbuilder
create      app/views/stories/_story.json.jbuilder
invoke  assets
invoke    coffee
create      app/assets/javascripts/stories.coffee
invoke    scss
create      app/assets/stylesheets/stories.scss
invoke  scss
create    app/assets/stylesheets/scaffolds.scss
```

**Le nom des fichiers Models** => https://guides.rubyonrails.org/active_record_basics.html#naming-conventions



## story.rb le personnage principal ?



Pour comprendre son importance, il faut le découper. 



### Chapitre 1 : Active Record

En bref, Active Record facilite la création et l'utilisation d'objets dont les données nécessitent un stockage permanent dans une base de données. 

Je vous laisse aller regarder le Wiki de Yohan.



### Chapitre 2 : validate ou no validate !

Au final *story.rb* c'est quoi ? A quoi il sert vraiment ?

Quand on se penche sur la partie front du projet, on voit que c'est un site d'échange de liens urls. Une multitude de petits articles publiés par des utilisateurs à qui on peut laisser des commentaires. 

Chaque article peut-être mit en avant grâce à un system de notation via au nombre de "flag" gagné. 

Ces articles donc stories, sont créés par des utilisateurs. Lors de la publication, chaque story passera par la méthode validate qui passera par des méthodes de vérification comme :

- ​      already_posted_recently?
- ​      check_not_tracking_domain
- ​      check_not_new_domain_from_new_user

Et des renvoyer des messages d'erreurs si les méthodes renvoies false.



### Chapitre 3 : Des méthodes au delà des méthodes !

Des méthodes pour tout ! 

Pour les urls :

- Netoyage des urls ex:  gsub(/^http:\/\//i, "https://")
- Vérifications si l'url a déjà été enregistré
- ...



Pour les tags (badges)  :

- Vérification pour éviter les répétitions entre les titres et les tags
- Proposition de tags
- Gestion des messages d'erreurs si un tag ne convient pas etc
- ...



Pour les flags (drapeaux) :

- Calcule de la popularité des stories
- Nombre de flag minimum lors de la création d'une story
- ...



Pour les utlisateurs :

- Vérification du domaine de l'utilisateur ( bannissement ou pas)
- Vérification du status de l'utilisateur ( nouveau ou inactif ...)
- Vérification lors de la connexion ( utilisateur et modérateur)
- ...



Pour les stories :

- Suppression des stories si modérateur
- Statut de la story ( récent, expirée, etc)
- Vérification des stories identiques
- ...

