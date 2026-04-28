
# Profile

*This model accepts additional fields of type Object.*

## Structure

`Profile`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idtype` | [`IdType`](../../doc/models/id-type.md) | Optional | **Default**: `IdType::IDC` |
| `idcountry` | `String` | Optional | Issuing country of the document, coded according to ISO 3166-1. Default is `EN`.<br><br>**Default**: `'EN'` |
| `idnumber` | `String` | Optional | Identity document number. |
| `name` | `String` | Required | End-user's given name. |
| `surname_1` | `String` | Optional | End-user's first family name. |
| `surname_2` | `String` | Optional | End-user's second family name. |
| `phone` | `String` | Required | End-user's telephone number. Required for SMS notifications. |
| `email` | `String` | Optional | End-user's e-mail address. Required for e-mail notifications. |
| `validation` | [`Array[ValidationRule]`](../../doc/models/validation-rule.md) | Optional | Additional validations to perform on the user's data. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "idtype": "IDC",
  "idcountry": "ES",
  "name": "name8",
  "phone": "+34666112233",
  "email": "pruebas@logalty.com",
  "idnumber": "idnumber6",
  "surname1": "surname14",
  "surname2": "surname26",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

