# Reading

The `reading` tag describes a possible reading of an alternate kanji form.

## Attributes

| attribute | required | description |
| --- | --- | --- |
| `tag` | no | tag containing more info about the reading |

### Tag

The following table lists which tags are allowed in the `tag` attribute. Any other tags will be ignored.

| tag | description |
| --- | --- |
| `gikun` | gikun (meaning as reading) or jukujikun (special kanji reading) |
| `ik` | word containing irregular kana usage |
| `ok` | out-dated or obsolete kana usage |
| `sk` | search-only kana form |

## Examples

```xml
<reading tag="gikun">むぐらもち</reading>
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