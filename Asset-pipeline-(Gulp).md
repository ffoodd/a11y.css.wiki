```
bundle install
npm install
```

If you’re brave enough, the `gulpfile.js` allows you to work with every brick of this project:

* Sass linting and compilation;
* CSS linting and optimization (for readability);
* Hologram and SassDoc generation.

I guess you will find your way out of this configuration file, but if not: ask me!

```
gulp
```

Each task can be run individually:

* `gulp sass`
* `gulp css`
* `gulp scss-lint`
* `gulp css-lint`
* `gulp sassdoc`
* `gulp hologram`

And of course you can watch for changes to automatically compile Sass and optimize the CSS output using `gulp watch` — which also lints scss and CSS files after compiling.
