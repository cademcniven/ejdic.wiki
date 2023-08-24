# Example

The `example` tag contains an example sentence, and optionally a translation of the example sentence.

## Attributes

| attribute | required | description |
| --- | --- | --- |
| `translation` | no | a translation of the example sentence |
| `source` | no | where the example sentence came from |
| `source_url` | no | a link to the source of the example sentence |

You can provide a `source` without a `source_url` when it's not relevant.

When no source is provided, the `<dictionary>` name is used.

## Examples

```xml
<example>トムは美しい貝がらを浜辺でひろった。</example>
```

```xml
<example translation="The history of all hitherto existing societies is the history of class struggles.">昔から今に至るまで存在する、あらゆる社会の歴史は階級闘争の歴史である。</example>
```

```xml
<example source="塔の管理をしてみよう" source_url="https://ncode.syosetu.com/n2216bz/523/">案内された部屋は、高級な調度品が揃っている部屋だった。</example>
```

```xml
<entry>
    <form value="外気"/>
    <reading value="がいき"/>
    <usage>
        <tag>n</tag>
        <definition>open air</definition>
        <example translation="The air feels cold this morning; winter is approaching.">今朝は外気が冷たく感じる、もう冬が近づいている。</example>
    </usage>
</entry>
```