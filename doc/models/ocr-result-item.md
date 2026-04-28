
# Ocr Result Item

*This model accepts additional fields of type Object.*

## Structure

`OcrResultItem`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `code` | `String` | Optional | OCR field identifier (e.g. `NAME`, `ID_NUMBER`, `EXPIRY`). |
| `type` | `String` | Optional | Field category (e.g. `Normal`, `Validation`). |
| `value` | `String` | Optional | Extracted field value. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "code": "code2",
  "type": "type4",
  "value": "value6",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

