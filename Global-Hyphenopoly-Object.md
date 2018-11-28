Before loading Hyphenopoly_Loader.js initial settings must be provided in a global `Hyphenopoly`-object. This is the only place in global space where Hyphenopoly.js puts data.

# Mandatory Fields
These fields in the `Hyphenopoly`-object must be defined.

## require
The `require` field must be an object of key-value-pairs, where the keys are language codes and the values are a long word (>=12 characters) in the required language.
````javascript
require: {
    "en-us": "supercalifragilisticexpialidocious",
    "de": "Silbentrennungsalgorithmus"
}
````
Hyphenopoly_Loader.js feature tests the browser for CSS-hyphenation support of the required languages using the long word.
If the feature test indicates that the browser doesn't support CSS-hyphenation for at least one language, all necessary ressources will be loaded and Hyphenopoly.js gets executed.

Use this to test support for every language used on the current page. If e.g. the language of the page is `lang="de-DE"` you must require `de-de` (case doesn't matter). For languages that aren't in the patterns directory a fallback must be defined (see below).

To force the usage of Hyphenopoly.js (e.g. for testing or if you prefer to use your own patterns) the special keyword `"FORCEHYPHENOPOLY"` can be used as value. Note: Disable CSS-hyphenation while using `"FORCEHYPHENOPOLY"`.

# Optional Fields
## paths
By default Hyphenopoly looks in `../patterns/` for .hpb-files and in `../` for other resources.

These pathes can be reconfigured:
The `paths` field must be an object with two key-value-pairs:
````javascript
paths: {
    patterndir: "../patterns/", //path to the pattern files
    maindir: "../" //path to the directory where the other ressources are stored
}
````

## fallbacks
(new in Version 2.4.0)

In some cases a fallback-language need to be defined:
  * patterns for a given language are not (yet) available but patterns of an other language can be used.
  * the language on the webpage has a region tag.

E.g. you'd like to use `en-gb` patterns for `en-au` and `de` for `de-DE`:

````javascript
const Hyphenopoly = {
    require: {
        "en-au": "FORCEHYPHENOPOLY", //or a long string
        "de-DE": "FORCEHYPHENOPOLY"     //or a long string
    },
    fallbacks: {
        "en-au": "en-gb",            //use en-gb for en-au
        "de-DE": "de".               //use de for de-DE
    },
    setup: { ... }
}
````

## cacheFeatureTests
See [cacheFeatureTests](https://github.com/mnater/Hyphenopoly/wiki/cacheFeatureTests)

## setup
By default Hyphenopoly.js hyphenates elements with the classname `.hyphenate` and sets a FOUHC-timeout of 1000ms.

In most cases you'll need other classnames though.

The setup object must at least have one property called classnames: an object containing all CSS classes you want to be hyphenated. Typically these are the same classes you use in CSS to enable hyphenation.
````javascript
setup: {
    classnames: {
        "hyphenate": {/*Optional Class Based Settings*/}
    }
    /*Optional Global Settings*/
}
````

### Optional fields in setup
See [Setup](https://github.com/mnater/Hyphenopoly/wiki/Setup)

## Events
See [Events](https://github.com/mnater/Hyphenopoly/wiki/Events)

## Hyphenate manually
(new in Version 2.5.0)
See [Hyphenators](https://github.com/mnater/Hyphenopoly/wiki/Hyphenators)

# Putting it all together
A typical init could look like this:
````javascript
const Hyphenopoly = {
    require: {
        "en-us": "supercalifragilisticexpialidocious"
    },
    setup: {
        classnames: {
            "text": {}
        }
    },
    handleEvent: {
        error: function (e) {
            e.preventDefault(); //don't show error messages in console
        }
    }
}
````


# Internal Fields
If you `console.dir(Hyphenopoly)` you'll see lots of other data that is internally used by Hyphenopoly_Loader.js and Hyphenopoly.js but isn't meant to be changed by the user.