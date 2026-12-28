---
tags:
  - cortex-xsiam
---

# Get started with Cortex XSIAM APIs

Using the Cortex XSIAM APIs, you can integrate [Cortex XSIAM](https://app.gitbook.com/s/XO7Budkunf9O78igMwUM/) with third-party apps or services to ingest alerts, manage incidents, and automate investigation and response programmatically. The APIs let you build integrations that extend Cortex XSIAM across your security operations workflows.

Before you can begin using Cortex XSIAM APIs, you must generate the following items in Cortex XSIAM:

| Value          | Description                                                                                                                                                                                                                                      |
| -------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **API Key**    | The API Key is your unique identifier used as the `Authorization:{key}` header required for authenticating API calls. Depending on your desired security level, you can generate two types of API keys, Advanced or Standard, from Cortex XSIAM. |
| **API Key ID** | The API Key ID is your unique token used to authenticate the API Key. The header used when running an API call is `x-xdr-auth-id:{key_id}`.                                                                                                      |
| **FQDN**       | The FQDN is a unique host and domain name associated with each tenant.                                                                                                                                                                           |

Cortex XSIAM API URIs are made up of your tenant's FQDN, the API name, and endpoint path. For example, `https://api-{fqdn}/public_api/v1/{endpoint_path}/`.

The following steps describe how to generate the necessary key values and run your first API call:

1. [Create a new API key](create-a-new-api-key).
2. [Get your Cortex XSIAM API key ID](get-your-cortex-api-key-id).
3. [Get your FQDN](get-your-fqdn).
4. [Make your first API call](make-your-first-api-call).

## Rate limits

Cortex XSIAM APIs are rate limited for each tenant. The limits are shared by all API keys on the tenant, and some APIs have additional limits that are listed in the API description. When a request exceeds a rate limit, the API returns HTTP status code `429 Too Many Requests`.

To handle a `429` response:

* Pause before you retry the request, and increase the wait time after each consecutive `429` response (exponential backoff).
* Limit the number of concurrent requests that your integrations send to the tenant.
* Use filters and pagination to retrieve more results in each call instead of polling for individual records.
