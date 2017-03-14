You can use `a11y.css` in multiple ways.

## Chrome extension

Thanks to @ireade, there's [a Chrome Extension available in the Chrome WebStore](https://chrome.google.com/webstore/detail/alix-for-chrome/aepmadgjacfjcneccddiccnkbpimobge).

*Note*: this extension may not call the latest a11y.css's version since it encapsulates it. 

## Bookmarklet

You can easily use the latest version of this stylesheet by adding this *bookmarklet* to your bookmarks:

```
javascript:(function(){a11ycss=document.createElement('LINK');a11ycss.href='https://rawgit.com/ffoodd/a11y.css/master/css/a11y-en.css';a11ycss.rel='stylesheet';a11ycss.media='all';document.body.appendChild(a11ycss);})();
```

You can also generate your own bookmarklet (choosing language and minimum level) on [the dedicated page](http://ffoodd.github.io/a11y.css/) then directly drag it to your bookmarks. Isn’t it handy?

### A note on CSP

[CSP](https://www.w3.org/TR/CSP/) are awesome, but may prevent bookmarklets usage.
Let’s be honest, in theory *you should not update your CSP directives to allow bookmarklets*.

However it appears that some browsers have bugs when implementing CSP, preventing us from simply use bookmarklets.
Here are two directives you need to add, while waiting for browsers to fix their bugs:

* `script-src 'unsafe-inline'`
* `style-src https://rawgit.com/`

And you should be good! If you want to know more about bugs I mentionned
(and discover great resources to help you with CSP usage) I suggest you read
issue [#201](https://github.com/ffoodd/a11y.css/issues/201) opened and documented by the awesome [Nicolas Hoffmann](https://twitter.com/Nico3333fr).

## CSS file

You will find static CSS files in the `/css` folder.
CSS files are available in French and English, and leveled or full.
You can simply download it and add it to your usual stack, just like any CSS.

## npm

```
npm install a11y.css
```

##  Bower

```
bower install a11y.css
```