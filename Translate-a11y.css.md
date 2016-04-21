`a11y.css` currently exists in both English and French: you'll find both files in the [css](https://github.com/ffoodd/a11y.css/tree/master/css) folder. If you want to contribute and add a new language, it is very easy to do:

1. Add a JSON translation file in [`locales` folder](https://github.com/ffoodd/a11y.css/blob/master/locales/) named after your language (e.g. `fr.json`).
2. Copy [`sass/a11y-en.scss`](https://github.com/ffoodd/a11y.css/blob/master/sass/a11y-en.scss), rename it `_a11y-<your-language>.scss` and change the value passed to the `require(..)` function;
3. Run `gulp sass` to generate the new CSS file.

Done!
