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
        timeout: 1000,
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
        defaultLanguage: "en-us",
        classnames: [...]
    }
};
</script>
````
To hyphenate a text its language needs to be known to the system (be it native CSS hyphenation or Hyphenopoly.js). Thus the language needs to be set in HTML either for the whole document (`<html lang="...">`) or on the elements.
Hyphenopoly.js does a good job here: it searches for a `lang`-tag going up all the parentNodes of the DOM-tree and passes the language down to childNodes. But if no such tag can be found it needs `defaultLanguage`-fall back.

_It's strongly recommended to set the language in HTML and use `defaultLanguage` only in cases where this wouldn't be possible!_

### dontHyphenateClass
````
type: String
default: "donthyphenate"
````
Elements with this class will not be hyphenated by Hyphenopoly.js
````html
<script>
var Hyphenopoly = {
    require: [...],
    paths: [...],
    setup: {
        dontHyphenateClass: "donthyphenate",
        classnames: [...]
    }
};
</script>
````
Hyphenopoly.js hyphenates all elements having a class defined in `classnames` – and it hyphenates their childElements unless they have the `dontHyphenateClass` set.
````html
<div class="hyphenate">
    <p>This text will be hyphenated.</p>
    <p>This will. <span class="donthyphenate">This will not</span> And this will…</p>
</div>
````

### dontHyphenate
````
type: Object
default: {
    video: true,
    audio: true,
    script: true,
    code: true,
    pre: true,
    img: true,
    br: true,
    samp: true,
    kbd: true,
    var: true,
    abbr: true,
    acronym: true,
    sub: true,
    sup: true,
    button: true,
    option: true,
    label: true,
    textarea: true,
    input: true,
    math: true,
    svg: true,
    style: true
}
````
Elements in this list with a `true`-value and their contents are not hyphenated. Change the value to `false` or delete the line to change this.
````html
<script>
var Hyphenopoly = {
    require: [...],
    paths: [...],
    setup: {
        dontHyphenate: {
            video: true,
            audio: true,
            script: true,
            code: true,
            pre: true,
            img: true,
            br: true,
            samp: true,
            kbd: true,
            var: true,
            abbr: true,
            acronym: true,
            sub: true,
            sup: true,
            button: false, //<--
            option: true,
            label: true,
            textarea: true,
            input: true,
            math: true,
            svg: true,
            style: true
        },
        classnames: [...]
    }
};
</script>
````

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