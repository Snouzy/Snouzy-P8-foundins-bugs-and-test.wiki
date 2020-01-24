
# Bugs
## 5 bugs ont été trouvés dans l'application initiale : 

### 1. Correction d'une erreur 404 not found pour le fichier **`learn.json`**:

![learnJSON-not-found](https://user-images.githubusercontent.com/32961176/72091891-82caa280-3311-11ea-8c5c-875aa4d81437.png)

Après des recherches, le fichier learn.json n'est tout simplement pas présent dans l'application. Nous pouvons donc tout simplement **supprimer** la ligne qui l'appel, dans le fichier `base.js`: `getFile('learn.json', Learn);`

**A NOTER :** Cette ligne se trouve à la ligne 248 dans `./node-modules/todomvc-common/base.js`. Les node-modules étant dans `.gitignore`, lors de l'exécution du `npm install` sur votre machine, vous aurez l'erreur.

<p>&nbsp;</p>

### 2. Correction d'une erreur 404 not found pour une favicon : 

par défaut, tous les navigateurs cherchent une favicon. [Je l'ai donc ajoutée](https://github.com/Snouzy/Snouzy-P8-foundins-bugs-and-test/commit/f37b3bb4c83b4d233d8eccc6a62a5915c3900ad5).

![favicon-not-found](https://user-images.githubusercontent.com/32961176/72091359-4480b380-3310-11ea-93e1-5789775be4cb.png)

<p>&nbsp;</p>

### 3. Correction d'une erreur de syntaxe : lors de l'ajout d'un item à la todolist, une erreur apparaissait dans la console : ###

![self-addItem-is-not-a-function](https://user-images.githubusercontent.com/32961176/72088950-74798800-330b-11ea-8588-c1b705aaee5d.PNG)
L'application ne reconnaissait pas la fonction. En recherchant dans le code, dans le fichier `Controller.js`, il se trouve que [la méthode "addItem" possédait 3 "d"](https://github.com/Snouzy/Snouzy-P8-foundins-bugs-and-test/commit/e7d83d1ee805f45bb4f04c19d2a125de6f3c1b70).

<p>&nbsp;</p>

### 4. Correction d'un bug qui ne rendait pas possible le clique sur la flèche afin de séléctionner toutes les tâches d'un seul coup : ###
[ajout d'un id à l'`input`](https://github.com/Snouzy/Snouzy-P8-foundins-bugs-and-test/commit/9e2b717619cf0469ae14f70a5817d6eb38a0c8cd) checkbox afin de se comporter normalement.

<p>&nbsp;</p>

### 5. Correction d'un bug où il n'était pas impossible que l'ID d'un todo soit le même pour un nouveau item créer. ###

En effet, il n'y avait aucune sécurité préalable à ce comportement. [(Vérification que l'ID donné pour le nouvel item ne soit pas le même que pour un autre dans la todo-list). ](https://github.com/Snouzy/Snouzy-P8-foundins-bugs-and-test/commit/1fd487708d7f1bbf999f33fb52479a76c97be788)

<p>&nbsp;</p>


# Les tests unitaires :
## Ajout de 10 tests unitaires 

Tous, dans le fichier `test/ControllerSpec.js`, aux lignes :
* #67 : le test vérifie que les todos sont bien affichés.
* #97 : le test vérifie que les todos "actives" s'affichent bien.
* #109 : le test vérifie que les todos "completed" s'affichent bien. 
* #163 : le test vérifie que l'onglet "All" est sélectionner lorsque l'utilisateur arrive sur la page.
* #176 : le test vérifie que l'onglet "Active" est sélectionner lorsque l'utilisateur clique dessus.
* #189 _(ajout personnel)_ : le test vérifie que l'onglet "Completed" est sélectionner lorsque l'utilisateur clique dessus.
* #205 : le test vérifie que le bouton "toggleAll" fonctionne et sélectionne toutes les todos.
* #230 : le test vérifie que l'app met à jour la "vue".
* #255 : le test vérifie que le todo est bien ajouté à la liste.
* #307 : le test vérifie que le todo est bien supprimé de la liste.
<p>&nbsp;</p>


# Optimisations
## 4 optimisations ont été réalisées : 
* ### Boucles `for` : mise en cache de la longueur des todos (`todos.length`)
Les tests ont été réalisés, et les résultats interprétés grâce au code suivant : 
```js
//creation du tableau à 1000 éléments
const arrayOf1000 = [];
for(var i = 0; i < 1000; i++) {
  arrayOf1000.push(i);
}

// mise en cache de la longueur du tableau
const length = arrayOf1000.length;

//exécution de la boucle SANS mise en cache
console.time("Boucle #1");
for (var i = 0; i < arrayOf1000.length; i++) {
  console.log(arrayOf1000[i]);
}
console.timeEnd("Boucle #1");

// exécution de la boucle AVEC mise en cache
console.time("Fonction #2");
for (var i = 0; i < length; i++) {
  console.log(arrayOf1000[i]);
}
console.timeEnd("Boucle #2");
```

Bien que **certains** navigateurs récents fassent automatiquement la manœuvre, j'ai jugé pertinent de le faire manuellement dû aux gains obtenus après 10 tests réalisés :

|                     |   Boucle 1  |   Boucle 2  | Différence | Gains   |
|:-------------------:|:-----------:|:-----------:|:----------:|--------|
| **Total**| 1826,073 ms | 1520,175 ms | 305,898ms  | ≈ +17% |


<p>&nbsp;</p>

* ### Supression de 2 boucles `while` dans `controller.js`
Les boucles avaient pour but de retirer les espaces, s'il y en avait, au début, et à la fin du titre du todo.
J'ai donc remplacé ces deux boucles par une fonction qui fait la même chose : la fonction `trim()`
[Voir les modifications](https://github.com/Snouzy/Snouzy-P8-foundins-bugs-and-test/commit/3020285c24a45a9a52e09694759c15ce589ea498)


<p>&nbsp;</p>

* ### Supression du `console.log()` dans la méthode `removeItem`du fichier `controller.js` 
La boucle ne servait qu'à console.log() le todo avec son ID. [Voir la modification](https://github.com/Snouzy/Snouzy-P8-foundins-bugs-and-test/commit/297ac99d5a195d81fe101279693092e53cfae8a1)

<p>&nbsp;</p>

* ### Modification du favicon : `.png` a été remplacé au profit du `.ico` dans le fichier `index.html`
Dans une logique de SEO, ajouter l'extension `.ico` fait gagner des points et donc aide notre application à se positionner dans une meilleure position par rapport à ceux qui ont un `.png`. [Voir la modification](https://github.com/Snouzy/Snouzy-P8-foundins-bugs-and-test/commit/61ce090d6ac535204b3f6ebd7bee1b74e78245c5)