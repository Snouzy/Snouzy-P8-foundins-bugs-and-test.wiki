## Fonctionnement détaillé de l'application
Cette application est une application web de todo-list, _"liste de tâches" en français_, simple et efficace, directement utilisable dans le navigateur sans devoir même s'y enregistrer.
Ses fonctions principales sont : [l'ajout](https://github.com/Snouzy/Snouzy-P8-foundins-bugs-and-test/wiki/Rapport-fonctionnel/_edit#ajouter-un-todo-), [la modification](https://github.com/Snouzy/Snouzy-P8-foundins-bugs-and-test/wiki/Rapport-fonctionnel/_edit#modifier-un-todo-) et [la suppression](https://github.com/Snouzy/Snouzy-P8-foundins-bugs-and-test/wiki/Rapport-fonctionnel/_edit#supprimer-un-todo-) d'un "todo". Il y aura aussi la possibilité de [mettre de l'ordre dans sa liste de todos](https://github.com/Snouzy/Snouzy-P8-foundins-bugs-and-test/wiki/Rapport-fonctionnel/_edit#nettoyer-la-liste-des-todos-) ou encore de [filtrer les todos selon leur statut](https://github.com/Snouzy/Snouzy-P8-foundins-bugs-and-test/wiki/Rapport-fonctionnel/_edit#filtrer-les-todos-selon-leur-statut-).
A noter que l'application retient nos todos, à condition que l'on y accède par le même navigateur que celui avec lequel nous avons quitté l'application.

Voyons donc, fonctionnalité par fonctionnalité, l'ensemble de l'application : 
<p>&nbsp;</p>

### Ajouter un "todo" :

Afin d'ajouter un titre, il suffit de cliquer sur le champ autour de l'image et d'y saisir son todo. Une fois le todo écrit, il faut appuyer sur la touche <kbd>Enter</kbd> ou de cliquer ailleurs pour le valider et l'insérer dans la liste :

![ajouter_un_todo](https://user-images.githubusercontent.com/32961176/72297318-fd6e2780-365b-11ea-9912-17123f376315.gif)


<p>&nbsp;</p>

### Modifier un "todo" :
En double cliquant sur un todo ou sur son champ, il est possible de modifier l'intitulé du todo en question. Afin de valider les modifications, appuyez sur la touche <kbd>Enter</kbd> ou ailleurs sur la page :

![2020-01-13_23-03-58](https://user-images.githubusercontent.com/32961176/72297061-57bab880-365b-11ea-8a97-36cc6d5f3fba.gif)

<p>&nbsp;</p>

Il est bien sûr possible d'ajouter plusieurs todos et de les modifier indépendamment :


![ajouts_et_modifications](https://user-images.githubusercontent.com/32961176/72298031-7cb02b00-365d-11ea-8f07-a9772a5663dc.gif)

<p>&nbsp;</p>

### Marquer un/des todo(s) comme terminé(s) :
Pour marquer **tous** vos todos comme "completed", appuyez simplement sur le symbole ![symbol_all_termine](https://user-images.githubusercontent.com/32961176/72298743-4a9fc880-365f-11ea-99eb-0adb4a9d964f.png). Si vous re-cliquez dessus, cela les remettra dans leurs états "non-terminés" c'est à dire "active".

Pour marquer **un seul** todo comme "completed", cliquez sur le cercle à sa gauche. En re-cliquant dessus, vous pouvez remettre son statut à "active"


![terminer_un_todo](https://user-images.githubusercontent.com/32961176/72298655-fb599800-365e-11ea-9325-c9f9c24eec12.gif)


<p>&nbsp;</p>

### Supprimer un todo :
Afin de supprimer un todo, une croix apparaît à droite lors du survol de celui-ci ![symbol_delete](https://user-images.githubusercontent.com/32961176/72299326-c6e6db80-3660-11ea-872e-6782ba98568d.png) cliquez simplement dessus. Le todo n'est alors plus récupérable :

![supprimer_un_todo](https://user-images.githubusercontent.com/32961176/72299259-956e1000-3660-11ea-803f-e506cd50cdc9.gif)

<p>&nbsp;</p>

### Nettoyer la liste des todos :
Il est possible de faire de l'ordre dans ses todos en ne supprimant **_que ceux qui sont marqués comme "terminés"_** en cliquant sur `Clear completed` en bas à droite :

![nettoyer_ses_todos](https://user-images.githubusercontent.com/32961176/72300467-2bf00080-3664-11ea-9ac6-817fa49a50d6.gif)


<p>&nbsp;</p>

### Filtrer les todos selon leur statut :
**Active** : affiche les todos à terminer.

**Completed** : affiche les todos terminés, rayés.

**All** : affiche tous les todos, peu importe leur statut.

![filtrer_les_todos](https://user-images.githubusercontent.com/32961176/72299921-92741f00-3662-11ea-9bde-235af6d1833b.gif)


<p>&nbsp;</p>

