# Certificate Requests

```ruby
certificate_requests_api = client.certificate_requests
```

## Class Name

`CertificateRequestsApi`

## Methods

* [Create Certificate Request](../../doc/controllers/certificate-requests.md#create-certificate-request)
* [Get Certificate Request by Code](../../doc/controllers/certificate-requests.md#get-certificate-request-by-code)
* [Get Certificate Request by External Id](../../doc/controllers/certificate-requests.md#get-certificate-request-by-external-id)


# Create Certificate Request

Registers a new certificate issuance request for an end-user.

A synchronous access URL (`accessUrl`) is always returned in the response.
An asynchronous access link is also generated and sent to the end-user when
`noticeMethod` is set to `EMAIL` or `SMS`.

```ruby
def create_certificate_request(body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`TransactionRequest`](../../doc/models/transaction-request.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `data` property of this instance returns the response data which is of type [`TransactionResponse`](../../doc/models/transaction-response.md).

## Example Usage

```ruby
body = TransactionRequest.new(
  id_model: CertificateModel::PERSONALHSMFORTRESSQES,
  profile_data: Profile.new(
    name: 'Antonio',
    phone: '+34666112233',
    idnumber: '11111111H',
    surname1: 'García',
    surname2: 'González',
    email: 'pruebas@logalty.com'
  ),
  duration_data: Duration.new(
    csr_duration: '3'
  )
)

result = certificate_requests_api.create_certificate_request(body)

if result.success?
  puts result.data
elsif result.error?
  warn result.errors
end
```

## Example Response *(as JSON)*

```json
{
  "code": "<uuid>",
  "accessUrl": "https://<certy_server>/#/user/cert-request?jwt=<jwt>",
  "certId": "<certId>"
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Invalid request parameters. | [`ErrorResponseException`](../../doc/models/error-response-exception.md) |


# Get Certificate Request by Code

Returns the status and details of a certificate issuance transaction by its UUID.

```ruby
def get_certificate_request_by_code(code)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `code` | `UUID \| String` | Template, Required | Transaction's unique identifier in Logalty (UUIDv4 format). |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `data` property of this instance returns the response data which is of type [`TransactionStatus`](../../doc/models/transaction-status.md).

## Example Usage

```ruby
code = '00001962-0000-0000-0000-000000000000'

result = certificate_requests_api.get_certificate_request_by_code(code)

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


# Get Certificate Request by External Id

Returns a list of certificate issuance transactions matching the provided external identifier.
Multiple transactions may share the same `externalId` if registered with the `duplicateKeyOff` flag.

```ruby
def get_certificate_request_by_external_id(external_id)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `external_id` | `String` | Template, Required | Unique identifier in the client system external to Logalty. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `data` property of this instance returns the response data which is of type [`Array[TransactionStatus]`](../../doc/models/transaction-status.md).

## Example Usage

```ruby
external_id = 'external-id2'

result = certificate_requests_api.get_certificate_request_by_external_id(external_id)

if result.success?
  puts result.data
elsif result.error?
  warn result.errors
end
```

