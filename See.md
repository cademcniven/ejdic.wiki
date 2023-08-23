# See

The `see` tag contains another related term. It is used to link between entries.

The `see` tag can be a child of either `<entry>` or `<usage>`.

## Attributes

| attribute | required | description |
| --- | --- | --- |
| `reading` | only for words that aren't kana-only | kana-only reading of the word |

## Examples

```xml
<see reading="みる">見る</see>
```

```xml
<entry>
    <form value="いらっしゃい"/>
    <form value="いらしゃい"/>
    <usage>
        <tag>intj</tag>
        <tag>hon</tag>
        <see value="いらっしゃる"/>
        <info>used as a polite imperative</info>
        <definition>come</definition>
        <definition>go</definition>
        <definition>stay</definition>
        <example translation="Please take with you as much as you need.">いるだけ持っていらっしゃい。</example>
    </usage>
    <usage>
        <tag>intj</tag>
        <see value="いらっしゃいませ"/>
        <definition>welcome</definition>
        <example translation="&quot;Welcome!&quot; &quot;Yo.&quot; &quot;Oh, what, it's only Keita?&quot;">「いらっしゃ〜い」「よぉ」「なんだ、啓太か・・・」</example>
    </usage>
</entry>
```

```xml
<entry>
    <form value="うんち"/>
    <form value="ウンチ"/>
    <see value="うんこ"/>
    <usage>
        <tag>n</tag>
        <tag>vs</tag>
        <tag>vi</tag>
        <tag>chn</tag>
        <definition>poo</definition>
        <definition>poop</definition>
        <definition>doo-doo</definition>
        <definition>caca</definition>
        <definition>whoopsie</definition>
    </usage>
</entry>
```