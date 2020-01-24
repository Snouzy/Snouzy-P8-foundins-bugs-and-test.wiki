## Introduction
L'application est réalisée en suivant l'architecture MVC («modèle vue contrôleur ») afin de séparer le code en modules, et plus précisément de séparer l’accès aux données (ici, le localStorage), la vue (affichée à l’utilisateur) et la logique de l'application.
## Arborescence
```js
|
│ index.html // fichier lu par le navigateur
│
├─── js // contient le cœur de l'application
│       app.js
│       controller.js
│       helpers.js
│       model.js
│       store.js
│       template.js
│       view.js
│
├─── node_modules // contient diverses librairies & frameworks
│
└─── test // contient les tests unitaires, utilisés par le framework Jasmine
        ControllerSpec.js
        SpecRunner.html
```

## Installation
1. `git clone https://github.com/Snouzy/Snouzy-P8-foundins-bugs-and-test.git` ou [télécharger le .zip](https://github.com/Snouzy/Snouzy-P8-foundins-bugs-and-test/archive/master.zip)

2. Dézippez le `*.zip` **si** vous l'avez télécharger et non cloner.
3. `npm install` à la racine du projet
4. Double cliquez sur `index.html`
## Demo

[https://todolist.snouzy.com/](https://todolist.snouzy.com/)
## Descriptif des fichiers contenus dans `js/`:

### app.js
Dans ce fichier est géré la mise à jour de la "vue", - quand on change l'état d'un todo ou lors du chargement de la page -

```js
function Todo(name){...} //initie l'application
```
```js
function setView(){...} //gère le chargement de la view en fonction de l'url
```

### controller.js
Met en relation les données issues de `model.js` et l'affichage de l'application : `view.js`.

* `setView`: Détermine la vue en fonction de l'état choisi
* `showAll`: Affiche tous les todos
* `showActive`: Affiche les todos qui ont pour caractéristique `{completed: false}`, donc les todos actifs.
* `showCompleted`: Inversement, avec `{completed: true}`
* `addItem`: Permet d'ajouter un todo, si celui-ci n'est pas vide
* `editItem`: Permet de modifier l'intitulé d'un todo
* `editItemSave`: Ré-enregistre le nouveau todo modifié
* `editItemCancel`: Annule la modification d'un todo modifié
* `removeItem`: Supprime un todo en 'matchant' son id
* `removeCompletedItems`: Supprime tous les todos qui ont `{completed: true}`, donc les todos terminés
* `toggleComplete`: Permet de cocher ou de décocher un todo
* `toggleAll`: Permet de cocher ou de décocher **tous** les todos
* `_updateCount`: Permet de compter le nombre de todos
* `_filter`: Filtre les todos selon leur statut (active, completed)
* `_updateFilterState`: Modifie l'url en fonction du filtre cliqué


### helpers.js
Fichier "d'aide", de simplification, de raccourci d'écriture et d'optimisation de l'application.

### model.js
Récupère et met à jour les informations dans la base, ici, le localStorage.

* `create`: Créer un todo
* `read`: Permet de récupérer un, ou pluseiurs todos
* `update`: Met à jour le todo
* `remove`: Permet de supprimer un todo du stockage
* `removeAll`: Permet de supprimer **tous** les todos du stockage
* `getCount`: Permet de compter tous les todos en fonction de leur statut


### store.js
Créer ou récupère la base de données (le localStorage)

* `find`: Permet de trouver un todo dans la base de données
* `findAll`: Permet de récupérer tous les todos de la base de données
* `save`: Sauvegarde un todo ou le met à jour
* `remove`: Permet de retirer un todo du stockage
* `drop`: Vide complètement toute la base, aucun moyen de la récupérer


### template.js
Défini un modèle HTML d'un todo.

* `show`: Permet de convertir l'html et y injecter les informations du todo en question
* `itemCounter`: Permet de gérer l'affichage du nombre de todos pour éviter les erreurs d'orthographe
* `clearCompletedButton`: Affiche ou n'affiche pas le bouton Clear completed en fonction des todos présents


### view.js
Gère l'affichage à la façon définie dans `template.js` en fonction des données récupérées depuis `controller.js` elles mêmes lues depuis `model.js` 

Comme c'est le fichier qui gère l'affichage,  c'est bien le code HTML de la page qui sera modifiée à travers les méthodes de ce fichier.

2 méthodes principales : 
* `View.prototype.render` : en fonction des paramètres envoyés, lance la fonction attribuée.
  *   `showEntries`  : permet d'afficher les todos.
  *   `removeItem`  : permet d'enlever un todo.
  *   `updateElementCount`  : met à jour le nombre de todos. ("X items left")
  *   `clearCompletedButton`  : toggle (switch) le bouton Clear completed.
  *   `contentBlockVisibility`  : toggle (switch) le "footer" de la todo-list (quand il y a des todos ou non)
  *   `toggleAll`  : Sélectionne tous les éléments.
  *   `setFilter`  : Permet de switch l'affichage des filtres.
  *   `clearNewTodo`  : Retire le texte du nouveau todo-list.
  *   `elementComplete`  : Permet de switch l'affichage d'un todo complété.
  *   `editItem`  : Permet de gérer l'affichage d'un todo en cours de modification.
  *   `editItemDone`  : Gère l'affichage d'un todo modifié terminé.

* `View.prototype.bind` : Attache des évènements addEventListener aux éléments pour effectuer la mise à jour de la vue