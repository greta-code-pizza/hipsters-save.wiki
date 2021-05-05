<div align="center">
    <h1>
        Audit qualité hipsters
    </h1>
</div>

[![Maintainability](https://api.codeclimate.com/v1/badges/9d0328e288fcf5afb83e/maintainability)](https://codeclimate.com/github/greta-code-pizza/lobsters/maintainability)[![Codacy Badge](https://app.codacy.com/project/badge/Grade/43ed777e8f0a4685b9025652096296f1)](https://www.codacy.com/gh/yohann-kevin/lobsters/dashboard?utm_source=github.com&amp;utm_medium=referral&amp;utm_content=yohann-kevin/lobsters&amp;utm_campaign=Badge_Grade)![Known Vulnerabilities](https://snyk.io/test/github/greta-code-pizza/hipsters/badge.svg)

## Sommaires

* [Fichiers complexes](#complexity)
* [Duplication](#duplication)
* [Fichiers prioritaires](#priority)
* [Injection sql](#sql)
* [Mass assignement](#mass)

<div id="complexity"></div>

## Fichiers complexes

Les fichiers trop complèxe sont un problème pour la maintenabilités du codes dans le temp cet audit à pour but de rassembler les fichier comportant les codes les plus complèxe afin de pouvoir les améliorer .

### Story.rb :

Le fichier comporte 822 (max: 250) ligne il serait intéréssé de regarder comment refactoriser ce fichier afin de réstreindre ces résponsabilités.

Il comporte 71 méthodes (max: 20)

### Search.rb :

Le fichier comporte une méthode du nom de `search_for_user!` qui possède 116 lignes de codes (max: 25)

### Sponge.rb :

Le fichier comporte une méthode du nom de `fetch` qui possède 112 lignes de codes (max: 25)

### Login_controller.rb :

Le fichier comporte une méthode du nom de `login` qui possède 60 lignes de codes (max: 25)

### Utils.rb :

Le fichier comporte une éxpression logique très complexe il serait bien de la simplifier.

ligne 9 à 11 :

```ruby
if (ord >= 48 && ord <= 57) || (ord >= 65 && ord <= 90) || (ord >= 97 && ord <= 122)
  str += chr
end
```

<div id="duplication"></div>

## Duplication

Les duplications impactent aussi la maintenabilité même s'ils sont moins importants que les complexités. Afin de dégrossir le problème, nous prioriserons les fichiers comportant plus de 3 duplications (3 inclus).

* replies_controller.rb
* comment.rb
* home_controller.rb



### Replies_controller.rb :

Le fichier comporte trois méthodes similaires.

ligne 7 à 11 :

```ruby
  def all
    render action: 'placeholder' and return
    @heading = @title = "All Your Replies"
    @replies = ReplyingComment
                 .for_user(@user.id)
```

ligne 18 à 22 :

```ruby
  def comments
    render action: 'placeholder' and return
    @heading = @title = "Your Comment Replies"
    @replies = ReplyingComment
                 .comment_replies_for(@user.id)
```

ligne 29 à 33 :

```ruby
  def stories
    render action: 'placeholder' and return
    @heading = @title = "Your Story Replies"
    @replies = ReplyingComment
                 .story_replies_for(@user.id)
```

### Comment.rb :

Le fichier comporte trois méthodes similaires. Dont une qui est similaire à une méthode présente dans un autre fichier !

ligne 163 à 167 :

```ruby
    h.each do |k|
      if k.is_a?(Symbol)
        js[k] = self.send(k)
      elsif k.is_a?(Hash)
        if k.values.first.is_a?(Symbol)
```

Ce morceau de code est similaire à une méthode présente dans Story.rb ligne 316 à 320 :

```ruby
 	# this code is on story.rb !  
	h.each do |k|
      if k.is_a?(Symbol)
        js[k] = self.send(k)
      elsif k.is_a?(Hash)
        if k.values.first.is_a?(Symbol)
```

ligne 261 à 265 :

```ruby
        if u.pushover_mentions?
          u.pushover!(
            :title => "#{Rails.application.name} mention by " <<
              "#{self.user.username} on #{self.story.title}",
            :message => self.plaintext_comment,
```

ligne 300 à 304 :

```ruby
      if u.pushover_replies?
        u.pushover!(
          :title => "#{Rails.application.name} reply from " <<
            "#{self.user.username} on #{self.story.title}",
          :message => self.plaintext_comment,
```



### Home_controller.rb :

Le fichier comporte quatre méthodes similaires.

ligne 146 à 150 :

```ruby
    respond_to do |format|
      format.html { render :action => "index" }
      format.rss {
        render :action => "rss", :layout => false
      }
```

ligne 213 à 216 :

```ruby
    respond_to do |format|
      format.html { render :action => "index" }
      format.rss { render :action => "rss", :layout => false }
      format.json { render :json => @stories }
```

ligne 241 à 244 :

```ruby
    respond_to do |format|
      format.html { render :action => "index" }
      format.rss { render :action => "rss", :layout => false }
      format.json { render :json => @stories }
```

ligne 264 à 267 :

```ruby
    respond_to do |format|
      format.html { render :action => "index" }
      format.rss { render :action => "rss", :layout => false }
      format.json { render :json => @stories }
```

<div id="priority"></div>

## Fichiers prioritaires :

Afin des définir les fichiers prioritaires pour le refactoring nous prendrons en compte le nombre de ticket que codeclimate à attribué à ce fichier ainsi que ça note (de **C** à **F**) et le nombre de ligne de code.



1. Story.rb -> 822 ligne -> 25 tickets -> **F**

2. Comment.rb -> 419 ligne -> 13 tickets -> **D**

3. User.rb -> 487 ligne -> 3 tickets -> **D**

4. Stories_controller.rb -> 367 ligne -> 9 tickets -> **D**

5. Coments_controller -> 301 ligne -> 9 tickets -> **D**

6. Search.rb -> 184 ligne -> 4 tickets -> **D**

7. Home_controller.rb -> 305 ligne -> 8 tickets -> **C**

8. Application_helper.rb -> 147 ligne -> 8 tickets -> **C**

9. Sponge.rb -> 211 ligne -> 5 tickets -> **C**

10. login_controller -> 166 ligne -> 4 tickets -> **C**

    ![](https://raw.githubusercontent.com/greta-code-pizza/lobsters/master/.wiki/maintability.png)

<div id="sql"></div>

## Injection sql :

Les injections sql peuvent poser de gros problèmes de sécurité nous utiliserons codacy pour relevé les endroits ou des injections sql sont possible.

### Story.rb :

ligne 476 :

```ruby
flags = (select count(*) from votes where story_id = stories.id and comment_id is null and vote = -1),
```

### Search.rb :

ligne 145 :

```ruby
"(#{story_text_match_sql}) DESC"))
```

### Traffic_helper.rb :

ligne 22 :

```ruby
from
```

ligne 48 :

```ruby
select
```

### Comment.rb :

ligne 324 :

```ruby
flags = (select count(*) from votes where comment_id = comments.id and vote = -1),
```

### Flagged_commenters.rb :

ligne 62 :

```ruby
(sum(flags) 
```

<div id="mass"></div>

## Affectation de masse (Mass Assignement) :

Codacy nous montre aussi que l'affectation de masse n'a pas été pris en compte lors de la construction du projet. Il serait judicieux de rajouter un `attr_accessible` sur chaque model de l'application.