# Entry

The `entry` tag defines a single dictionary entry. The entry may have multiple usages. Each entry has exactly 1 reading, so a new entry will have to be made if there are multiple readings.

## Attributes

| attribute | required | description |
| --- | --- | --- |
| `term` | yes | the word that the entry is about |
| `reading` | no | the kana only version of `term` |

## Children

* [see](#see)
* [frequency](#frequency)
* [alt](#alt)
* [usage](#usage)

## Examples

```xml
<entry term="見える" reading="まみえる">
	<frequency>260</frequency>
	<alt>謁える</alt>
	<usage>
		<tag>v1</tag>
		<tag>vi</tag>
		<pitch>3</pitch>
		<definition value="〘hum〙 to have an audience; to meet; to see.​" />
		<definition value="to face (an enemy); to confront.​" />
		<definition value="to serve (esp. as one's wife)." />
	</usage>
</entry>
```