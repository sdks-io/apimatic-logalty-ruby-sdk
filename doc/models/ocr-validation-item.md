
# Ocr Validation Item

*This model accepts additional fields of type Object.*

## Structure

`OcrValidationItem`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `code` | `String` | Optional | Validation test identifier (e.g. `TEST_FACE_RECOGNITION_RATIO`). |
| `blocker` | `TrueClass \| FalseClass` | Optional | Whether a failing result for this test blocks the issuance process. |
| `condition` | `String` | Optional | Threshold condition applied. |
| `result` | `String` | Optional | Validation outcome (e.g. `OK`). |
| `value` | `Float` | Optional | Threshold value used for the validation. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "code": "code4",
  "blocker": false,
  "condition": "condition0",
  "result": "result0",
  "value": 203.18,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

