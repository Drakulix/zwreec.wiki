# Twee & Twine

Hypertext is formatted text with references to other text. Hypertext pages are interconnected by hyperlinks activated by a click or a keypress. 

Twee is just another tool for writing hypertext to produce "Choose Your Own Adventure" stories in a very comfortable way. In these stories, the narrative is broken up into individual pages. When you reach the end of one, you get directions on what page to turn to next. Sometimes it tells you to go on to the next page, but other times it gives you the thing that defines hypertext: a choice.

Twee provides many possibilities of special text formatting for story customization. See the [Supported Features](https://github.com/Drakulix/zwreec/wiki/Supported-Twee-Features#supported-features) section below for a short selection of these or try the [Twine Reference](http://twinery.org/wiki/twine_reference).

There are two applications for creating stories: Twee and Twine. Twine provides a visual interface while twee is meant to be run from the command line. Each of these has its own advantages, but both of them support all of our implemented features. For further information - especially regarding installation and usage - please see the [Twine GitHub Repository](https://github.com/tweecode/twine) and the [Twee GitHub Repository](https://github.com/tweecode/twee).

# Supported Features

Passages, tags and comments are supported. Passage names need to be unique.
HTML and Javascript support is currently not available.

For more detailed information about our supported features and the full overview of all twee features see the [Twine Reference](http://twinery.org/wiki/twine_reference) on the [Twinery](http://twinery.org).

### Supported text formatting:
* bold
* italic
* underline
* strikethrough
* subscript
* superscript
* monospace
* five different types of headings

### Supported links:
* `[[passage title]]`
* `[[displayed text|title of passage]]`
* `[[displayed text|title of passage][$variable ASSIGNMENT-OPERATOR expression]]`

### Supported macros:
* `<<display Passagename>>` and its short form `<<Passagename>>`
* `<<if expression>>`, `<<else>>`, `<<else if expression>>`, `<<elseif expression>>` and `<<endif>>`
* `<<nobr>>` and `<<endnobr>>`
* `<<print expression>>` and its short form `<<$var>>` and `<<$var OP expression>>`
* `<<set $variable ASSIGNMENT-OPERATOR expression>>`
* `<<silently>>` and `<<endsilently>>`

### Supported data types and structures:
* Integer
* Boolean
* Strings
* Variables, `$stringvar[$indexvar]` and `$stringvar.length`

### Supported expressions and operators: 
* unary numeric operator: - 
* binary numeric operators: +, -, *, /, %  (+ for Strings)
* binary comparative operators: ==, is, eq, <, lt, <=, lte, >, gt, >=, gte, !=, neq  (also for Strings)
* unary logical operators: not, !
* binary logical operators: &&, and, ||, or
* assignment operators (refered above as ASSIGNMENT-OPERATOR): =, to, +=, -=, *=, /*, %= (+= for Strings)
* parentheses

### Supported functions:
* `confirm(messagestring)`
* `prompt(messagestring, defaultvaluestring)`
* `random(value, value)`