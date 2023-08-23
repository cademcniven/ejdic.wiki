# Frequency

The `frequency` tag contains information about how common a word is according to some [frequency list](https://en.wikipedia.org/wiki/Word_list).

## Attributes

| attribute | required | description |
| --- | --- | --- |
| `value` | yes | the frequency number |
| `source` | no | where the frequency information came from |

## Children

* [[applies_to|applies_to]]

## General Guidelines

* Frequency should be **numeric** only
  * Commas, multiple values, etc., are not allowed
![image](https://github.com/cademcniven/ejdic/assets/17060136/23db965f-7836-47ba-be26-2898b2516bfe)
* If your frequency list has multiple values, make multiple `<frequency>` tags
* If a frequency applies only to a specific form, mark it with `<applies_to>`
  * If a frequency is *not* marked with `<applies_to>`, it will apply to all forms in the entry
* Frequency numbers should be **rank-based**, not occurrence-based.
  * This means a frequency of 200 is (significantly) more common than a frequency of 8000

## Examples

```xml
<frequency value="260" source="Innocent Ranked"/>
```

```xml
<entry>
    <form value="いじり回す"/>
    <form value="弄り回す"/>
    <form value="弄りまわす"/>
    <reading value="いじりまわす"/>
    <frequency value="46043" source="Innocent Ranked">
        <applies_to>弄り回す</applies_to>
    </frequency>
    <frequency value="28348" source="Narou"/>
    <frequency value="16264" source="VN"/>
    <frequency value="60601" source="BCCWJ_LUW"/>
    <usage>
        <tag>v5s</tag>
        <tag>vt</tag>
        <definition>to tinker with</definition>
        <definition>to fumble with</definition>
        <definition>to fiddle with</definition>
        <definition>to twiddle</definition>
        <example translation="Please stop playing with your hat.">帽子を弄り回すのはやめなさい。</example>
    </usage>
</entry>
```