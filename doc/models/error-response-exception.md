
# Error Response Exception

*This model accepts additional fields of type Object.*

## Structure

`ErrorResponseException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `error` | `String` | Optional | Identification code of the error type. |
| `message` | `String` | Optional | Short, human-readable error message. |
| `detail` | `String` | Optional | Detailed explanation of the error and/or suggested correction. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "error": "INVALID_PARAM_PASSWORD",
  "message": "Invalid supportData.password parameter",
  "detail": "The password must be alphanumeric and no longer than 8 characters",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

