# Frequency

The `frequency` tag contains information about how common a word is according to some [frequency list](https://en.wikipedia.org/wiki/Word_list).

## Attributes

| attribute | required | description |
| --- | --- | --- |
| `source` | no | where the frequency information came from |

## Examples

```xml
<frequency source="Innocent Ranked">260</frequency>
```

```xml
<entry term="鯔背" reading="いなせ">
    <frequency>36379</frequency>
    <frequency>28403</frequency>
    <frequency>91538</frequency>
    <usage>
        <tag>adj-na</tag>
        <tag>uk</tag>
        <definition value="gallant"/>
        <definition value="dashing"/>
        <definition value="smart"/>
    </usage>
</entry>
```