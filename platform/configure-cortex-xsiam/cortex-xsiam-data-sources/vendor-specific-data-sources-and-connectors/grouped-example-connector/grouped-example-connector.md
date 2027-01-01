# Grouped Example Connector
> Use Grouped Example Connector data with Cortex XSIAM.
Applies to: XSIAM
Other versions: AGENTIX `../../../../configure-cortex-agentix/cortex-agentix-data-sources-and-connectors/vendor-specific-data-sources-and-connectors/grouped-example-connector.md`; AGENTIX `../../../../configure-cortex-agentix/cortex-agentix-data-sources-and-connectors/vendor-specific-data-sources-and-connectors/grouped-example-connector/grouped-example-connector.md`; XSIAM `../grouped-example-connector.md`
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/vendor-specific-data-sources-and-connectors/grouped-example-connector/grouped-example-connector

**Warning:**
**Important**

[shared B0037]

POC of Grouped Connectors / view\_groups. Four mocked Microsoft-themed XSIAM sub-capabilities (EWS O365, EWS v2, Office 365 Feed, Microsoft Teams) wired to exercise: `settings.grouped`, split connection/configurations `view_groups` registries, per-handler `auth_options` `view_group` pinning, one profile shared across multiple capabilities, multiple profiles bound to one sub-capability, two integrations under the same capability with duplicated field names per `view_group`, integration-shared params across two sub-capabilities, per-integration `engine`/`proxy`/`trust-any-cert` in connection `general_configurations`, and per-integration `integrationLogLevel` with serializer rewrites. Appendix G + I carve-outs honored for Microsoft Teams. Every vendor / pack / capability mapping here is mocked.

[shared B0024]

* [EWS O365](https://xsoar.pan.dev/docs/reference/integrations/ewso365): The new EWS O365 integration uses OAuth 2.0 protocol and can be used with Exchange Online and Office 365 (mail).
* [EWS v2](https://xsoar.pan.dev/docs/reference/integrations/ews-v2): Exchange Web Services and Office 365 (mail).
* Fetch Issues:
* [Microsoft Teams](https://xsoar.pan.dev/docs/reference/integrations/microsoft-teams): Send messages and notifications to your team members.
* [Office 365 Feed](https://xsoar.pan.dev/docs/reference/integrations/office-365-feed):
* Threat Intelligence and Enrichment:

[shared B0025]
