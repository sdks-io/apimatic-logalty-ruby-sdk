
# Validation Rule

*This model accepts additional fields of type Object.*

## Structure

`ValidationRule`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `condition` | [`ValidationCondition`](../../doc/models/validation-condition.md) | Required | Condition to apply when validating an OCR attribute. |
| `field_name` | [`ValidatableAttribute`](../../doc/models/validatable-attribute.md) | Required | OCR attribute name that can be used as a validation target. |
| `value` | `String` | Required | Expected value. For lists, separate values with a comma (e.g. `BRA,PTR`). |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "condition": "NOT_IN",
  "fieldName": "BIRTHPLACE",
  "value": "value0",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

