# Entry

The `entry` tag defines a single dictionary entry. The entry may have multiple usages. Each entry has exactly 1 reading, so a new entry will have to be made if there are multiple readings.

## Attributes

| attribute | required | description |
| --- | --- | --- |
| `term` | yes | the word that the entry is about |
| `reading` | no | the kana only version of `term` |

## Children

* [[see|Creating-A-Dictionary\~Dictionary\~Entry\~See]]
* [[alt|Creating-A-Dictionary\~Dictionary\~Entry\~Alt]]
* [[alt_reading|Creating-A-Dictionary\~Dictionary\~Entry\~Alt_Reading]]
* [[frequency|Creating-A-Dictionary\~Dictionary\~Entry\~Frequency]]
* [[usage|Creating-A-Dictionary\~Dictionary\~Entry\~Usage]]

## Examples

```xml
<entry term="あっという間に" reading="あっというまに">
        <alt>あっと言う間に</alt>
        <alt kanji_info="sK">アッという間に</alt>
        <alt kanji_info="sK">アッと言う間に</alt>
        <alt kanji_info="sK">あっとゆう間に</alt>
        <alt kanji_info="sK">アッとゆう間に</alt>
        <usage>
            <tag>exp</tag>
            <tag>adv</tag>
            <definition value="in an instant"/>
            <definition value="in a flash"/>
            <definition value="in the blink of an eye"/>
            <definition value="in no time at all"/>
            <definition value="just like that"/>
        </usage>
    </entry>
```

```xml
<entry term="いじける">
        <usage>
            <tag>v1</tag>
            <tag>vi</tag>
            <definition value="to grow timid"/>
            <definition value="to cower"/>
            <definition value="to shrink"/>
            <definition value="to lose one's nerve"/>
        </usage>
        <usage>
            <tag>v1</tag>
            <tag>vi</tag>
            <definition value="to become perverse"/>
            <definition value="to become contrary"/>
            <definition value="to become warped"/>
            <definition value="to become withdrawn"/>
        </usage>
        <usage>
            <tag>v1</tag>
            <tag>vi</tag>
            <definition value="to be cramped"/>
            <definition value="to be constrained"/>
        </usage>
    </entry>
```