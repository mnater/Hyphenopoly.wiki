# Special use cases and how-to's

## Hyphenate depending on media queries
In CSS hyphenation can be restricted to special media-queries. If hyphenation on a website must be dependent of e.g. the width of the window and only active on small screens, you'd do somethink like this:
````css
@media (max-width: 600px) {
    .hyphenate {
        hyphens: auto;
        -ms-hyphens: auto;
        -moz-hyphens: auto;
        -webkit-hyphens: auto;
       }
}
@media (min-width: 601px) {
    .hyphenate {
        hyphens: none;
        -ms-hyphens: none;
        -moz-hyphens: none;
        -webkit-hyphens: none;
       }
}
````
To polyfill hyphenation for browsers that don't support hyphenation (or don't support the required language) we'll have to tell Hyphenopoly to behave the same.

The standard way to enable Hyphenopoly would just hyphenate, regardless of the screen-width. Well have to tell the browser to run Hyphenopoly_Loader.js only for small screens and react to changes of the screen width (e.g. when rotating a mobile device). Therefor, instead of including Hyphenopoly the standard way
````html
<script>
var startTime;
var Hyphenopoly = {
    require: {
        "en-us": "FORCEHYPHENOPOLY"
    },
    paths: {
        maindir: "../",
        patterndir: "../patterns/"
    }
};
</script>
<script src="../Hyphenopoly_Loader.js"></script>
````

 we'll define a `selectiveLoad` IIFE:

````html
<script>
(function selectiveLoad() {
    let H9YLisLoaded = false;
    function handleSize(mql) {
        if (mql.matches) { //i.e. if width <= 600px
            if (H9YLisLoaded) {
               window.Hyphenopoly.events.dispatch(
                    "contentLoaded",
                    {"msg": ["contentLoaded"]}
                );
            } else {
                // Hyphenopoly isn't loaded yet, so load the Loader
                // with the following settings:
                window.Hyphenopoly = {
                    require: {
                        "en-us": "supercalifragilisticexpialidocious"
                    },
                    paths: {
                        maindir: "../",
                        patterndir: "../patterns/"
                    },
                    setup: {
                        selectors: {
                            ".hyphenate": {}
                        }
                    }
                };
                const loaderScript = document.createElement("script");
                loaderScript.src = "../Hyphenopoly_Loader.js";
                document.head.appendChild(loaderScript);
                H9YLisLoaded = true;
            }
        } else { //i.e. if width > 600px
            if (H9YLisLoaded) {
                //remove hyphenation previously applied by Hyphenopoly
                window.Hyphenopoly.unhyphenate();
            }
        }
    }
    // Create a Media-Query-List
    const mql = window.matchMedia("(max-width: 600px)");
    // Listen to changes
    mql.addListener(handleSize);
    // call handleSize on init
    handleSize(mql);
}());
</script>
````