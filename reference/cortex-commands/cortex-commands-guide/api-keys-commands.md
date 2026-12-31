# API keys commands
Applies to: XSIAM XDR CLOUD CLOUD-RT CLOUD-PM AGENTIX
src: cortex-commands-guide/cortex-commands-guide/api-keys-commands

* deleteAPIKeys
* getAPIKeys

### getAPIKeys

Gets a list of existing API keys.

**Required licenses**

[shared B0068]

**Arguments**

| Argument Name | Description | Required |
|---|---|---|
| api\_key\_ids | A comma-separated list of API key IDs to retrieve. | Optional |
| roles | A comma-separated list of roles to retrieve API keys by. | Optional |
| expires\_before | Filter API keys that expire before this date. For example: '1 year'. Filters only for API keys that have an expiration date. | Optional |
| expires\_after | Filter API keys that expire after this date. For example: '1 year'. Filters only API keys that have an expiration date. | Optional |

**Outputs**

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

### deleteAPIKeys

Deletes the specified API keys. Any integration or script still using a deleted key immediately loses access.

**Required licenses**

[shared B0068]

**Arguments**

| Argument Name | Description | Required |
|---|---|---|
| api\_key\_ids | A comma-separated list of API key IDs to delete. | Required |

There are no outputs for this command.
