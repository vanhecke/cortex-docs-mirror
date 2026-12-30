# Additional References

Path: Cortex Cloud APIs > Cortex Platform > Additional References
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/cortex-platform/cortex-cloud-platform-papi-tables
Products: cortex-cloud
## Target Filter Fields

Used by the **TargetFilter** schema to define which endpoints a policy rule targets.

| Field key | Description | Allowed operators | Value type |
| --- | --- | --- | --- |
| `agent_type` | Agent / sensor type | `EQ`, `NEQ` | string — one of the `AgentType` enum values |
| `group_id` | Endpoint group | `AGENTS_GROUP_EQ`, `AGENTS_GROUP_NEQ` | string — group name (resolved to ID internally) |
| `hostname` | Endpoint hostname | `EQ`, `NEQ`, `CONTAINS`, … | string |
| `os_description` | OS description string | `EQ`, `NEQ`, `CONTAINS`, … | string |
| `tags` | Endpoint tags | `EQ`, `NEQ`, `CONTAINS`, … | string or list of strings |
