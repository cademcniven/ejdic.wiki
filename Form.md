# Form

The `form` tag describes a way that a word can be written.

## Attributes

| attribute | required | description |
| --- | --- | --- |
| `value` | yes | the form of the word |

## Children

* [[tag|tag]]

## Examples

```xml
<form value="呉れ呉れも">
    <tag>rK</tag>
</form>
<form value="呉々も">
    <tag>rK</tag>
</form>
<form value="呉呉も">
    <tag>rK</tag>
</form>
```

```xml
<form value="呉れ手"/>
```

```xml
<entry>
    <form value="吾妹子"/>
    <form value="我妹子"/>
    <reading value="わぎもこ"/>
    <usage>
        <tag>n</tag>
        <tag>fam</tag>
        <tag>male</tag>
        <tag>arch</tag>
        <see value="吾妹"/>
        <info>said of a wife, lover or close female friend</info>
        <definition>my love</definition>
        <definition>my dear</definition>
        <definition>darling</definition>
    </usage>
</entry>
```