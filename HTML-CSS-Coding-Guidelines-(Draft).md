Discussion, guidelines and tips for developing manageable and reusable CSS.
Good quality codes have __huge__ impact on development productivity improvement.

Understand structure and characteristics of CSS
-----------------------------------------------

CSS is very flexible language that enables you to combine multiple simple definitions to create a unique characteristics into an element (that is called __MIXIN__).
Structuring CSS code is very difficult since CSS is very flexible, and CSS does not restrict you to stay on a track.
Almost __everyone fails__ to build CSS properly, and almost __all projects fall__ into deep problem maintaining HTML and CSS.

In order to improve the way we create CSS, we all need to study how we have repeatedly fail, and learn how smart people are designing their CSS libraries.

Use bootstrap and bootstrap-responsive
--------------------------------------

Smart people's library will __always__ help us.
Understand and rely on libraries to take advantages.

Keep code clean
---------------

Clean code will __definitely__ help when making changes to existing code.
Our definitions of clean code are:

* No too-long lines
* No `<TAB>`
* 2 space indentation for HTML
* 4 space indentation for CSS

Consistent naming rule
----------------------

Specifically name IDs and classes.

* NO: `class="red"` `class="xyz123"`
* DO: `class="important-message-title"` `class="less-important-message-title"`

No camelized names, use hyphens to express definition depth
-----------------------------------------------------------

Camelized names will make readers difficult track minuteness/detailness of definition.
Use hyphen-connected name for more __human-readable__ definition.

* NO: `class="funcNameFormEditItem"`
* DO: `class="funcname-form-edit-item"`

Make CSS definition flexible and reusable
-----------------------------------------

Try building HTML and CSS with combination of simple, compatible and reusable definitions.

### Avoid

~~~ css
.content form div dl dt label { }
.content form div dl dt label span { }
.content form div dl dd input { }
~~~

This style will only work when HTML structure is exactly equal to what's expected.

### Try

~~~ css
form.type-of-form label { }
form.type-of-form label span { }
form.type-of-form input { }
~~~

This style will flexibly work for most of forms with class `type-of-form`.


# General CSS notes, advice and guidelines
* [Original](https://github.com/csswizardry/CSS-Guidelines/blob/master/README.md)

## Translations
* [Russian](https://github.com/matmuchrapna/CSS-Guidelines/blob/master/README%20Russian.md)
* [Simplified Chinese](https://github.com/chadluo/CSS-Guidelines/blob/master/README.md)
* [Traditional Chinese](https://github.com/doggy8088/CSS-Guidelines/blob/master/README.md)
* [French](https://github.com/flexbox/CSS-Guidelines/blob/master/README.md)
* [Japanese](https://github.com/kiwanami/CSS-Guidelines/blob/master/README.ja.md)
* [Spanish](https://github.com/Wakkos/CSS-Guidelines/blob/master/README.md)