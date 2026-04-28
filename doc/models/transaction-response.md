
# Transaction Response

*This model accepts additional fields of type Object.*

## Structure

`TransactionResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `code` | `UUID \| String` | Optional | Unique identifier of the transaction in Logalty (UUIDv4 format). |
| `access_url` | `String` | Optional | Synchronous URL to redirect the end-user to the issuing process. |
| `cert_id` | `String` | Optional | Unique identifier of the certificate in Logalty. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "code": "00002470-0000-0000-0000-000000000000",
  "accessUrl": "accessUrl0",
  "certId": "certId2",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

