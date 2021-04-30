**Active Support est** un composant qui a d'abord été conçu pour faciliter le développement de Rails mais il s'intégre facilement à un projet Ruby.  Il a pour but de fournir un certain nombre d’extensions et d’utilitaires à la librairie standard Ruby.

*Petit exemple* :

##### On aime bien  `array.fist`  ou `array.last`  mais pourquoi on ne peut pas écrire `array.second`    ??? 

avec *Active Support*, c'est possible   `[a,b,c,d,e,r,t].second =>  "b"`. 

On peut aussi utiliser `.third, .fourth et .fifth `  et comme *Ruby is fun* `.forty_two` existe !



Grâce à la modularité d'Active Support, son emprunte mémoire est très légère.  

On peut ne charger qu'une seule méthode, celle dont on a besoin. 

 `require 'active_support/core_ext/integer/multiple.rb'`   et utiliser `4.multiple_of?(2) # => true`

ou charger toutes les méthodes disponibles pour la classe `require active_support/core_ext/array`,

ou tout simplement `require 'active_support/all'`pour  avoir accèss à toutes les extensions. 



# **Installation**

Pour le projet Ruby  non-Rails : 

vous pouvez installer *Active Support* avec`$ gem install activesupport`

ou ajouter `gem 'activesupport'`  dans votre **Gemfile** et lancer un `bundle install`

Pour le projet Rails, vous avez déjà accès à *Active Support*.



## Les méthodes qui simplifient la vie. ##



 ##### Dans  `active_support/core_ext/string`  on trouve des méthodes comme :



 ==remove() :==  `"Hello World".remove(/Hello /) # => "World"` supprime toutes les occurrences du modèle ;

==squish :==  `" \n  foo\n\r \t bar \n".squish # => "foo bar"`  supprime les espaces blanches de début et de fin, et remplace des séries d'espaces blanchess par une seule espace ; 

 ==truncate_words() :== 

```
"Oh dear! Oh dear! I shall be late!".truncate_words(4)# => "Oh dear! Oh dear!..."
```

renvoie une copie de la chaîne des caractéres récepteurs tronquée après un nombre de mots donné ;

==at(position) :== 

```
"hello".at(0)  # => "h"
"hello".at(4)  # => "o"
"hello".at(-1) # => "o"
"hello".at(10) # => nil
```

renvoie le caractère de la chaîne à l'index donné ;

==titleize== :  `"hello world".titleize => "Hello World" `

==parametrize :==  `"John Smith".parameterize(preserve_case: true) # => "John-Smith"`

==humanize :== 

```
"author_id".humanize                    # => "Author"
"author_id".humanize(capitalize: false) # => "author"
"comments_count".humanize               # => "Comments count"
"_id".humanize                          # => "Id"
```

==to_date, to_time, to_datetime :== 

```
"2010-07-27".to_date              # => Tue, 27 Jul 2010
"2010-07-27 23:37:00".to_time     # => 2010-07-27 23:37:00 +0200
"2010-07-27 23:37:00".to_datetime # => Tue, 27 Jul 2010 23:37:00 +0000
```



##### `active_support/core_ext/numeric/conversions.rb` aide a transformer un numéro en chaîne de caractéres dans des formats très utiles :

```
1235551234.to_s(:phone, area_code: true)
# => (123) 555-1234
```

```
1234567890.506.to_s(:currency, precision: 2)  # => $1,234,567,890.51
```

```
12345678.to_s(:delimited)  # => 12,345,678
```

```
1234567890123.to_s(:human_size)        # => 1.12 TB
```

```
1234567890.to_s(:human)        # => "1.23 Billion"
```



#####  avec `active_support/core_ext/enumerable.rb`  vous pouvez faire :

```
1, 2, 3].sum # => 6
(1..100).sum  # => 5050
```

et ça :

```
(1..5).sum {|n| n * 2 } # => 30
[2, 4, 6, 8, 10].sum    # => 30
```

ou ça :

```
[[1, 2], [2, 3], [3, 4]].sum    # => [1, 2, 2, 3, 3, 4]
[[1, 2], [2, 3], [3, 4]].sum.sum   # => 15
```

et pourquoi pas :

```
[{ name: "David" }, { name: "Rafael" }, { name: "Aaron" }].pluck(:name) # => ["David", "Rafael", "Aaron"]
[{ id: 1, name: "David" }, { id: 2, name: "Rafael" }].pluck(:id, :name) # => [[1, "David"], [2, "Rafael"]]
```



##### vous voulez  supprimer les nombres impairs dans un tableau ? 

``active_support/core_ext/array/extract.rb`  et sa méthode extract le fera pour vous

```
numbers = [0, 1, 2, 3, 4, 5, 6, 7, 8, 9]
odd_numbers = numbers.extract! { |number| number.odd? } # => [1, 3, 5, 7, 9]
numbers # => [0, 2, 4, 6, 8]
```
### Extensions Object

On a souvent besoin de tester la non nullité d'objet  et  ==try== va vous simplifier la tâche:

```
# Sans try 
@person ? @person.name : nil 
# Avec try 
@person.try(:name)
```

==try== va essayer d’appeler la méthode sur le receveur et renvoyer la valeur ou `nil`  plutôt qu’une exception si le receveur est nul.

==to_query== va transformer `Hash` en `URL query string` :

```
{name: 'David', nationality: 'Danish'}.to_query
# => "name=David&nationality=Danish"
```





[Rubyonrails doc](https://api.rubyonrails.org/classes/ActiveSupport.html)

[Active Support Core Extensions](https://guides.rubyonrails.org/active_support_core_extensions.html)

[Code Source](https://github.com/rails/rails/tree/main/activesupport)

