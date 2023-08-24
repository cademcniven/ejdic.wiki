# Source

The `source` tag contains information about where a word came from. There are 3 main use cases in mind:

1. Specifying the source language of a loanword
2. Specifying the source of a proper noun (when a proper noun comes from a book/tv series, etc.)
3. Linking to an external grammar guide for a grammar point

When specifying language-of-origin, write the language, not the country ("Italian", not "Italy").

## Attributes

| attribute | required | description |
| --- | --- | --- |
| `url` | no | an external link |
| `translation` | no | the native-language form of the word (for loanwords) |

`url` can be used to link to a wiki, grammar guide, etc.

## Examples

```xml
<form value=" チャオ "/>
<source translation="ciao">Italian</source>
```

```xml
<form value="無い"/>
<source url="https://pomax.github.io/nrGrammar/#section-2-1-2-3-Negative">Pomax</source>
```

```xml
<form value="桐ヶ谷和人"/>
<source url="https://dic.pixiv.net/a/桐ヶ谷和人">pixiv</source>
```