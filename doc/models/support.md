
# Support

*This model accepts additional fields of type Object.*

## Structure

`Support`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `password` | `String` | Optional | Password for certificate download. Must be alphanumeric and at most 8 characters.<br>Mandatory only for certificates with software support.<br><br>**Constraints**: *Maximum Length*: `8` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "password": "12345678",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

