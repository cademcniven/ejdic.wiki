# Applies To

The `applies_to` tag restricts another tag to only apply to a certain form or reading of a word. For example, if a word has several readings, you can make a `pitch` apply to only one of them.

## Attributes

| attribute | required | description |
| --- | --- | --- |
| `reading` | no | reading of the word that it applies to |

While `reading` isn't required, you can run into issues if you don't include it where it's needed. For example, if a word has multiple readings, each reading will likely have its own unique pitch accent. If you omit `reading` in this case, it will apply to **all** readings of a form, which is probably unintended behavior.

## Examples

```xml
<form value="寒気"/>
<form value="寒け"/>
<reading value="さむけ"/>
<reading value="かんき">
    <applies_to>寒気</applies_to>
</reading>
```

```xml
<form value="甘ったるい"/>
<form value="甘たるい"/>
<reading value="あまったるい">
    <applies_to>甘ったるい</applies_to>
</reading>
<reading value="あまたるい">
    <applies_to>甘たるい</applies_to>
</reading>
```

```xml
<form value="屑籠"/>
<form value="屑篭"/>
<form value="屑カゴ"/>
<form value="屑かご"/>
<form value="くず籠"/>
<form value="クズ籠"/>
<form value="くず篭"/>
<form value="クズ篭"/>
<reading value="くずかご">
    <applies_to>屑籠</applies_to>
    <applies_to>屑篭</applies_to>
    <applies_to>屑かご</applies_to>
    <applies_to>くず籠</applies_to>
    <applies_to>くず篭</applies_to>
</reading>
<reading value="くずカゴ">
    <applies_to>屑カゴ</applies_to>
</reading>
<reading value="クズかご">
    <applies_to>クズ籠</applies_to>
    <applies_to>クズ篭</applies_to>
</reading>
<reading value="クズカゴ"/>
```

```xml
<frequency value="46043" source="Innocent Ranked">
    <applies_to>弄り回す</applies_to>
</frequency>
```

```xml
<pitch value="1" source="ojad">
    <applies_to reading="よむ">読む</applies_to>
</pitch>
```