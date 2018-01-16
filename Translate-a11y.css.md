`a11y.css` currently exists in English, French, Chinese, Russian and Portuguese: you'll find both files in the [css](https://github.com/ffoodd/a11y.css/tree/master/css) folder. That being said, translating `a11y.css` in another language is quite easy to do.

1. Add a JSON translation file in [`locales` folder](https://github.com/ffoodd/a11y.css/blob/master/locales/) named after your language (e.g. `fr.json`);

2. Add an entry to `locales: []` in [`tasks/helpers/options.js`](https://github.com/ffoodd/a11y.css/blob/master/tasks/helpers/options.js#L11) using your language's code;

3. Run `gulp translate` to precompile JSON file to a new SCSS file (containing translated messages as a Sass map);

4. Copy [`sass/a11y-en.scss`](https://github.com/ffoodd/a11y.css/blob/master/sass/a11y-en.scss), rename it `a11y-<your-language>.scss` and change the first import statement to `@import 'locales/<your-language>';`;

5. Finally run `gulp sass` to generate the new CSS file.

Done!


