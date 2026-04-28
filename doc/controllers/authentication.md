# Authentication

OAuth2 token endpoint

```ruby
authentication_api = client.authentication
```

## Class Name

`AuthenticationApi`


# Get Token

Authenticate using the OAuth2 `client_credentials` grant to obtain a Bearer token.
Credentials must be Base64-encoded as `Base64(<client_id>:<client_secret>)` and passed
in the `Authorization` header.

```ruby
def get_token(grant_type,
              scope)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `grant_type` | [`GrantType`](../../doc/models/grant-type.md) | Form, Required | OAuth2 grant type. Fixed value `client_credentials`. |
| `scope` | [`OauthScope`](../../doc/models/oauth-scope.md) | Form, Required | OAuth2 scope for certificate issuance. Fixed value `certy/certificate-request`. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `data` property of this instance returns the response data which is of type [`TokenResponse`](../../doc/models/token-response.md).

## Example Usage

```ruby
grant_type = GrantType::CLIENT_CREDENTIALS

scope = OauthScope::ENUM_CERTYCERTIFICATEREQUEST

result = authentication_api.get_token(
  grant_type,
  scope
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
  "access_token": "<jwt>",
  "expires_in": 3600,
  "token_type": "Bearer"
}
```

