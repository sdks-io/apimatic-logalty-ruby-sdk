
# Cancel Request

*This model accepts additional fields of type Object.*

## Structure

`CancelRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `operation` | `String` | Required, Constant | Fixed value `cancel`.<br><br>**Value**: `'cancel'` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "operation": "cancel",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

