You can launch `gulp docs`, which will generate the whole documentation *via* both SassDoc and Hologram.

# Building SassDoc

```sh
$ npm install
$ node_modules/sassdoc/bin/sassdoc sass/ --dest docs/SassDoc/ --verbose --config configs/.sassdocrc
```

*Note*: `a11y.css` has its own SassDoc theme: [sassdoc-theme-alix](https://github.com/ffoodd/sassdoc-theme-alix).

# Build Hologram

This one is easy. Using command line, just `cd` to `a11y.css` then run `hologram -c configs/hologram_config.yml`.
Et voilà !

To learn more about Hologram, take a look at [their GitHub repository](https://github.com/trulia/hologram).