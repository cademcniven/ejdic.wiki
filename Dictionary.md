# Dictionary

The `dictionary` tag is the outermost tag. Every dictionary file will contain exactly 1 of these. It is required for a valid dictionary.

## Attributes

| attribute | required | description |
| --- | --- | --- |
| `name` | yes | the name of the dictionary |
| `version` | yes | version number of the dictionary |

### Version Numbering

Version numbers should be in the format `xx.xx.xx`, for example `version="1.0.5"`.

## Children

* [[entry|Entry]]

## Examples

```xml
<dictionary name="Example Dictionary" version="0.7.3">
<!-- like 500k entries here -->
</dictionary>
```