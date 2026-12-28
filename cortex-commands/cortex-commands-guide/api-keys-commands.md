---
tags:
  - cortex-xsiam
  - cortex-xdr
  - cortex-cloud
  - cortex-cloud-runtime
  - cortex-cloud-posture
  - cortex-agentix
---

# API keys commands

* [deleteAPIKeys](#deleteapikeys)
* [getAPIKeys](#getapikeys)

### getAPIKeys

***

Gets a list of existing API keys.

**Required licenses**

This command is available with any Cortex XSIAM, Cortex XDR, and Cortex Cloud licenses.

<details>

<summary>Arguments</summary>

| Argument Name   | Description                                                                                                                  | Required |
| --------------- | ---------------------------------------------------------------------------------------------------------------------------- | -------- |
| api\_key\_ids   | A comma-separated list of API key IDs to retrieve.                                                                           | Optional |
| roles           | A comma-separated list of roles to retrieve API keys by.                                                                     | Optional |
| expires\_before | Filter API keys that expire before this date. For example: '1 year'. Filters only for API keys that have an expiration date. | Optional |
| expires\_after  | Filter API keys that expire after this date. For example: '1 year'. Filters only API keys that have an expiration date.      | Optional |

</details>

<details>

<summary>Outputs</summary>

**Core.APIKeyData.id** _number_

The unique identifier of the API key.

**Core.APIKeyData.roles** _string_

The roles associated with the API key.

**Core.APIKeyData.created\_by** _string_

The user who created the API key.

**Core.APIKeyData.creation\_time** _number_

The date and time the API key was created.

**Core.APIKeyData.expiration** _number_

The date and time the API key expires.

**Core.APIKeyData.comment** _string_

A comment or note associated with the API key.

</details>

### deleteAPIKeys

***

Deletes the specified API keys. Any integration or script still using a deleted key immediately loses access.

**Required licenses**

This command is available with any Cortex XSIAM, Cortex XDR, and Cortex Cloud licenses.

<details>

<summary>Arguments</summary>

| Argument Name | Description                                      | Required |
| ------------- | ------------------------------------------------ | -------- |
| api\_key\_ids | A comma-separated list of API key IDs to delete. | Required |

</details>

There are no outputs for this command.
