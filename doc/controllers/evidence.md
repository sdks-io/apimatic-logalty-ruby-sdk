# Evidence

Download evidences associated with a transaction (images, video, OCR)

```ruby
evidence_api = client.evidence
```

## Class Name

`EvidenceApi`

## Methods

* [Download Images](../../doc/controllers/evidence.md#download-images)
* [Get Video Link](../../doc/controllers/evidence.md#get-video-link)
* [Get Ocr](../../doc/controllers/evidence.md#get-ocr)


# Download Images

Returns a list of images captured during the certificate issuance process.

```ruby
def download_images(code)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `code` | `UUID \| String` | Template, Required | Transaction's unique identifier in Logalty (UUIDv4 format). |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `data` property of this instance returns the response data which is of type [`Array[Image]`](../../doc/models/image.md).

## Example Usage

```ruby
code = '00001962-0000-0000-0000-000000000000'

result = evidence_api.download_images(code)

if result.success?
  puts result.data
elsif result.error?
  warn result.errors
end
```

## Example Response *(as JSON)*

```json
[
  {
    "type": "DNI_NIE",
    "contentType": "image/jpg",
    "content": "<contentB64>",
    "hash": "<hash>"
  },
  {
    "type": "DNI_NIE_BACK",
    "contentType": "image/jpg",
    "content": "<contentB64>",
    "hash": "<hash>"
  },
  {
    "type": "PHOTOCUT",
    "contentType": "image/png",
    "content": "<contentB64>",
    "hash": "<hash>"
  },
  {
    "type": "SIGNATURE",
    "contentType": "image/png",
    "content": "<contentB64>",
    "hash": "<hash>"
  },
  {
    "type": "SELFIE",
    "contentType": "image/jpg",
    "content": "<contentB64>",
    "hash": "<hash>"
  }
]
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 404 | Transaction not found. | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |


# Get Video Link

```ruby
def get_video_link(code)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `code` | `UUID \| String` | Template, Required | Transaction's unique identifier in Logalty (UUIDv4 format). |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `data` property of this instance returns the response data which is of type [`VideoResponse`](../../doc/models/video-response.md).

## Example Usage

```ruby
code = '00001962-0000-0000-0000-000000000000'

result = evidence_api.get_video_link(code)

if result.success?
  puts result.data
elsif result.error?
  warn result.errors
end
```

## Example Response *(as JSON)*

```json
{
  "url": "<video_url>"
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 404 | Transaction not found. | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |


# Get Ocr

Returns data extracted from the identity document along with validation results.

```ruby
def get_ocr(code)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `code` | `UUID \| String` | Template, Required | Transaction's unique identifier in Logalty (UUIDv4 format). |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `data` property of this instance returns the response data which is of type [`OcrResponse`](../../doc/models/ocr-response.md).

## Example Usage

```ruby
code = '00001962-0000-0000-0000-000000000000'

result = evidence_api.get_ocr(code)

if result.success?
  puts result.data
elsif result.error?
  warn result.errors
end
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 404 | Transaction not found. | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |

