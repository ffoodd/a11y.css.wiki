# Assets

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

# Documentation

You can launch `gulp docs`, which will generate the whole documentation *via* both SassDoc and Hologram.

## Building SassDoc

```sh
$ npm install
$ node_modules/sassdoc/bin/sassdoc sass/ --dest docs/SassDoc/ --verbose --config configs/.sassdocrc
```

*Note*: `a11y.css` has its own SassDoc theme: [sassdoc-theme-alix](https://github.com/ffoodd/sassdoc-theme-alix).

### Build Hologram

This one is easy. Using command line, just `cd` to `a11y.css` then run `hologram -c configs/hologram_config.yml`.
Et voilà !

To learn more about Hologram, take a look at [their GitHub repository](https://github.com/trulia/hologram).