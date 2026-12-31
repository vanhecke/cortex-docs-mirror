# Reference C: Enterprise governance and operational limitations
> Rollout guidance and operational limitations for the Cursor integration.
Applies to: APPSEC
src: application-security/code-security/ide/cursor/reference-c-enterprise-governance-and-operational-limitations

#### Rollout and enterprise governance best practices

* **Pilot workstation requirement**: Pilot the plugin on 1–2 macOS or Linux workstations before attempting a team-wide mandate. Have pilot developers complete verification steps 4 and 5 to confirm that secrets are blocked and normal writes succeed
* **Key revocation precautions**: If the API key is invalid, expired, or revoked, the hooks report an error and the agent's file writes proceed without scanning. Issue a replacement API key and update the environment variables before you revoke the old key in the Cortex Cloud console, so that scanning continues without a gap
* **Undoing a rollout**: No central setting in the Cortex Cloud console can disable local file hooks once installed. Remove the plugin from Cursor before uninstalling cortexcli; if cortexcli is uninstalled while the plugin is active, Cursor blocks all file creation.
