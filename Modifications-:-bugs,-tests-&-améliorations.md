# Bugs
## 5 bugs ont été trouvés dans l'application initiale : 

**1. Correction d'une erreur 404 not found pour le fichier** `learn.json` **:**

![learnJSON-not-found](https://user-images.githubusercontent.com/32961176/72091891-82caa280-3311-11ea-8c5c-875aa4d81437.png)

Après des recherches, le fichier learn.json n'est tout simplement pas présent dans l'application. Nous pouvons donc tout simplement **supprimer** la ligne qui l'appel, dans le fichier `base.js`: `getFile('learn.json', Learn);`

**A NOTER :** Cette ligne se trouve à la ligne 248 dans `./node-modules/todomvc-common/base.js`. Les node-modules étant dans `.gitignore`, lors de l'exécution du `npm install` sur votre machine, vous aurez l'erreur.


**2. Correction d'une erreur 404 not found pour une favicon :** par défaut, tous les navigateurs cherchent une favicon. [Je l'ai donc ajoutée](https://github.com/Snouzy/Snouzy-P8-foundins-bugs-and-test/commit/f37b3bb4c83b4d233d8eccc6a62a5915c3900ad5).

![favicon-not-found](https://user-images.githubusercontent.com/32961176/72091359-4480b380-3310-11ea-93e1-5789775be4cb.png)



**3. Correction d'une erreur de syntaxe : lors de l'ajout d'un item à la todolist, une erreur apparaissait dans la console :**

![self-addItem-is-not-a-function](https://user-images.githubusercontent.com/32961176/72088950-74798800-330b-11ea-8588-c1b705aaee5d.PNG)
L'application ne reconnaissait pas la fonction. En recherchant dans le code, dans le fichier `Controller.js`, il se trouve que [la méthode "addItem" possédait 3 "d"](https://github.com/Snouzy/Snouzy-P8-foundins-bugs-and-test/commit/e7d83d1ee805f45bb4f04c19d2a125de6f3c1b70).


**4. Correction d'un bug qui ne rendait pas possible le clique sur la flèche afin de séléctionner toutes les tâches d'un seul coup :**
[ajout d'un id à l'`input`](https://github.com/Snouzy/Snouzy-P8-foundins-bugs-and-test/commit/9e2b717619cf0469ae14f70a5817d6eb38a0c8cd) checkbox afin de se comporter normalement.



**5. Correction d'un bug où il n'était pas impossible que l'ID d'un todo soit le même pour un nouveau item créer.** En effet, il n'y avait aucune sécurité préalable à ce comportement. [(Vérification que l'ID donné pour le nouvel item ne soit pas le même que pour un autre dans la todo-list). ](https://github.com/Snouzy/Snouzy-P8-foundins-bugs-and-test/commit/1fd487708d7f1bbf999f33fb52479a76c97be788)




# Tests
## Les tests unitaires : 

lorem ipsum

lorem ipsum

lorem ipsum

## Les tests de performance : 

lorem ipsum

lorem ipsum

lorem ipsum

# Optimisations
## XX optimisations ont été réalisées : 
lorem ipsum

lorem ipsum

lorem ipsum