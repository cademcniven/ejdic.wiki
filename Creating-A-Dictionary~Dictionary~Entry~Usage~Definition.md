# Definition

The `definition` tag contains the definition of the usage, and optionally example sentences.

## Attributes

| attribute | required | description |
| --- | --- | --- |
| `value` | yes | the definition |

## Children

* [[see|Creating-A-Dictionary\~Dictionary\~Entry\~See]]
* [[example|Creating-A-Dictionary\~Dictionary\~Entry\~Usage\~Definition\~Example]]

## Examples

```xml
<definition value="grain (of wood)​" />
```

```xml
<definition value="chance (of success); possibility (of a good result)​">
	<see>目がない</see>
</definition>
```

```xml
<definition value="eye; eyeball​">
	<example value="彼女はきれいな目をしている。" translation="She has beautiful eyes" />
</definition>
```

```xml
<definition value="eyesight; sight; vision">
	<see>目が見える</see>
	<example value="ヘレン・ケラーは目と耳と口が不自由だった。"
		translation="Helen Keller was blind, deaf and mute." />
</definition>
```