# La petite histoire de story.rb



Avant de vous parler de *story.rb*, il est de mon devoir de revenir un peu en arrière !

Pour mieux le comprendre, il faut avoir de bonnes bases ! Donc parlons un peu de Ruby et de Rails.

En gros Ruby c'est : " un [langage de programmation](https://fr.wikipedia.org/wiki/Langage_de_programmation) [libre](https://fr.wikipedia.org/wiki/Logiciel_libre). Il est [interprété](https://fr.wikipedia.org/wiki/Interprète_(informatique)), [orienté objet](https://fr.wikipedia.org/wiki/Programmation_orientée_objet) et multi-[paradigme](https://fr.wikipedia.org/wiki/Paradigme_(programmation))." d'après Wikipédia.

Et Rails alors ? C'est tout simplement un framework écrit en Ruby sur la base du MVC. Pous savoir comment on installe Rails => https://www.tutorialspoint.com/ruby-on-rails/rails-installation.htm

Euh c'est quoi un framework ? En regardant un peu la traduction de ce mot, frame = cardre et work= travail, on comprend vite que c'est un outil permettant de coder à l'aide avec une architecture déjà établie.

Et le MVC ça se mange ? Modèle-vue-contrôleur, pour en savoir plus, je vous conseille de jeter un oeil ou deux au Wiki de Grace !



## Père Castor racontes nous une histoire...



Il était une fois... *story.rb*. Voilà.

Plus sérieusement, ouvrons un peu nos chakras et regardons ensemble.

Donc nous avons Rails, le framework de Ruby, qui est construit en MVC.  Et Story.rb est le M de MVC.

Enfin c'est plutôt un des M de MVC car on peut en créer plusieurs ! 

Vous l'aurey compris *story.rb* est un Model.  En gros, le Model gère les données. Il les récupère et les organise. C'est tout simplement ici que l'on fait les requêtes SQL !



Dans Rails, il y a deux manières de créer vos fichiers Models grâce à l'invite de commande :

Celle qui nous interesse :

```ruby
$rails generate scaffold Story title:string content:text
```

En faisant cela nous obtenons : 

```ruby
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



La plus simple :

```ruby
 rails g model story
```

Qui donne :

```ruby
invoke  active_record
create    db/migrate/<timestamp>_create_stories.rb
create    app/models/story.rb
invoke    test_unit
create      test/models/story_test.rb
create      test/fixtures/stories.yml
```



Comment nommer correctement ses fichiers ?

**Le nom des fichiers Models** => https://guides.rubyonrails.org/active_record_basics.html#naming-conventions



## story.rb, le personnage principal ?



Pour comprendre son importance, il faut le découper. En passant par les Actives Records, qui font le lien vers la base de données. Et l'ensemble des méthodes permettant la stabilité, la sécurité, la propreté des stories.



### Chapitre 1 : Active Record



En bref, Active Record facilite la création et l'utilisation d'objets dont les données nécessitent un stockage permanent dans une base de données. 

#### a ) Les liens vers un autre model

```ruby
belongs_to :user
```

Le ***belong_to*** établit une **connexion vers un model.** A ne pas confondre avec la table d'une base de donnée. Même si c'est quasiment le même chose, le model sera toujours **au singulier** ! Ici user est le model de la base de donnéé de users.

Il produit une connexion un-à-un **unidirectionnelle**. En gros *Story* connait *user* mais *user* ne voit pas *Story*.

Pour faire ce lien dans les deux sens, on utilise :

```ruby
has_many :comments,
         :inverse_of => :story,
         :dependent => :destroy

has_one :story_text, foreign_key: :id, dependent: :destroy, inverse_of: :story
```

***has_many*** veut dire que le model Story a **plusieurs associations**.  Comme par exemple un auteur qui a écrit plusieurs livres.

***has_one*** signigie que le model Story a **une seule asscociations**. Un livre qui n'aurait qu'un seul auteur.

Lien utile : https://guides.rubyonrails.org/association_basics.html#controlling-association-scope

#### b ) Scope ou scopera pas 

Si **belong_to**, **has_many** et **has_one** sont des méthodes de classe dîtes **associative**. Scope est une méthode de classe dîte **relationnelle**.

```ruby
scope :deleted, -> { where(is_expired: true) }
```

Scope va tout simplement affiner les requêtes SQL. 

Pour cela, il lui faut deux choses :

- un nom. Ici : delected
- une requête. ici :  where

Lien utilie : https://www.rubyguides.com/2019/10/scopes-in-ruby-on-rails/



#### c ) Validates 

Les validations sont utilisées pour garantir que seules les données valides sont enregistrées dans votre base de données. Par exemple, il peut être important pour votre application de s'assurer que chaque utilisateur fournit une adresse e-mail et une adresse postale valides.

```ruby
validates :title, length: { :in => 3..150 }
```

Ici, on verifie si le titre est bien d'une longueur de minimum de 3 charactéres à maximum 150.



#### d ) Les callbacks

Les rappels sont des **hooks** dans le *cycle de vie d'un objet* Active Record qui vous permettent de **déclencher la logique** avant ou après une modification de l'état de l'objet.

```ruby
  before_validation :assign_short_id_and_score, :on => :create

  before_create :assign_initial_hotness

  before_save :log_moderation

  before_save :fix_bogus_chars

  after_create :mark_submitter, :record_initial_upvote

  after_save :update_merged_into_story_comments, :recalculate_hotness!
```

Ici, on peut voir les différents **hooks** : before_create, after_create , etc.

Ces **hooks**, "crochets" en français, sont **associés à des méthodes** qui sont déclarées dans story.rb. Voir Chapitre 3.



Pour plus de détails, je vous laisse aller regarder le Wiki de Yohan => https://github.com/greta-code-pizza/lobsters/wiki/ActiveRecords--Kesako

Lien utile : https://api.rubyonrails.org/classes/ActiveRecord/Callbacks.html



### Chapitre 2 : validate or no validate !



Au final *story.rb* c'est quoi ? A quoi il sert vraiment ?

Quand on se penche sur la partie front du projet, on voit que c'est un site d'échange de liens urls. Une multitude de petits articles publiés par des utilisateurs à qui on peut laisser des commentaires. 

Chaque article peut-être mit en avant grâce à un system de notation via aux nombres de "flag" gagnés. 

Ces articles, donc stories, sont créés par des utilisateurs. Lors de la publication, chaque story passera par  ***validate*** qui passera par des méthodes de vérification comme :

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

- Vérification du status de l'utilisateur ( nouveau ou inactif ...)
- Vérification lors de la connexion ( utilisateur et modérateur)
- ...



Pour les stories :

- Suppression des stories si modérateur
- Statut de la story ( récent, expirée, etc)
- Vérification des stories identiques
- ...



En bref, story.rb est l'étoile de la mort qui tue ! ^^









