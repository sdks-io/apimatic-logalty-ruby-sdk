
# Getting Started with Logalty Certificate Issuance API (Certy)

## Introduction

API for certificate issuance through Logalty's "Certy" service.

### Authentication

This API uses OAuth2 client credentials flow. A pair of keys (`client_id` / `client_secret`)
per environment must be requested from the Logalty integration team at **integration@logalty.com**.

### Flow overview

1. Authenticate against the OAuth2 server to obtain a Bearer token.
2. Create a certificate issuance transaction.
3. Query the transaction status.
4. Download evidences (images, video, OCR) when available.
5. Perform operations (resend access, cancel) if needed.
6. Receive event notifications via the Feedback webhook.

## Install the Package

Install the gem from the command line:

```bash
gem install apimatic-logalty-sdk -v 0.0.1
```

Or add the gem to your Gemfile and run `bundle`:

```ruby
gem 'apimatic-logalty-sdk', '0.0.1'
```

For additional gem details, see the [RubyGems page for the apimatic-logalty-sdk gem](https://rubygems.org/gems/apimatic-logalty-sdk/versions/0.0.1).

## IRB Console Usage

You can explore the SDK interactively using IRB in two ways

### 1. Use IRB with Installed Gem

Open your system terminal (Command Prompt, Git Bash or macOS Terminal) and type the following command to start the irb console.

```bash
irb
```

Now you can load the SDK in the IRB

```ruby
require 'logalty_certificate_issuance_api_certy'
include LogaltyCertificateIssuanceApiCerty
```

### 2. Use IRB within SDK

Open your system terminal (Command Prompt, Git Bash or macOS Terminal) and navigate to the root folder of SDK.

```
cd path/to/logalty_certificate_issuance_api_certy
```

Now you can start the preconfigured irb console by running the following command

```bash
ruby bin/console
```

**_Note:_** This automatically loads the SDK from lib/

## Initialize the API Client

**_Note:_** Documentation for the client can be found [here.](https://www.github.com/sdks-io/apimatic-logalty-ruby-sdk/tree/0.0.1/doc/client.md)

The following parameters are configurable for the API Client:

| Parameter | Type | Description |
|  --- | --- | --- |
| certy_server | `String` | Hostname of the Certy API server<br>*Default*: `'certy_server'` |
| oauth_2_server | `String` | Hostname of the OAuth2 server<br>*Default*: `'oauth2_server'` |
| environment | [`Environment`](https://www.github.com/sdks-io/apimatic-logalty-ruby-sdk/tree/0.0.1/README.md#environments) | The API environment. <br> **Default: `Environment.PRODUCTION`** |
| connection | `Faraday::Connection` | The Faraday connection object passed by the SDK user for making requests |
| adapter | `Faraday::Adapter` | The Faraday adapter object passed by the SDK user for performing http requests |
| timeout | `Float` | The value to use for connection timeout. <br> **Default: 30** |
| max_retries | `Integer` | The number of times to retry an endpoint call if it fails. <br> **Default: 0** |
| retry_interval | `Float` | Pause in seconds between retries. <br> **Default: 1** |
| backoff_factor | `Float` | The amount to multiply each successive retry's interval amount by in order to provide backoff. <br> **Default: 2** |
| retry_statuses | `Array` | A list of HTTP statuses to retry. <br> **Default: [408, 413, 429, 500, 502, 503, 504, 521, 522, 524]** |
| retry_methods | `Array` | A list of HTTP methods to retry. <br> **Default: %i[get put]** |
| http_callback | `HttpCallBack` | The Http CallBack allows defining callables for pre and post API calls. |
| proxy_settings | [`ProxySettings`](https://www.github.com/sdks-io/apimatic-logalty-ruby-sdk/tree/0.0.1/doc/proxy-settings.md) | Optional proxy configuration to route HTTP requests through a proxy server. |
| logging_configuration | [`LoggingConfiguration`](https://www.github.com/sdks-io/apimatic-logalty-ruby-sdk/tree/0.0.1/doc/logging-configuration.md) | The SDK logging configuration for API calls |
| bearer_auth_credentials | [`BearerAuthCredentials`](https://www.github.com/sdks-io/apimatic-logalty-ruby-sdk/tree/0.0.1/doc/auth/oauth-2-bearer-token.md) | The credential object for OAuth 2 Bearer token |
| basic_auth_credentials | [`BasicAuthCredentials`](https://www.github.com/sdks-io/apimatic-logalty-ruby-sdk/tree/0.0.1/doc/auth/basic-authentication.md) | The credential object for Basic Authentication |

The API client can be initialized as follows:

### Code-Based Client Initialization

```ruby
require 'logalty_certificate_issuance_api_certy'
include LogaltyCertificateIssuanceApiCerty

client = Client.new(
  bearer_auth_credentials: BearerAuthCredentials.new(
    access_token: 'AccessToken'
  ),
  basic_auth_credentials: BasicAuthCredentials.new(
    username: 'Username',
    password: 'Password'
  ),
  environment: Environment::PRODUCTION,
  certy_server: 'certy_server',
  oauth_2_server: 'oauth2_server',
  logging_configuration: LoggingConfiguration.new(
    log_level: Logger::INFO,
    request_logging_config: RequestLoggingConfiguration.new(
      log_body: true
    ),
    response_logging_config: ResponseLoggingConfiguration.new(
      log_headers: true
    )
  )
)
```

### Environment-Based Client Initialization

```ruby
require 'logalty_certificate_issuance_api_certy'
include LogaltyCertificateIssuanceApiCerty

# Create client from environment
client = Client.from_env
```

See the [`Environment-Based Client Initialization`](https://www.github.com/sdks-io/apimatic-logalty-ruby-sdk/tree/0.0.1/doc/environment-based-client-initialization.md) section for details.

## Environments

The SDK can be configured to use a different environment for making API calls. Available environments are:

### Fields

| Name | Description |
|  --- | --- |
| PRODUCTION | **Default** Certy API server |
| ENVIRONMENT2 | OAuth2 authentication server |

## Authorization

This API uses the following authentication schemes.

* [`bearerAuth (OAuth 2 Bearer token)`](https://www.github.com/sdks-io/apimatic-logalty-ruby-sdk/tree/0.0.1/doc/auth/oauth-2-bearer-token.md)
* [`basicAuth (Basic Authentication)`](https://www.github.com/sdks-io/apimatic-logalty-ruby-sdk/tree/0.0.1/doc/auth/basic-authentication.md)

## List of APIs

* [Certificate Requests](https://www.github.com/sdks-io/apimatic-logalty-ruby-sdk/tree/0.0.1/doc/controllers/certificate-requests.md)
* [Authentication](https://www.github.com/sdks-io/apimatic-logalty-ruby-sdk/tree/0.0.1/doc/controllers/authentication.md)
* [Evidence](https://www.github.com/sdks-io/apimatic-logalty-ruby-sdk/tree/0.0.1/doc/controllers/evidence.md)
* [Operations](https://www.github.com/sdks-io/apimatic-logalty-ruby-sdk/tree/0.0.1/doc/controllers/operations.md)

## SDK Infrastructure

### Configuration

* [ProxySettings](https://www.github.com/sdks-io/apimatic-logalty-ruby-sdk/tree/0.0.1/doc/proxy-settings.md)
* [Environment-Based Client Initialization](https://www.github.com/sdks-io/apimatic-logalty-ruby-sdk/tree/0.0.1/doc/environment-based-client-initialization.md)
* [AbstractLogger](https://www.github.com/sdks-io/apimatic-logalty-ruby-sdk/tree/0.0.1/doc/abstract-logger.md)
* [LoggingConfiguration](https://www.github.com/sdks-io/apimatic-logalty-ruby-sdk/tree/0.0.1/doc/logging-configuration.md)
* [RequestLoggingConfiguration](https://www.github.com/sdks-io/apimatic-logalty-ruby-sdk/tree/0.0.1/doc/request-logging-configuration.md)
* [ResponseLoggingConfiguration](https://www.github.com/sdks-io/apimatic-logalty-ruby-sdk/tree/0.0.1/doc/response-logging-configuration.md)

### HTTP

* [HttpResponse](https://www.github.com/sdks-io/apimatic-logalty-ruby-sdk/tree/0.0.1/doc/http-response.md)
* [HttpRequest](https://www.github.com/sdks-io/apimatic-logalty-ruby-sdk/tree/0.0.1/doc/http-request.md)

### Utilities

* [ApiResponse](https://www.github.com/sdks-io/apimatic-logalty-ruby-sdk/tree/0.0.1/doc/api-response.md)
* [ApiHelper](https://www.github.com/sdks-io/apimatic-logalty-ruby-sdk/tree/0.0.1/doc/api-helper.md)
* [DateTimeHelper](https://www.github.com/sdks-io/apimatic-logalty-ruby-sdk/tree/0.0.1/doc/date-time-helper.md)

