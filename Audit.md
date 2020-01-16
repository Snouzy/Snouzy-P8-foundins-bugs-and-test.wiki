Durant cet audit entre notre application et celle d'un [concurrent](http://todolistme.net/), et, afin d'illustrer mes propos, je m'appuierai sur des outils comme le [Chrome DevTools](https://developers.google.com/web/tools/chrome-devtools), l’outil de test de vitesse [GTMetrix](https://gtmetrix.com/) ou encore la start-up française qui analyse les performances des sites web, [Dareboost](https://www.dareboost.com/).

Pour cet audit, nous comparerons notre application **optimisée**, après les divers changements effectués donc, et non celle d'origine.
Voici un graphique qui montre, d'après les DevTools, le temps de chargement des fichiers, avant (bleu) et après les changements effectués (rouge) :

![chart_download_request](https://user-images.githubusercontent.com/32961176/72467263-d853f300-37da-11ea-9a84-24637b29c6e6.png)

<p>&nbsp;</p>

## Le duel
### Notre application sera mise face à  [TodoListMe](http://todolistme.net/) lors de cet audit.

<p>&nbsp;</p>

* ### Le temps de chargement
A gauche, notre application. A droite, celle du concurrent.

![temps_de_chargement](https://user-images.githubusercontent.com/32961176/72473321-ba8c8b00-37e6-11ea-84a5-fd2f61d92a99.gif)

Notre page met 0.73s à charger comparé à 2.8s pour le concurrent. **A quoi cela est-il dû ?** : 

<p>&nbsp;</p>

### 1. Les requêtes

|          | Notre app | Todolistme |
|:--------:|:---------:|:----------:|
| **Total** |     12    |     102    |

Sur Todolistme, presque **la moitié** (44%) des requêtes, sont destinées à des images. Cela aurait pu être évité grâce à du CSS, des icônes [FontAwesome](https://fontawesome.com/), ou encore grâce à du sprite CSS (18 requêtes sur 49 auraient alors pu être économisées).

<p>&nbsp;</p>

### 2. Le poids des fichiers

|          | Notre app | Todolistme |
|:--------:|:---------:|:----------:|
| Requêtes |    27ko   |   7,35Mo   |

Le poids de l'application Todolistme est, en parti, dû à une vidéo de publicité, tournant en arrière plan, qui prend, selon les pubs, entre 5 et 6Mo. Aussi, l'application Todolistme fait appel à divers scripts externes comme 
Facebook, Twitter, Google Analytics, jQuery, jQueryUI... qui ont pour cause de réduire les performances.

Pour remédier à ce problème, le site aurait pu se tourner plutôt vers des pubs moins lourdes et ce concentrer sur ce qui leur sert vraiment dans la librairie jQuery afin d'en extraire le strict minimum.

Aussi, ce poids est aussi du aux *(trop)* nombreuses images présentes sur le site. Pour réduire ce poids, les images auraient pues être compressées avant d'être effectivement publiées sur site.
J'ai fais le test avec l'image en forme de ✅ et le logiciel [Light Image Resizer](https://light-image-resizer.fr.uptodown.com/windows). Il s'avère bel et bien que les images n'ont pas été compressées avant leur publication sur le site.

Test validé par [GTMetrix](gtmetrix.com) qui annonce qu'une réduction totale de plus de 25% est possible. _(moyenne calculée par rapport au nombre total d'images)_

Selon [HTTPArchive](https://www.httparchive.org/reports/page-weight), en décembre 2019, le poids moyen d'une page web était de 1,9Mo.

<p>&nbsp;</p>

* ### Axes d'améliorations
Bien que notre application soit plus rapide, elle est aussi moins complète et possède divers axes d'amélioration par rapport à l'application du concurrent, comme :
* créer des listes
* réorganiser ses todos avec le drag'n'drop
* dater chaque todos
* filtrer par ordre alphabétique
* ajouter une page d'aide
* pouvoir créer un compte
* synchroniser les todos entre le compte

<p>&nbsp;</p>

Que ce soit notre application, ou celle du concurrent, toutes deux pourraient bénéficier de modifications afin d'augmenter leurs performances, les rendre plus accessibles ou encore améliorer leurs référencement naturel. Ces modifications sont :
* minifier son code JS
* prendre en compte les attributs & balises correspondant à l’accessibilité : `<aria-hidden>`, ne pas mettre un `input` seul, etc.
* rendre l'application responsive, grâce à l'utilisation des medias queries
* avoir la possibilité d'exporter les todos
* ajouter un certficat SSL afin d'être en HTTPS

