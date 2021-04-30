Les routes représentent la façon d’accéder à l’application et ses fonctionnalités et le moyen pour l’utilisateur d’interagir avec ces dernières.

 

### **Le router**

Le router représente le point de départ de l’application, il va s’occuper de décortiquer une requête ou URL et de rediriger l’utilisateur vers la route correspondante parmi une liste prédéfinie de routes.

On peut comparer un router à un hôtelier qui dirige les clients vers les bonnes chambres.

​             

### **Types de requête**

Plusieurs types de requête pour communiquer de façons différentes avec l’application existent :

[Requêtes HTTP]: https://developer.mozilla.org/fr/docs/Web/HTTP/Methods

La requête ou l'URL va déterminer quel `controlleur` sera appelé et quelle `action` ou `méthode` sera exécutée.



### **Routing dans Rails**

Dans Ruby on Rails, l'ajout d'une route s'effectue dans le fichier `app/config/routes.rb`

A l'intérieur du block de code présent dans ce fichier, il faut lister les différentes routes de l'application :

```ruby
Rails.application.routes.draw do

	# Liste de routes

end
```

Le première route qui devrait être configurée est le root, la première page que l'utilisateur rencontrera :

```ruby
Rails.application.routes.draw do

	root :to => "home#index"

end
```

Root est comme son nom l'indique le chemin racine de l'application, `"welcome#index"` est en ce qui le concerne le nom du contrôleur et de l'action à effectuer.



### Le fonctionnement des routes

Le fonctionnement ? Prenons l'exemple d'une route simple de l'application Lobsters :

```ruby
get "/newest" => "home#newest"
```

Tout d'abord, une petite parenthèse sur "get", ce mot représente une méthode faisant parti de Rails qui prend de base 2 arguments : un string et un hash.

Les sucres syntaxiques de Ruby peuvent donc s’appliquer ici, si l’on reprend l’exemple de l’appel de la méthode get juste au-dessus, cette écriture d’appel de la méthode fonctionne tout aussi bien :

```ruby
get("/newest" , {:controller => "home", :action => "newest" })
```

On peut clairement voir ici que la fonction va aller chercher la méthode `newest` sur le `controller` home.

L’exemple du dessus ne prend cependant qu'un seul argument : un hash, qui est la syntaxe la plus contracté que nous autorise Rails d’appeler la méthode et donc d’écrire une route.

Si cette route reçoit la requête correspondante, à savoir `/newest` le route va s'occuper de chercher le fichier `Controller` correspondant nommé `app/controllers/home_controller.rb` (La convention de nommage doit être respectée à la création du fichier `controller` sinon le système de Rails ne trouvera pas le fichier) pour y exécuter la méthode `newest`.

A l'exécution de la méthode `newest` , par défaut, Rails va toujours essayer de charger une vue (dans ce cas `app/views/home/newest.html.erb` qui doit exister et avoir le bon nom sous peine d’erreur la aussi.) cependant il est possible d'outrepasser le comportement par défaut en changeant le contenu de la méthode `newest` afin de par exemple diriger vers une autre vue, faire une redirection ou bien encore de renvoyer de de la donnée sous forme JSON.



### **Resources**

Parmi les possibilités pour configurer les routes, (contraintes, alias, spécification des formats...) dont je ne ferai pas ici la description exhaustive, existe `resources` : Rails nous autorise à automatiser la création de routes qui sont le plus souvent utilisées comme celles utilisées par le principe du [CRUD](https://fr.wikipedia.org/wiki/CRUD) .

Ainsi, simplement ajouter `resources` suivi d'un sujet va créer une liste de routes par défaut :

```ruby
Rails.application.routes.draw do
  resources :posts
end
```

Admettons que l'on souhaite créer un système de post (Pouvoir créer, éditer et supprimer des messages) En ajoutant simplement cette ligne, rails va générer toutes les routes et les helpers nécessaires au bon fonctionnement d'un CRUD : 

 ```ruby
 posts GET    			/posts(.:format) 				posts#index
 
 POST   					/posts(.:format)				posts#create
 
 new_post GET   			/posts/new(.:format)			posts#new
 
 edit_post GET    		/posts/:id/edit(.:format)		posts#edit
 
 post GET    			/posts/:id(.:format)			posts#show
 
 PATCH  					/posts/:id(.:format)			posts#update
 
 PUT    					/posts/:id(.:format)			posts#update
 
 DELETE 					/posts/:id(.:format)			posts#destroy
 ```

Il faudra ensuite créer les contrôleurs, méthodes et vues correspondantes.



Il est possible de customiser encore plus ce block de code en excluant des routes par défaut mais aussi la possibilité d'en ajouter :

```ruby
  resources :posts, except: [:index] do
    post "upvote"
    post "flag"
    post "unvote"
    post "undelete"
    post "hide"
    post "unhide"
    post "save"
    post "unsave"
  end
```



### Conclusion

Il y a bien d'autres features en ce qui concerne les routes, je conseille d'explorer la documentation pour plus de détails sur ces possibilités.