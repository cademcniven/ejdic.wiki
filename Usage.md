# Usage

`usage` is equivalent to a "sense" in some other dictionary formats.

## Attributes

| attribute | required | description |
| --- | --- | --- |
| `source` | no | which dictionary the usage information came from |

If `source` is omitted, the `<dictionary>` name is used. You shouldn't need to use the `source` attribute unless you're creating a dictionary made from multiple dictionaries.

## Children

* [[antonym]]
* [[tag]]
* [[pitch]]
* [[info]]
* [[definition]]
* [[see]]
* [[example]]

## Examples

```xml
<usage>
    <tag>adj-f</tag>
    <definition>outer</definition>
    <antonym value="インナー"/>
</usage>
```

```xml
<usage>
    <tag>adv</tag>
    <tag>adv-to</tag>
    <tag>vs</tag>
    <tag>on-mim</tag>
    <definition>tedious</definition>
    <definition>boring</definition>
    <definition>being fed up with</definition>
    <example translation="The kid is a pain in the neck.">あの子にはうんざりする。</example>
</usage>
```

```xml
<entry>
    <form value="ええ"/>
    <form value="えー"/>
    <usage source="jmdict">
        <tag>intj</tag>
        <definition>yes</definition>
        <definition>that is correct</definition>
        <definition>right</definition>
        <example translation="Yes, he's almost as tall as I am.">ええ、ほとんど私と同じくらいの背丈になっていますよ。</example>
    </usage>
    <usage>
        <tag>intj</tag>
        <definition>um</definition>
        <definition>errr</definition>
    </usage>
    <usage>
        <tag>intj</tag>
        <definition>huh?</definition>
    </usage>
    <usage>
        <tag>intj</tag>
        <definition>grrr</definition>
        <definition>gah</definition>
        <definition>Must I?</definition>
        <example translation="&quot;Lemme see your painting, Manaka.&quot; &quot;Must you? It's embarrassing!&quot;">「マナカの絵、見して」「えーー、恥ずかしいですよー」</example>
    </usage>
    <usage>
        <tag>adj-f</tag>
        <tag>ksb</tag>
        <see value="良い"/>
        <definition>good</definition>
        <example translation="You're doing good work there.">君、ええ仕事をしてるな。</example>
    </usage>
</entry>
```