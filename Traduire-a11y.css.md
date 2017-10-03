`a11y.css` existe en français, en anglais, en chinois, en russe et en portugais : vous trouverez tous les fichiers dans le répertoire [css](https://github.com/ffoodd/a11y.css/tree/master/css). Si vous souhaitez contribuer en ajoutant une nouvelle langue, c’est très simple :

1. Ajoutez un fichier JSON de traduction dans le [dossier `locales`](https://github.com/ffoodd/a11y.css/blob/master/locales/) nommé selon votre langage (ex : `fr.json`). Ces traductions seront passées à la couche Sass via [Sassport](https://github.com/davidkpiano/sassport).

2. Copiez [`sass/a11y-en.scss`](https://github.com/ffoodd/a11y.css/blob/master/sass/a11y-en.scss), rennommez-le en `a11y-<your-language>.scss` et modifiez la valeur passée à la fonction `require(..)` ;

3. Lancez `gulp sass` pour générer le nouveau fichier CSS.

Et voilà !