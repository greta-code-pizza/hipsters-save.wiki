&nbsp;&nbsp;&nbsp;Les langages dynamiques tels python ou ruby permettent de générer au cours de l'exécution d'un programme (_runtime_) de nouvelles liaisons de noms à objets . Des noms peuvent être dynamiquement définis et liés à des objets, ou reliés à d'autres objets alors qu'ils avaient déjàété définis et liés.

​	Le monkey-patching consiste en la modification ou l'extension, à l'exécution, de l'espace nommage de librairies tierces. Le code source original de la librairie n'est pas affecté et donc préservé.

​	Un moyen de se souvenir du sens de cette locution est de l'interpréter presque littéralement. Faire du monkey-patching revient à patcher du code comme un singe. Les singes, pour ceux qui ont lu _le livre de la jungle_ veulent faire comme les hommes mais jamais aussi bien que l'homme parce que leurs imitations, aussi abouties soient-elles, conduisent, parce que mal maîtrisées,  à des catastrophes.

![](http://braindamaged.fr/wp-content/uploads/2016/01/le-livre-de-la-jungle-louie-et-kaa-en-affiche-une-631x250.jpg)



​	Après avoir exposé des généralités sur le langage Python nécessaires à la compréhension des techniques

de monkey-patching, nous verrons les différents cas de figure de monkey-patching en python.



## Généralités sur le langage Python ##

### Python, un langage dynamique ###

​	En Python, une définition de classe, tout comme  une définition de fonction est une instruction. Plus

précisement c'est une instructions composée, cf. [la référence du langage ](https://docs.python.org/3.6/reference/compound_stmts.html)

Il est ainsi possible de redéfinir ou de supprimer une fonction .

​	Tout aussi intéressant, ces définitions peuvent appartenir aux corps d'autres instructions composées, telle une instruction _for_, ou encore une instruction _if_.

```python
def foo():
    print("True")
    
def foo():
    print("False")
    
del foo # name foo is removed from the block's namesapce to which foo belonged 

cond = True

if cond:
    def foo():
        print("True")
else:
    def foo():
        print("False")
        
foo() 
# Output: prints the value of expression `str("True")`
```

​	Nous admettrons qu'il est possible, en première approximation,  de modifier l'espace de nommage d'une classe personnalisée (_custom class_). Une classe personnalisée est une classe définie en python, au contraire d'une classe native de l'interprétateur qui a été, avant d'être compilée, écrite en C, tout comme une librairie d'extension en C  pour python.

```python
class Foo:
    def bar(self):
    	print("bar")

Foo.baz = lambda self: print("bar") 

""""name baz refers from now on, in the namespace of the class Foo, to a function
object, (not a method), which was defined by means of a lambda expression, which created
an anonymous function and yieldied a function object.
""""

def Foo.baz # name baz is removed from the namespace of class Foo.
```

### Blocs de codes, espaces de noms et portée en python.

​	Si un programme python est constitué d'une suite d'instructions composées (cf. [la référence du langage](https://docs.python.org/3/reference/grammar.html)), un programme python peut-être également vu comme une suite de bloc de codes.

​	Nous admettrons qu'en python, en première approximation, relatif au cas particulier où le programme python est constitué d'un fichier source, en accord avec [la référence du langage](https://docs.python.org/3/reference/executionmodel.html#structure-of-a-program) qu'un bloc de code (_block_) est un module, le corps d'une fonction, et une définition de classe (remarquez qu'il a été dit une défintion de classe et non le corps d'une classe).

​	[La référence du langage](https://docs.python.org/3/reference/executionmodel.html#naming-and-binding) nous dit que les noms réfèrent à des objets et sont introduis dans l'espace de nommage au moyen d'opérations de liaisons de noms. Ces opérations sont des déclarations de paramètres formels de fonctions, des instructions d'import, des définitions de classes et de fonctions, des en-têtes de boucles [for](https://docs.python.org/3.6/reference/compound_stmts.html#for), ce qui suit le mot-clef `as`dans des instructions [with](https://docs.python.org/3.6/reference/compound_stmts.html#with) (ou des clauses `except` d'instructions [try](, des cibles d'instructions d'affectations qui sont des identificateurs, la forme `from ... import *` de l'instruction [import](https://docs.python.org/3.6/reference/simple_stmts.html#import)

​	une cible apparaissant dans une instruction [del](https://docs.python.org/3.6/reference/simple_stmts.html#del) est aussi considérée comme une liaison (bien qu'il s'agisse, dans ce cas de figure, d'une opération de déliaison).

​	Si une variable est déclarée dans un bloc, elle est une variable locale de ce bloc, à moins qu'elle soir déclarée [nonlocal](https://docs.python.org/3.6/reference/simple_stmts.html#nonlocal) ou [global](https://docs.python.org/3.6/reference/simple_stmts.html#global). Une variable globale est définie dans le bloc de plus haut niveau (_top-level bloc_), c'est aussi une variable locale de de même bloc.

​	Puis [la référence du langage](https://docs.python.org/3/reference/executionmodel.html#naming-and-binding)  expose la notion de portée d'un nom(_name resolution_). A chaque nom est associée une portée (_scope_). Une portée contient un ou plusieurs blocs, qui constituent généralement une arborescence de blocs. La portée d'une variable locale définie dans un bloc contient ce bloc. De plus, si la définition apparaît dans un bloc, la portée s'étend à tout bloc contenu dans le bloc définissant, à moins q'un bloc contenu introduise une nouvelle liaison pour ce nom. Quand un nom est utilisé dans un bloc de code, il est résolu dans le bloc de code le plus proche. On remonte ainsi de bloc englobant en bloc englobant jusqu'à ce que le nom soit rencontré.

​	Enfin, [la référence du langage](https://docs.python.org/3.6/reference/executionmodel.html#naming-and-binding)  précise la résolution de noms dans l'espace de noms de  plus haut niveau, c'est-à-dire l'espace de nom associé au bloc de plus haut niveau. Dans un premier temps les noms sont recherchés dans cet espace de nom, puis à défaut, dans l'espace de nom natif (l'espace de noms du module natif [builtins](https://docs.python.org/3.6/library/builtins.html#module-builtins)). Cet espace de noms natif est liée au nom `__builtins__`, ce nom étant une clef du dictionnaire qui implémente les couplesattributs-valeurs de l'objet module associé au module de plus haut niveau. Rappellons qu'à tout objet python  est associé un dictionnaire  `__dict__` dont les couples clés-valeurs sont respectivement les identificateurs des attributs de cet objet et les valeurs de ces attributs





### Les modules en python

​	En python, le concept de librairies est concrétisé au moyen des modules, qui sont, dans le cas le plus simple,  des fichiers contenant une suite d'instructions composées python. En réalité, un module peut-être

également un paquet, qui dans la plupart des cas, sera composé de plusieurs fichiers sources python constituant une arborescence d'un répertoire

​	Un paquet peut-être un [paquet régulier ou un paquet d'espace de noms](https://docs.python.org/3/reference/import.html).

​	Tous les paquets sont des modules mais tous les modules ne sont pas des paquets.

​	Nous considérerons, pour la suite de cet exposé, qu'un module n'est pas un paquet, mais un simple fichier régulier (ni un fichier zip, ni un répertoire, etc.)

​	Un module est importé au moyen d'une instruction `import`

L'import d'un module, au moyen de cette instruction, selon [la réference du langage](https://docs.python.org/3/reference/simple_stmts.html#the-import-statement), procède en deux étapes : 

1. Trouver le module, le charger, et l'initializer si nécessaire.
2. Définir un nom ou des noms dans l'espace local de la portée où apparaît l'instruction `import`

Dans sa [forme la plus simple](https://docs.python.org/3.6/reference/simple_stmts.html#the-import-statement) , l'instruction `import module` où _module_ est un identificateur, sous réserve que le module soit trouvé et considéré comme à charger; crée un objet module, et remplit son dictionnaire des noms déclarés et liés dans l'espace de noms du module.

## Monkey-patching ##



​	Le monkey-patching consiste, nous l'avons dit, la modification ou l'extension, à l'exécution, d'objets appartenant, à des librairies tierces, localisés en mémoire vive.



	### monkey-patching au niveau du module ###



​	en Python, il est possible, sans restrictions aucune, de supprimer, définir ou redéfinir des attributs d'un objet module.

​	En réalité cette règle souffre de quelques exceptions. Notamment pour quelques attributs dits [spéciaux](https://docs.python.org/3.6/library/stdtypes.html#object.__dict__), tel `__dict__`. En ce qui concerne cet attribut, il est en lecture seule, ou ne peut être réassigné qu'à un dictionnaire dans un souci de cohérence.

​	

Dans un fichier appelé module.py, nous pouvons ajouter ce qui suit :

```python
def print_variable(var):
    print(var)
```

Et dans un second fichier script.py ajoutons :

```python
import module

# name module is added to the namespace of module `script.py`
# name module refers to a module object 

var1 = 1

module.print_variable(var1)
# Output: prints the value of expression `str(1)`

def print_plus_one(var):
    print(var+1)
# name print_plus_one is added to the namespace of module `script.py`
# name print_plus_one refers to a function object

module.print_variable = print_plus_one
# name print_variable, which is defined in the imported module `module.py`
# refers, from now on to the function object referenced by print_plus_one name

module.print_variable(var1)
# Output: prints the value of expression `str(2)`
# works as expected ...
```

​	Si vous vous souvenez que Python importe les modules une seule fois, alors le patch peut prendre des formes très intéressantes. Vous pouvez créer un nouveau fichier, appelé module2.py et ajouter ce qui suit :

```python
import module


def another_print(var):
    module.print_variable(var+1)
```

Nous pouvons modifier le fichier `script.py` pour inclure ce nouveau module :

```python
import module
import module2

var1 = 1

module.print_variable(var1)
# 1

def print_plus_one(var):
    print(var+1)

module.print_variable = print_plus_one

module.print_variable(var1)
# 2
module2.another_print(var1)
# 3
```

## Conclusion ##



​	Pour plus de compréhension du sujet et de ses enjeux, plongez-vous dans la documentation et

expérimentez.



![](https://previews.123rf.com/images/kjekol/kjekol1503/kjekol150300021/38745790-dr%C3%B4le-d-affaires-dans-un-masque-de-plong%C3%A9e-et-tuba.jpg)

