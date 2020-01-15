Durant cet audit entre notre application et celle d'un [concurrent](http://todolistme.net/), et, afin d'illustrer mes propos, je m'appuierai sur des outils comme le [Chrome DevTools](https://developers.google.com/web/tools/chrome-devtools), l’outil de test de vitesse [GTMetrix](https://gtmetrix.com/) ou encore la start-up française qui analyse les performances des sites web, [Dareboost](https://www.dareboost.com/).

Pour cet audit, nous comparerons l'application **optimisée**, après changements donc, et non celle de départ.
Voici un graphique qui montre, d'après les DevTools, le temps de chargement des fichiers, avant (bleu) et après les changements effectués (rouge) :

![chart_download_request](https://user-images.githubusercontent.com/32961176/72467263-d853f300-37da-11ea-9a84-24637b29c6e6.png)

## Le duel
### Notre application sera mise face à  [TodoListMe](http://todolistme.net/) lors de cet audit.

* ### Le temps de chargement
A gauche, notre application. A droite, celle du concurrent.

![temps_de_chargement](https://user-images.githubusercontent.com/32961176/72473321-ba8c8b00-37e6-11ea-84a5-fd2f61d92a99.gif)

Notre page met 0.53s à charger comparé à 2.7s pour le concurrent. A quoi cela est dû ? 

* ### Les requêtes :

|          | Notre app | Todolistme |
|:--------:|:---------:|:----------:|
| **Total** |     12    |     102    |

Sur Todolistme, presque **la moitié** (44%) des requêtes, sont destinées à des images. Cela aurait pu être évité grâce à du CSS, des icônes [FontAwesome](https://fontawesome.com/), ou encore grâce à du sprite CSS (18 requêtes sur 49 auraient alors pu être économisées).

* ### Le poids des fichiers :

|          | Notre app | Todolistme |
|:--------:|:---------:|:----------:|
| Requêtes |    27ko   |   7,35Mo   |

Le poids de l'application Todolistme est, en parti, dû à une vidéo de publicité, tournant en arrière plan, qui prend, selon les pubs, entre 5 et 6Mo. Pour remédier à ce problème, le site aurait pu se tourner plutôt vers des pubs moins lourdes, peut-être simplement des textes, ou des images, moins lourdes.

Aussi, ce poids est aussi du aux *(trop)* nombreuses images présentes sur le site. Pour réduire ce poids, les images auraient pues être compressées avant d'être effectivement publiées sur site. 
J'ai fais le test avec l'image en forme de ✅ et le logiciel [Light Image Resizer](https://light-image-resizer.fr.uptodown.com/windows). Il s'avère bel et bien que les images n'ont pas été compressées avant leur publication sur le site.
Test validé par [GTMetrix](gtmetrix.com) qui annonce qu'une réduction totale de 18% est possible.

