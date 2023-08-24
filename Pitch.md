# Pitch

The `pitch` tag contains pitch accent information for the usage of a word.

## Attributes

| attribute | required | description |
| --- | --- | --- |
| `value` | yes | the [pitch number](https://en.wikibooks.org/wiki/Japanese/Pitch_accent) |
| `source` | no | where the pitch information came from |

If no `source` is provided, the `<dictionary>` name is used.

## Children

* [[applies_to]]

## Examples

```xml
<pitch value="1" source="ojad">
    <applies_to reading="よむ">読む</applies_to>
</pitch>
```