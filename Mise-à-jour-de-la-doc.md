C’est simple !

```shell
// Récupération des dépendances
bundle install
npm install
// Génération de la doc en local
npm run gulp docs
// Génération de la doc et déploiement
npm run docs
```

Cela va générer la documentation *via* [SassDoc](http://sassdoc.com) et [Hologram](https://github.com/trulia/hologram), puis la déployer sur GitHub Pages.

*Note*: `a11y.css` a son propre thème SassDoc : [sassdoc-theme-alix](https://github.com/ffoodd/sassdoc-theme-alix).
