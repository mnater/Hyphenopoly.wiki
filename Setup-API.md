# Setup-API

## Global Settings
These settings apply to Hyphenopoly in general, independent of the class of the hyphenated elements.

### timeout
````
type: number
default: 1000
````

Sets a timeout in ms after which in case of a failure Hyphenopoly stops executing and unhides the text.
````html
<script>
var Hyphenopoly = {
    require: [...],
    paths: [...],
    setup: {
        timeout: 2000,
        classnames: [...]
    }
};
</script>
````
To prevent a _Flash Of Unhyphenated Content (FOUHC)_ Hyphenopoly_Loader.js hides text to be hyphenated until hyphenation is done. If something goes wrong (e.g. a ressource didn't load correctly) this timeout saves us from an empty page. The timeout is cleared when hyphenation succeeds.
If the timeout kicks in, the `onTimeOut`event is fired.

### defaultLanguage
````
type: String
default: "en-us"
````
Sets a fallback language in case no language is set in HTML.

````html
<script>
var Hyphenopoly = {
    require: [...],
    paths: [...],
    setup: {
        defaultLanguage: "de",
        classnames: [...]
    }
};
</script>
````
To hyphenate a text its language needs to be known to the system (be it native CSS hyphenation or Hyphenopoly.js). Thus the language needs to be set in HTML either for the whole document (`<html lang="...">`) or on the elements.
Hyphenator.js does a good job here: it searches for a `lang`-tag going up all the parentNodes of the DOM-tree and passes the language down to childNodes. But if no such tag can be found it needs `defaultLanguage`-fall back.

_It's strongly recommended to set the language in HTML and use `defaultLanguage` only in cases where this wouldn't be possible!_

### dontHyphenateClass [string | default: "donthyphenate"]

### dontHyphenate [object | default: (see below)]

### safeCopy [boolean | default: true]

### normalize [boolean | default: false]

### onHyphenationFailed [function | default: (see below)]

### onHyphenopolyStart [function | default: undefined]

### onHyphenationDone [function | defalut: undefined]

### onTimeOut [function | default: (see below)]

## Class Based Settings
These settings can be set for each class.

### minWordLength [number | default: 6]

### leftmin [number | default: 0]

### leftminPerLan: [number | default: 0]

### rightmin [number | default: 0]

### rightminPerLang [number | default: 0]

### hyphen [String | default: "\u00AD"]

### orphanControl [number | default: 1]

### compound [String | default: "hyphen"]

## Globals
`Hyphenopoly`