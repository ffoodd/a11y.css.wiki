Easy!

```sh
# Install dependencies
bundle install
npm install
# Generate documentation locally
npm run gulp docs
# Generate and deploy documentation
npm run docs

```

It will generate the whole documentation *via* both [SassDoc](http://sassdoc.com) and [Hologram](https://github.com/trulia/hologram), then deploy it on GitHub Pages.

*Note*: `a11y.css` has its own SassDoc theme: [sassdoc-theme-alix](https://github.com/ffoodd/sassdoc-theme-alix).
