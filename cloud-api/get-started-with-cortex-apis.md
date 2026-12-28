---
tags:
  - cortex-cloud
---

# Get started with Cortex Cloud APIs

Using the Cortex Cloud APIs, you can integrate [Cortex Cloud](https://app.gitbook.com/s/3KStLIk7bIVZ1wH8UXES/) with third-party apps or services to manage cloud security posture, investigate issues, and automate response actions programmatically. The APIs let you build integrations that extend Cortex Cloud across your cloud security workflows.

Before you can begin using Cortex Cloud APIs, you must generate the following items in Cortex Cloud:

| Value          | Description                                                                                                                                                                                                                                |
| -------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **API Key**    | The API Key is your unique identifier used as the `Authorization:{key}` header required for authenticating API calls. Depending on your desired security level, you can generate two types of API keys, Advanced or Standard, from Cortex. |
| **API Key ID** | The API Key ID is your unique token used to authenticate the API Key. The header used when running an API call is `x-xdr-auth-id:{key_id}`.                                                                                                |
| **FQDN**       | The FQDN is a unique host and domain name associated with each tenant.                                                                                                                                                                     |

Cortex Cloud API URIs are made up of your tenant's FQDN, the API name, and endpoint path. For example, `https://api-{fqdn}/public_api/v1/{endpoint_path}/`.

The following steps describe how to generate the necessary key values and run your first API call:

1. [Create a new API key](create-a-new-api-key).
2. [Get your Cortex Cloud API key ID](get-your-cortex-api-key-id).
3. [Get your FQDN](get-your-fqdn).
4. [Make your first API call](make-your-first-api-call).

## Rate limits

Cortex Cloud APIs are rate limited for each tenant. The limits are shared by all API keys on the tenant, and some APIs have additional limits that are listed in the API description. When a request exceeds a rate limit, the API returns HTTP status code `429 Too Many Requests`.

To handle a `429` response:

* Pause before you retry the request, and increase the wait time after each consecutive `429` response (exponential backoff).
* Limit the number of concurrent requests that your integrations send to the tenant.
* Use filters and pagination to retrieve more results in each call instead of polling for individual records.
