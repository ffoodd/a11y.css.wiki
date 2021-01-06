`a11y.css` existe en français, anglais, chinois, russe, portugais, arabe, grec et espagnol : vous trouverez tous les fichiers dans le répertoire [css](https://github.com/ffoodd/a11y.css/tree/master/css). Si vous souhaitez contribuer en ajoutant une nouvelle langue, c’est très simple :

1. Ajoutez un fichier JSON de traduction dans le [dossier `locales`](https://github.com/ffoodd/a11y.css/blob/master/locales/) nommé selon votre langage (ex : `fr.json`) ;

2. Ajoutez une entrée à `locales: []` dans [`tasks/helpers/options.js`](https://github.com/ffoodd/a11y.css/blob/master/tasks/helpers/options.js#L11) nommé selon votre langage ;

3. Lancez `npm run gulp translate` pour pré-compiler le JSON vers un nouveau fichier SCSS (contenant les messages traduits dans une Sass _map_) ;

4. Copiez [`sass/a11y-en.scss`](https://github.com/ffoodd/a11y.css/blob/master/sass/a11y-en.scss), renommez-le en `a11y-<your-language>.scss` et modifiez le premier import pour obtenir `@import 'locales/<your-language>';`;

5. Réitérez l'étape 4 avec:
  * `a11y-<your-language>_error.scss`;
  * `a11y-<your-language>_warning.scss`;
  * `a11y-<your-language>_obsolete.scss`;

6. Puis lancez `npm run gulp` afin de générer les nouveaux fichiers CSS.

Le différentiel de votre PR devrait:
* ajouter `/locales/<your-language>.json`;
* ajouter `/sass/locales/_<your-language>.scss`;
* modifier `/tasks/helpers/options.js`;
* ajouter 4 fichiers SCSS dans `/sass/`;
* ajouter 4 fichiers CSS dans `/CSS/`.


Et voilà !