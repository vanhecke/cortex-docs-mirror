# Google Workspace Automation and Collection
> Use Google Workspace Automation and Collection data with Cortex.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT AGENTIX
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/vendor-specific-data-sources-and-connectors/google/google-workspace/google-workspace-automation-and-collection, cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/vendor-specific-data-sources/google/google-workspace/google-workspace-automation-and-collection, cortex-cloud-posture-management/cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/google/google-workspace/google-workspace-automation-and-collection, cortex-cloud-runtime-security/cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/google/google-workspace/google-workspace-automation-and-collection, cortex-agentix/configure-cortex-agentix/cortex-agentix-data-sources-and-connectors/vendor-specific-data-sources-and-connectors/google/google-workspace/google-workspace-automation-and-collection

**Warning:**
**Important**

[only XSIAM XDR AGENTIX]

[shared B0037]

[/only]

[only XSIAM AGENTIX]

Automate and collect across Google Workspace: manage users, groups, roles, and devices in the Admin console; fetch security alerts and audit logs; send and process Gmail messages; work with Calendar, Docs, and Sheets; and support archiving and eDiscovery with Google Vault.

[/only]

[only CLOUD-PM CLOUD-RT]

[shared B0038]

[/only]

[only XDR CLOUD-PM CLOUD-RT]

Automate and collect across Google Workspace.

[/only]

[shared B0024]

[only XSIAM]

* [G Suite Security Alert Center](https://xsoar.pan.dev/docs/reference/integrations/g-suite-security-alert-center): This sub-capability is available with any active Cortex XSIAM or Cortex AgentiX license.
* [Gmail](https://xsoar.pan.dev/docs/reference/integrations/gmail): This sub-capability is available with any active Cortex XSIAM, Cortex Cloud Posture Security, Cortex Cloud Runtime Security, Cortex XDR, or Cortex AgentiX license.
* [Gmail Single User](https://xsoar.pan.dev/docs/reference/integrations/gmail-single-user): This sub-capability is available with any active Cortex XSIAM, Cortex Cloud Posture Security, Cortex Cloud Runtime Security, Cortex XDR, or Cortex AgentiX license.
* [GoogleCalendar](https://xsoar.pan.dev/docs/reference/integrations/google-calendar): This sub-capability is available with any active Cortex XSIAM or Cortex AgentiX license.
* [GoogleDocs](https://xsoar.pan.dev/docs/reference/integrations/google-docs): This sub-capability is available with any active Cortex XSIAM or Cortex AgentiX license.
* [GoogleDrive](https://xsoar.pan.dev/docs/reference/integrations/google-drive): This sub-capability is available with any active Cortex XSIAM or Cortex AgentiX license.
* [GoogleSheets](https://xsoar.pan.dev/docs/reference/integrations/google-sheets): This sub-capability is available with any active Cortex XSIAM, Cortex Cloud Posture Security, or Cortex AgentiX license.
* [google-vault](https://xsoar.pan.dev/docs/reference/integrations/google-vault): This sub-capability is available with any active Cortex XSIAM or Cortex AgentiX license.
* [GSuiteAdmin](https://xsoar.pan.dev/docs/reference/integrations/g-suite-admin): This sub-capability is available with any active Cortex XSIAM, Cortex Cloud, Cortex Cloud Runtime Security, Cortex XDR, or Cortex AgentiX license.
* [GSuiteAuditor](https://xsoar.pan.dev/docs/reference/integrations/g-suite-auditor): This sub-capability is available with any active Cortex XSIAM or Cortex AgentiX license.

[/only]

[only XDR CLOUD-RT]

* [Gmail](https://xsoar.pan.dev/docs/reference/integrations/gmail): This sub-capability is available with any active Cortex Posture Security, Cortex, or Cortex license.
* [Gmail Single User](https://xsoar.pan.dev/docs/reference/integrations/gmail-single-user): This sub-capability is available with any active Cortex Posture Security, Cortex, or Cortex license.
* [GSuiteAdmin](https://xsoar.pan.dev/docs/reference/integrations/g-suite-admin): This sub-capability is available with any active Cortex, or Cortex license.

[/only]

[only CLOUD-PM]

* [Gmail](https://xsoar.pan.dev/docs/reference/integrations/gmail): This connector is available with any active Cortex XSIAM, Cortex Cloud Posture Security, Cortex Cloud Runtime Security, Cortex XDR, or Cortex AgentiX license.
* [Gmail Single User](https://xsoar.pan.dev/docs/reference/integrations/gmail-single-user): This connector is available with any active Cortex XSIAM, Cortex Cloud Posture Security, Cortex Cloud Runtime Security, Cortex XDR, or Cortex AgentiX license.
* [GoogleSheets](https://xsoar.pan.dev/docs/reference/integrations/google-sheets): This connector is available with any active Cortex XSIAM, Cortex Cloud Posture Security, or Cortex AgentiX license.
* [GSuiteAdmin](https://xsoar.pan.dev/docs/reference/integrations/g-suite-admin): This connector is available with any active Cortex XSIAM, Cortex Cloud, Cortex Cloud Runtime Security, Cortex XDR, or Cortex AgentiX license.

[/only]

[only AGENTIX]

* [G Suite Security Alert Center](https://xsoar.pan.dev/docs/reference/integrations/g-suite-security-alert-center): This connector is available with any active Cortex XSIAM or Cortex AgentiX license.
* [Gmail](https://xsoar.pan.dev/docs/reference/integrations/gmail): This connector is available with any active Cortex XSIAM, Cortex Cloud Posture Security, Cortex Cloud Runtime Security, Cortex XDR, or Cortex AgentiX license.
* [Gmail Single User](https://xsoar.pan.dev/docs/reference/integrations/gmail-single-user): This connector is available with any active Cortex XSIAM, Cortex Cloud Posture Security, Cortex Cloud Runtime Security, Cortex XDR, or Cortex AgentiX license.
* [GoogleCalendar](https://xsoar.pan.dev/docs/reference/integrations/google-calendar): This connector is available with any active Cortex XSIAM or Cortex AgentiX license.
* [GoogleDocs](https://xsoar.pan.dev/docs/reference/integrations/google-docs): This connector is available with any active Cortex XSIAM or Cortex AgentiX license.
* [GoogleDrive](https://xsoar.pan.dev/docs/reference/integrations/google-drive): This connector is available with any active Cortex XSIAM or Cortex AgentiX license.
* [GoogleSheets](https://xsoar.pan.dev/docs/reference/integrations/google-sheets): This connector is available with any active Cortex XSIAM, Cortex Cloud Posture Security, or Cortex AgentiX license.
* [google-vault](https://xsoar.pan.dev/docs/reference/integrations/google-vault): This connector is available with any active Cortex XSIAM or Cortex AgentiX license.
* [GSuiteAdmin](https://xsoar.pan.dev/docs/reference/integrations/g-suite-admin): This connector is available with any active Cortex XSIAM, Cortex Cloud, Cortex Cloud Runtime Security, Cortex XDR, or Cortex AgentiX license.
* [GSuiteAuditor](https://xsoar.pan.dev/docs/reference/integrations/g-suite-auditor): This connector is available with any active Cortex XSIAM or Cortex AgentiX license.

[/only]

[shared B0025]
