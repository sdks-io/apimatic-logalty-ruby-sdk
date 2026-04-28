
# Image

*This model accepts additional fields of type Object.*

## Structure

`Image`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `type` | [`ImageType`](../../doc/models/image-type.md) | Optional | Image type:<br><br>- `DNI_NIE`: Front of the ID card.<br>- `DNI_NIE_BACK`: Back of the ID card.<br>- `PASSPORT`: Passport image.<br>- `DRIVER_LICENSE`: Driver's license image.<br>- `SELFIE`: Selfie.<br>- `SELFIE_LIFE`: Selfie with liveness proof.<br>- `PHOTOCUT`: Cropped face image from the document.<br>- `SIGNATURE`: Cropped handwritten signature from the document.<br>- `FINGERPRINT`: Cropped fingerprint image from the document. |
| `content_type` | `String` | Optional | MIME type of the image (e.g. `image/jpg`, `image/png`). |
| `content` | `String` | Optional | Image content encoded in Base64. |
| `hash` | `String` | Optional | Hash of the image content. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "type": "PASSPORT",
  "contentType": "contentType2",
  "content": "content0",
  "hash": "hash2",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

