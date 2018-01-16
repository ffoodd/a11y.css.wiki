`a11y.css` existe en français, en anglais, en chinois, en russe et en portugais : vous trouverez tous les fichiers dans le répertoire [css](https://github.com/ffoodd/a11y.css/tree/master/css). Si vous souhaitez contribuer en ajoutant une nouvelle langue, c’est très simple :

1. Ajoutez un fichier JSON de traduction dans le [dossier `locales`](https://github.com/ffoodd/a11y.css/blob/master/locales/) nommé selon votre langage (ex : `fr.json`) ;

2. Ajoutez une entrée à `locales: []` dans [`tasks/helpers/options.js`](https://github.com/ffoodd/a11y.css/blob/master/tasks/helpers/options.js#L11) nommé selon votre langage ;

3. Lancez `gulp translate` pour pré-compiler le JSON vers un nouveau fichier SCSS (contenant les messages traduits dans une Sass map) ;

4. Copiez [`sass/a11y-en.scss`](https://github.com/ffoodd/a11y.css/blob/master/sass/a11y-en.scss), renommez-le en `a11y-<your-language>.scss` et modifiez le premier import pour obtenir `@import 'locales/<your-language>';`;

5. Lancez `gulp sass` pour générer le nouveau fichier CSS.

Et voilà !