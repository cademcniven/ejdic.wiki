# Alt

The `alt` tag describes alternate kanji forms of the word.

## Attributes

* kanji_info
	* tags about the kanji usage in the alt form

## Examples

```xml
<alt>ごみ箱</alt>
<alt kanji_info="ateji">護美箱</alt>
<alt kanji_info="rK">塵箱</alt>
<alt kanji_info="rK">芥箱</alt>
```

```xml
<entry term="ゴミ箱" reading="ゴミばこ">
    <alt>ごみ箱</alt>
    <alt kanji_info="ateji">護美箱</alt>
    <alt kanji_info="rK">塵箱</alt>
    <alt kanji_info="rK">芥箱</alt>
    <alt_reading>ごみばこ</alt_reading>
    <usage>
        <tag>n</tag>
        <definition value="garbage can"/>
        <definition value="rubbish bin"/>
        <definition value="trash can"/>
        <definition value="dustbin"/>
    </usage>
</entry>
```