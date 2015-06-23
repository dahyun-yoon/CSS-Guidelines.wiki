# Editing HTML CSS Coding Guidelines

* [`font`](#font)
* [`entity`](#entity)
 * [`type`](#type)
 * [`undisplayable`](#undisplayable)
 * [`reference`](#reference)

# font
## Display font problems
> The problems of representing characters in HTML have generally been solved thanks to better browsers. The problem of rendering characters remains.

Especially IE is notorious for its failures in this respect. It often fails to display a character, even though it could do that if it used all the fonts in the system. If a browser cannot render a character, it may show a small rectangle, possibly containing a question mark, ?, or some similar indicator. Here’s a quick test (char­ac­ter U+0840, which is probably not supported by any font on your computer): ࡀ.

1. determine a set of commonly available fonts so that each of them contains all the characters you need (in an acceptable form)
1. specify a list of those fonts, in order of preference, in a font-family rule
1. additionally consider the possibility of embedding a font that contains the character and including it into the list, when you have a character that might not be available otherwise.

# reference
1. http://www.cs.tut.fi/~jkorpela/html/characters.html

# entity

# type
## type of entities
### Numeric character references

> `&#229;` (in decimal) represents the letter "a" with a small circle above it (used, for example, in Norwegian). 

> `&#xE5;` (in hexadecimal) represents the same character. 

> `&#Xe5;` (in hexadecimal) represents the same character as well. 

> `&#1048;` (in decimal) represents the Cyrillic capital letter "I". 

> `&#x6C34;` (in hexadecimal) represents the Chinese character for water. 

### Character entity references

> `&lt;` represents the < sign.

> `&gt;` represents the > sign.

> `&amp;` represents the & sign.

> `&quot;` represents the " mark.

## Use UTF-8 if possible.
Usually the best option is to enter characters as such, using a Unicode-capable authoring tool and saving and serving the document as UTF-8 encoded. This makes the HTML source more readable and avoids steps that might introduce errors. Just make sure that UTF-8 is properly declared:

> `<!doctype html>`
> `<meta charset=utf-8>`
> `<title>Démonstration</title>`

1. the web server announces UTF-8 as the encoding in HTTP headers, Content-Type: text/html;charset=utf-8 (check this out using e.g. an HTTP header viewer like Web-sniffer), or
1. the web server does not announce any encoding (just Content-Type: text/html) and you indicate the encoding in the document itself e.g. using


***
# undisplayable 
### undisplayable characters(IE is not rendering some of the HTML name entities)
> Use the character as such, in UTF-8 encoded data, or the numeric character reference `&#x2605;` or `&#9733;`. Do not use the `&starf;` entity, which is a proposed HTML5 entity with very limited browser support .
HTML5 drafts have an extended set of “Character entity references,” but the added names have limited browser support, and they add nothing to the expressive power of HTML, just quasi-mnemonic names to be used instead of code numbers.

### I recommend that you just do not use Character entity references.
for example)if you want to use this entity you can write like this. `)`
+  `&#x00029;`(O)
+  `&#41;`(O)
+  `&rpar;` (X)


# reference
1. HTML4 specification does not contain the scedil entity.
 * http://www.w3.org/TR/html4/sgml/entities.html
1. HTML5 specification does
 * http://www.w3.org/TR/2011/WD-html5-20110113/named-character-references.html