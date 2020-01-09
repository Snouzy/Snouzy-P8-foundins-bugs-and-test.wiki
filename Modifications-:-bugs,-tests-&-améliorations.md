# Bugs
* Correction d'une erreur dans la console affichée dès la première ouverture du projet :

![learn-json-error](https://user-images.githubusercontent.com/32961176/72060004-690a6a80-32d3-11ea-9d1f-55d0fec32a6b.PNG)

Après des recherches, le fichier learn.json n'est tout simplement pas présent dans l'application. Nous pouvons donc tout simplement **supprimer** la ligne qui inclut ce fichier, dans le fichier "base.js": 
```js
getFile('learn.json', Learn);
```

* Correction d'un bug qui ne rendait pas possible le clique sur la flèche afin de séléctionner toutes les tâches d'un seul coup : [ajout d'un id à l'`input`](https://github.com/Snouzy/Snouzy-P8-foundins-bugs-and-test/commit/9e2b717619cf0469ae14f70a5817d6eb38a0c8cd) checkbox afin de se comporter normalement.