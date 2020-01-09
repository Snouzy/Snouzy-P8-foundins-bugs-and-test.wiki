# Bugs
* Dès la première ouverture du projet, on remarque une erreur dans la console :

![learn-json-error](https://user-images.githubusercontent.com/32961176/72060004-690a6a80-32d3-11ea-9d1f-55d0fec32a6b.PNG)

Après des recherches, le fichier learn.json n'est tout simplement pas présent dans l'application. Nous pouvons donc tout simplement **supprimer** la ligne qui inclut ce fichier, dans le fichier "base.js": 
```js
getFile('learn.json', Learn);
```