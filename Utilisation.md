Il est possible de se servir dʼ`a11y.css` de diverses manières.

## Extension Chrome

Grâce à @ireade, il existe [une extension Chrome disponible sur le WebStore](https://chrome.google.com/webstore/detail/alix-for-chrome/aepmadgjacfjcneccddiccnkbpimobge).

*Note* : cette extension peut ne pas charger la dernière version d'a11y.css, car elle l'encapsule pour son propre usage. 

## _Bookmarklet_

Vous pouvez utiliser facilement la dernière version à jour en ajoutant ce *bookmarklet* à vos favoris&nbsp;:

```
javascript:(function(){a11ycss=document.createElement('LINK');a11ycss.href='https://rawgit.com/ffoodd/a11y.css/master/a11y.css';a11ycss.rel='stylesheet';a11ycss.media='all';document.body.appendChild(a11ycss);})();
```

Vous pouvez également l’ajouter en allant sur [la page dédiée](http://ffoodd.github.io/a11y.css/) et en glissant le bouton rouge intitulé « a11y.css » vers votre barre de favoris.

Pratique, n’est-ce pas ?

### Le cas des CSP

Les [CSP](https://www.w3.org/TR/CSP/) sont super chouettes, mais peuvent poser des problèmes si vous souhaitez utiliser le *bookmarklet*. Soyons honnêtes, en théorie *vous ne devriez pas modifier vos CSP pour que le bookmarklet fonctionne*.

Il existe cependant quelques *bugs* — sur divers navigateurs — qui nous en empêchent.
Voici donc les directives à ajouter, en attendant que les navigateurs traitent leurs _bugs_ respectifs :

* `script-src 'unsafe-inline'`
* `style-src https://rawgit.com/`

Et ça devrait aller ! Si vous souhaitez en apprendre plus sur les divers _bugs_ mentionnés (et découvrir de super ressources pour implémenter vos CSP) je vous conseille la lecture de l’issue [#201](https://github.com/ffoodd/a11y.css/issues/201) ouverte et documentée par l’inénarrable [Nicolas Hoffmann](https://twitter.com/Nico3333fr).

## Fichier CSS

Vous trouverez les fichiers CSS statiques dans le dossier `/css`.
Ces fichiers sont disponibles en Français et en Anglais, en version complète ou nivelée.
Vous pouvez simplement les récupérer et les ajouter à vos outils de développements statiques, comme n’importe quel fichier CSS.

## npm

```
npm install a11y.css
```

## Bower

```
bower install a11y.css
```
