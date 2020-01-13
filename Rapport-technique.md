## Introduction
L'application est réalisée en suivant l'architecture MVC («modèle vue contrôleur ») afin de séparer le code en modules, et plus précisément de séparer l’accès aux données (ici, le localStorage), la vue, affichée à l’utilisateur, et la logique de l'application.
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

## Descriptif des fichiers contenus dans `js/`:

