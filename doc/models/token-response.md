
# Token Response

*This model accepts additional fields of type Object.*

## Structure

`TokenResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `access_token` | `String` | Optional | Access token in JWT format. |
| `expires_in` | `Integer` | Optional | Token expiry time in seconds. Default is 3600 (1 hour). |
| `token_type` | [`TokenType`](../../doc/models/token-type.md) | Optional | Fixed value `Bearer`. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "expires_in": 3600,
  "access_token": "access_token4",
  "token_type": "Bearer",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

