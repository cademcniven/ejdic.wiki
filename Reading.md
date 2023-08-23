# Reading

The `reading` tag describes a possible reading of a word.

## Attributes

| attribute | required | description |
| --- | --- | --- |
| `value` | yes | the reading of the word |

## Children

* [[applies_to|applies_to]]
* [[tag|tag]]

## Examples

```xml
<reading value="うしろむき"/>
```

```xml
<entry>
    <form value="後妻"/>
    <reading value="ごさい"/>
    <reading value="こうさい">
        <tag>ok</tag>
    </reading>
    <usage>
        <tag>n</tag>
        <definition>second wife</definition>
    </usage>
</entry>
```

```xml
<entry>
    <form value="後作"/>
    <reading value="あとさく"/>
    <usage>
        <tag>n</tag>
        <definition>second crop</definition>
    </usage>
</entry>
```

```xml
<form value="彼">
    <tag>rK</tag>
</form>
<form value="彼れ">
    <tag>rK</tag>
</form>
<reading value="あれ"/>
<reading value="あ">
    <tag>ok</tag>
    <applies_to>彼</applies_to>
</reading>
<reading value="アレ"/>
```