`hyphenator.module.js` in its current state isn't compatible with [browserify.js](http://browserify.org). With some small changes (switching from `fs` to `http`, as explained below) one can browserify `hyphenator.module.js`.

Allthough browserifying `hyphenator.module.js` maybe tempting I wouldn't recommand it, since `Hyphenopoly_Loader.js` and `Hyphenopoly.js` are explicitly aligned with the special requirements in a browser environment. It is nevertheless possible and may be usefull in some cases.

1. In `hyphenopoly.module.js` change `const fs = require("fs");` to `const http = require("http");` (somewhere at the top).
2. In `hyphenopoly.module.js` change the `readFile`-function to use `http` (somewhere around lines 60-94). The new function is already there – just uncomment it…
3. [install browserify](https://github.com/browserify/browserify#install)
4. Run `browserify example.js -o exmplbrowser.js`. This will create a new file called `exmplbrowser.js` containing `hyphenopoly.module.js` and lots of shimming code.
5. Include this file in your webpage `<script src="exmplbrowser.js"></script>`