# Operations

Perform operations on in-progress transactions

```ruby
operations_api = client.operations
```

## Class Name

`OperationsApi`


# Update Certificate Request

Performs an operation on an in-progress transaction. The `operation` field in the
request body determines the action:

- **`resend`** — Resend the access request to the end-user or generate a new synchronous access URL.
- **`cancel`** — Cancel the transaction. Returns HTTP 204 No Content on success.

```ruby
def update_certificate_request(code,
                               body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `code` | `UUID \| String` | Template, Required | Transaction's unique identifier in Logalty (UUIDv4 format). |
| `body` | [ResendRequest](../../doc/models/resend-request.md) \| [CancelRequest](../../doc/models/cancel-request.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `data` property of this instance returns the response data which is of type [`ResendResponse`](../../doc/models/resend-response.md).

## Example Usage

```ruby
code = '00001962-0000-0000-0000-000000000000'

body = ResendRequest.new(
  operation: 'resend',
  notice_method: NoticeMethod::NONE
)

result = operations_api.update_certificate_request(
  code,
  body
)

if result.success?
  puts result.data
elsif result.error?
  warn result.errors
end
```

## Example Response *(as JSON)*

```json
{
  "accessUrl": "https://<certy_server>/#/user/cert-request?jwt=<jwt>"
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Invalid request. | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |
| 404 | Transaction not found. | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |

