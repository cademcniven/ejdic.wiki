# Antonym

The `antonym` tag contains an antonym of a words usage. It is functionally identical to the `see` tag.

## Attributes

| attribute | required | description |
| --- | --- | --- |
| `reading` | no | kana-only reading of the antonym |

## Examples

```xml
<entry term="右" reading="みぎ">
    <usage>
        <tag>n</tag>
        <tag>adj-no</tag>
        <definition value="right"/>
        <definition value="right-hand side"/>
        <example value="２つ目の角を右に曲がりなさい。" translation="Turn right at the second corner."/>
        <antonym reading="ひだり">左</antonym>
    </usage>
</entry>
```