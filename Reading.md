# Reading

The `reading` tag describes a possible reading of a word.

## Attributes

| attribute | required | description |
| --- | --- | --- |
| `value` | yes | the reading of the word |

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