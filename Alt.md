# Alt

The `alt` tag describes alternate kanji forms of the word.

## Attributes

| attribute | required | description |
| --- | --- | --- |
| `value` | yes | the alternate kanji form |
| `kanji_info` | no | tags about the kanji usage in the alt form |

### Kanji Info

The following table lists which tags are allowed in the `kanji_info` attribute. Any other tags will be ignored.

| tag | description |
| --- | --- |
| `ateji` | ateji (phonetic) reading |
| `ik` | word containing irregular kana usage |
| `iK` | word containing irregular kanji usage |
| `io` | irregular okurigana usage |
| `oK` | word containing out-dated kanji or kanji usage |
| `rK` | rarely-used kanji form |
| `sK` | search-only kanji form |

## Children

* [reading](./reading)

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