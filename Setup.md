These page documents the optional fields in `setup`:
* [Global Settings](#global-settings)
  * [defaultLanguage](#defaultlanguage)
  * [dontHyphenate](#donthyphenate)
  * [dontHyphenateClass](#donthyphenateclass)
  * [exceptions](#exceptions)
  * [normalize](#normalize)
  * [safeCopy](#safecopy)
  * [timeout](#timeout)
* [Class Based Settings](#class-based-settings)
  * [compound](#compound)
  * [hyphen](#hyphen)
  * [leftmin and rightmin](#leftmin-and-rightmin)
  * [leftminPerLang and rightminPerLang](#leftminperlang-and-rightminperlang)
  * [minWordLength](#minwordlength)
  * [orphanControl](#orphancontrol)

# Global Settings
These settings apply to Hyphenopoly in general, independent of the class of the hyphenated elements.

## defaultLanguage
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

## dontHyphenate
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

## dontHyphenateClass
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

## exceptions
````
type: Object
default: undefined
````
Provide exceptions for hyphenation.
````html
<script>
var Hyphenopoly = {
    require: [...],
    paths: [...],
    setup: {
        exceptions: {
            "global": "FORTRAN", //excpetions for all languages
            "en-us": "Web-Assembly, Java-Script" //language-specific exceptions
        },
        classnames: [...]
    }
};
</script>
````
The exceptions object must contain language-codes as keys (or "global" for all languages). The values must be words separated by `,⎵` (comma, space), where a hyphen-minus marks the hyphenation points.
If the word does not contain a hyphen, it will not be hyphenated by Hyphenopoly.js

## normalize
````
type: boolean
default: false
````
Normalize words before hyphenation.
````html
<script>
var Hyphenopoly = {
    require: [...],
    paths: [...],
    setup: {
        normalize: true,
        classnames: [...]
    }
};
</script>
````
The pattern files work with _precomposed_ characters. So an `Å` (LATIN CAPITAL LETTER A WITH RING ABOVE) must not be composed of `A` (LATIN CAPITAL LETTER A) and ` ̊` (COMBINING RING ABOVE) to be recognizable by hyphenation-engine.
If the text contains _composed_ characters they must be normalised to _precomposed_ characters. If `normalize` is activated and the user agent supports `String.prototype.normalize()` this can happen automatically.
Since this comes with a performance penalty it is deactivated by default and it's recommended to use _precomposed_ characters in HTML.

## safeCopy
````
type: boolean
default: true
````
Removes soft hyphens from the clipboard.
````html
<script>
var Hyphenopoly = {
    require: [...],
    paths: [...],
    setup: {
        safeCopy: true,
        classnames: [...]
    }
};
</script>
````
To prevent soft hyphens from beeing copied to the clipboard, Hyphenopoly.js registers a `onCopy`-Event on hyphenated elements. When text is copied to the clipboard, this event fires and soft hyphens are removed.
_It does NOT remove other `hyphen`-characters!_
This feature is on by default, but it's a hack – disable it if you don't like it.

## timeout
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

## onHyphenationFailed
API will change. See [https://github.com/mnater/Hyphenopoly/issues/15](https://github.com/mnater/Hyphenopoly/issues/15)

## onHyphenopolyStart [function | default: undefined]
API will change. See [https://github.com/mnater/Hyphenopoly/issues/15](https://github.com/mnater/Hyphenopoly/issues/15)

## onHyphenationDone [function | defalut: undefined]
API will change. See [https://github.com/mnater/Hyphenopoly/issues/15](https://github.com/mnater/Hyphenopoly/issues/15)

## onTimeOut [function | default: (see below)]
API will change. See [https://github.com/mnater/Hyphenopoly/issues/15](https://github.com/mnater/Hyphenopoly/issues/15)

# Class Based Settings
These settings can be set for each class.

## compound
````
type: string ("auto" | "all" | "hyphen")
default: "hyphen"
````
Define how compound words (words containing a hyphen) will be treated.
````html
<script>
var Hyphenopoly = {
    require: [...],
    paths: [...],
    setup: {
        classnames: {
            "hyphenate": {
                compound: "hyphen"
            }
        }
    }
};
</script>
````
Not all browsers recognize the hyphen as a possible line-breaking spot. Thus we have to handle this.
There are three possible values:

**"auto":** leave the hyphen as it is and hyphenate the parts: `com|pu|ter-aid|ed`

**"all":** hyphenate the parts and insert a zero-width space after the hyphen: `com|pu|ter-|aid|ed`

**"hyphen":** don't hyphenate the parts but insert a zero-width space after the hyphen: `computer-|aided`

## hyphen [String | default: "\u00AD"]
````
type: String (a single character!)
default: "\u00AD" (&shy; | &#173;)
````
The hyphen character.
````html
<script>
var Hyphenopoly = {
    require: [...],
    paths: [...],
    setup: {
        classnames: {
            "hyphenate": {
                hyphen: "\u00AD"
            }
        }
    }
};
</script>
````
Can be set to something visible for testing and documentation.

## leftmin and rightmin
````
type: number
default: 0
````
Minimal number of characters before the first hyphenation point (leftmin). And minimal number of characters after the last hyphenation point (rightmin).
````html
<script>
var Hyphenopoly = {
    require: [...],
    paths: [...],
    setup: {
        classnames: {
            "hyphenate": {
                leftmin: 0,
                rightmin: 0
            }
        }
    }
};
</script>
````
Leftmin and rightmin are provided by the pattern-file but can be overwritten with larger values.
If the value is smaller than the value from the pattern-file, it has no effect. `leftmin` and `rightmin` have an effect for the whole class, disregarding of the language of the subelements.

## leftminPerLang and rightminPerLang:
````
type: object | 0
default: 0
````
While `leftmin` and `rightmin` have an effect on all elements of a certain class, `leftminPerLang` and `rightminPerLang` are language specific.
````html
<script>
var Hyphenopoly = {
    require: [...],
    paths: [...],
    setup: {
        classnames: {
            "hyphenate": {
                leftminPerLang: {
                    "en-us": 3,
                    "de": 4
                }
            }
        }
    }
};
</script>
````
If both (left-/rightmin and left-/rightminPerLanguage) are given, the highest value is respectively taken in account.

## minWordLength
````
type: number
default: 6
````
Minimal length of words to be hyphenated.
````html
<script>
var Hyphenopoly = {
    require: [...],
    paths: [...],
    setup: {
        classnames: {
            "hyphenate": {
                minWordLength: 6
            }
        }
    }
};
</script>
````

## orphanControl
````
type: number (1 | 2 | 3)
default: 1
````
Prevent [orphans](https://en.wikipedia.org/wiki/Widows_and_orphans)
````html
<script>
var Hyphenopoly = {
    require: [...],
    paths: [...],
    setup: {
        classnames: {
            "hyphenate": {
                orphanControl: 1
            }
        }
    }
};
</script>
````
There are three stages:
1. allow orphans
2. don't hyphenate the last word of an element
3. don't hyphenate the last word of an element and replace the space before with a no-breaking space