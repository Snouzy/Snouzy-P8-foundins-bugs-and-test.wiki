# Bugs

* Correction d'une erreur dans la console affichée dès la première ouverture du projet :

![learn-json-error](https://user-images.githubusercontent.com/32961176/72060004-690a6a80-32d3-11ea-9d1f-55d0fec32a6b.PNG)

Après des recherches, le fichier learn.json n'est tout simplement pas présent dans l'application. Nous pouvons donc tout simplement **supprimer** la ligne qui inclut ce fichier, dans le fichier "base.js": 
```js
getFile('learn.json', Learn);
```
**A NOTER :** Cette ligne se trouve à la ligne 248 dans `./node-modules/todomvc-common/base.js`. Les node-modules étant dans `.gitignore`, lors de l'exécution du `npm install` sur votre machine, vous aurez l'erreur.


* Correction d'une erreur de syntaxe : lors de l'ajout d'un item à la todolist, une erreur apparaissait dans la console : 

![self-addItem-is-not-a-function](https://user-images.githubusercontent.com/32961176/72088950-74798800-330b-11ea-8588-c1b705aaee5d.PNG)
L'application ne reconnaissait pas la fonction. Je me suis dit que sois elle n'existe pas, soit elle est mal ortographiée. En recherchant dans le code, dans le fichier Controller.js, il se trouve que [la méthode "addItem" possédait 3 "d"](https://github.com/Snouzy/Snouzy-P8-foundins-bugs-and-test/commit/e7d83d1ee805f45bb4f04c19d2a125de6f3c1b70).


* Correction d'un bug qui ne rendait pas possible le clique sur la flèche afin de séléctionner toutes les tâches d'un seul coup : [ajout d'un id à l'`input`](https://github.com/Snouzy/Snouzy-P8-foundins-bugs-and-test/commit/9e2b717619cf0469ae14f70a5817d6eb38a0c8cd) checkbox afin de se comporter normalement.



* Correction d'un bug où il n'était pas impossible que l'ID d'un todo soit le même pour un nouveau item créer. En effet, il n'y avait aucune sécurité préalable à ce comportement. [(Vérification que l'ID donné pour le nouvel item ne soit pas le même que pour un autre dans la todo-list). ](https://github.com/Snouzy/Snouzy-P8-foundins-bugs-and-test/commit/1fd487708d7f1bbf999f33fb52479a76c97be788)



