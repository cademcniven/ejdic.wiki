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
<alt value="ごみ箱"/>
<alt kanji_info="ateji" value="護美箱"/>
<alt kanji_info="rK" value="塵箱"/>
<alt kanji_info="rK" value="芥箱"/>
```

```xml
<entry term="土竜" reading=" もぐら">
    <alt value="土龍">
        <reading tag="gikun">もぐら</reading>
        <reading tag="gikun">むぐらもち</reading>
        <reading tag="gikun">むぐら</reading>
        <reading tag="ok">もぐらもち</reading>
        <reading tag="ok">どりゅう</reading>
    </alt>
    <alt value="モグラ" />
    <alt value="モグラモチ" />
</entry>
```