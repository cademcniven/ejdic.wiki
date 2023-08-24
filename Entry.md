# Entry

The `entry` tag defines a single dictionary entry. The entry may have multiple usages.

## Children

* [[form|form]]
* [[reading|reading]]
* [[usage|Usage]]
* [[frequency|Frequency]]
* [[pitch]]
* [[see|See]]
* [[source|source]]

## Examples

```xml
<entry>
    <form value="午後"/>
    <form value="午后">
        <tag>oK</tag>
    </form>
    <reading value="ごご"/>
    <usage>
        <tag>n</tag>
        <tag>adv</tag>
        <definition>afternoon</definition>
        <definition>p.m.</definition>
        <example translation="The express arrives at 6:30 p.m.">その急行は午後六時三十分着だ。</example>
    </usage>
</entry>
```

```xml
<entry>
    <form value="呉服店"/>
    <reading value="ごふくてん"/>
    <reading value="ごふくだな"/>
    <usage>
        <tag>n</tag>
        <definition>kimono fabrics shop</definition>
        <definition>draper's shop</definition>
    </usage>
</entry>
```