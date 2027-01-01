# Microsoft Identity
> Use Microsoft Identity data with Cortex.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT AGENTIX
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/vendor-specific-data-sources-and-connectors/microsoft/microsoft-identity, cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/vendor-specific-data-sources/microsoft/microsoft-identity, cortex-cloud-posture-management/cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/microsoft/microsoft-identity, cortex-cloud-runtime-security/cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/microsoft/microsoft-identity, cortex-agentix/configure-cortex-agentix/cortex-agentix-data-sources-and-connectors/vendor-specific-data-sources-and-connectors/microsoft/microsoft-identity

**Warning:**
**Important**

[only XSIAM XDR AGENTIX]

[shared B0037]

[/only]

[only XSIAM AGENTIX]

Manage Microsoft Entra ID (formerly Azure Active Directory) identity resources — users, groups, applications and service principals, directory roles, conditional access, and risky users — and ingest Azure public IP address and endpoint indicator feeds. Fetches Microsoft Entra ID Protection risk detections as issues and enables automation and remediation across the Microsoft Graph and Azure APIs.

[/only]

[only CLOUD-PM CLOUD-RT]

[shared B0038]

[/only]

[only XDR CLOUD-PM]

Manage Microsoft Entra ID (formerly Azure Active Directory) identity resources — users, groups, applications and service principals, directory roles, conditional access, and risky users.

[/only]

[only CLOUD-RT]

Manage Microsoft Entra ID (formerly Azure Active Directory) identity resources — users, groups, applications and service principals, directory roles, conditional access, and risky users — and ingest Azure public IP address. Fetches Microsoft Entra ID Protection risk detections as issues and enables automation and remediation across the Microsoft Graph and Azure APIs.

[/only]

[shared B0024]

[only XSIAM]

* [Azure AD Connect Health Feed](https://xsoar.pan.dev/docs/reference/integrations/azure-ad-connect-health-feed): Use the Microsoft Azure AD Connect Health Feed integration to get indicators from the feed. This sub-capability is available with any active Cortex XSIAM or Cortex AgentiX license.
* [AzureFeed](https://xsoar.pan.dev/docs/reference/integrations/azure-feed): This sub-capability is available with any active Cortex XSIAM or Cortex AgentiX license.
* [AzureRiskyUsers](https://xsoar.pan.dev/docs/reference/integrations/azure-risky-users): Azure Risky Users provides access to all at-risk users and risk detections in the Azure AD environment. This sub-capability is available with any active Cortex XSIAM, Cortex Cloud Posture Security, Cortex Cloud, Cortex Cloud Runtime Security, Cortex XDR, or Cortex AgentiX license.
* [Microsoft Graph Groups](https://xsoar.pan.dev/docs/reference/integrations/microsoft-graph-groups): Entra ID Groups integration (formely Azure Active Directory Groups) enables you to create and manage different types of groups and group functionality according to your requirements. This sub-capability is available with any active Cortex XSIAM, Cortex Cloud Posture Security, Cortex Cloud, Cortex Cloud Runtime Security, Cortex XDR, or Cortex AgentiX license.
* [Microsoft Graph User](https://xsoar.pan.dev/docs/reference/integrations/microsoft-graph-user): The Entra ID Users integration (formerly Azure Active Directory Users) is a Unified gateway to security insights - all from a unified Microsoft Graph User API. This sub-capability is available with any active Cortex XSIAM, Cortex Cloud Posture Security, Cortex Cloud, Cortex Cloud Runtime Security, Cortex XDR, or Cortex AgentiX license.
* [MicrosoftGraphApplications](https://xsoar.pan.dev/docs/reference/integrations/microsoft-graph-applications): Use the Entra ID Applications integration (formerly Azure Active Directory Applications) to manage authorized applications. This sub-capability is available with any active Cortex XSIAM, Cortex Cloud Posture Security, Cortex Cloud, Cortex Cloud Runtime Security, Cortex XDR, or Cortex AgentiX license.
* [MicrosoftGraphIdentityandAccess](https://xsoar.pan.dev/docs/reference/integrations/microsoft-graph-identityand-access): Use the Entra ID Identity And Access integration to manage roles and members (formerly Azure Active Directory Identity And Access). This sub-capability is available with any active Cortex XSIAM, Cortex Cloud Posture Security, Cortex Cloud, Cortex Cloud Runtime Security, Cortex XDR, or Cortex AgentiX license.

[/only]

[only XDR CLOUD-RT]

* [AzureRiskyUsers](https://xsoar.pan.dev/docs/reference/integrations/azure-risky-users): Azure Risky Users provides access to all at-risk users and risk detections in the Azure AD environment. This sub-capability is available with any active Cortex Posture Security, Cortex, or Cortex license.
* [Microsoft Graph Groups](https://xsoar.pan.dev/docs/reference/integrations/microsoft-graph-groups): Entra ID Groups integration (formely Azure Active Directory Groups) enables you to create and manage different types of groups and group functionality according to your requirements. This sub-capability is available with any active Cortex Posture Security, Cortex, or Cortex license.
* [Microsoft Graph User](https://xsoar.pan.dev/docs/reference/integrations/microsoft-graph-user): The Entra ID Users integration (formerly Azure Active Directory Users) is a Unified gateway to security insights - all from a unified Microsoft Graph User API. This sub-capability is available with any active Cortex Posture Security, Cortex, or Cortex license.
* [MicrosoftGraphApplications](https://xsoar.pan.dev/docs/reference/integrations/microsoft-graph-applications): Use the Entra ID Applications integration (formerly Azure Active Directory Applications) to manage authorized applications. This sub-capability is available with any active Cortex Posture Security, Cortex, or Cortex license.
* [MicrosoftGraphIdentityandAccess](https://xsoar.pan.dev/docs/reference/integrations/microsoft-graph-identityand-access): Use the Entra ID Identity And Access integration to manage roles and members (formerly Azure Active Directory Identity And Access). This sub-capability is available with any active Cortex Posture Security, Cortex, or Cortex license.

[/only]

[only CLOUD-PM]

* [AzureRiskyUsers](https://xsoar.pan.dev/docs/reference/integrations/azure-risky-users): Azure Risky Users provides access to all at-risk users and risk detections in the Azure AD environment. This connector is available with any active Cortex XSIAM, Cortex Cloud Posture Security, Cortex Cloud, Cortex Cloud Runtime Security, Cortex XDR, or Cortex AgentiX license.
* [Microsoft Graph Groups](https://xsoar.pan.dev/docs/reference/integrations/microsoft-graph-groups): Entra ID Groups integration (formely Azure Active Directory Groups) enables you to create and manage different types of groups and group functionality according to your requirements. This connector is available with any active Cortex XSIAM, Cortex Cloud Posture Security, Cortex Cloud, Cortex Cloud Runtime Security, Cortex XDR, or Cortex AgentiX license.
* [Microsoft Graph User](https://xsoar.pan.dev/docs/reference/integrations/microsoft-graph-user): The Entra ID Users integration (formerly Azure Active Directory Users) is a Unified gateway to security insights - all from a unified Microsoft Graph User API. This connector is available with any active Cortex XSIAM, Cortex Cloud Posture Security, Cortex Cloud, Cortex Cloud Runtime Security, Cortex XDR, or Cortex AgentiX license.
* [MicrosoftGraphApplications](https://xsoar.pan.dev/docs/reference/integrations/microsoft-graph-applications): Use the Entra ID Applications integration (formerly Azure Active Directory Applications) to manage authorized applications. This connector is available with any active Cortex XSIAM, Cortex Cloud Posture Security, Cortex Cloud, Cortex Cloud Runtime Security, Cortex XDR, or Cortex AgentiX license.
* [MicrosoftGraphIdentityandAccess](https://xsoar.pan.dev/docs/reference/integrations/microsoft-graph-identityand-access): Use the Entra ID Identity And Access integration to manage roles and members (formerly Azure Active Directory Identity And Access). This connector is available with any active Cortex XSIAM, Cortex Cloud Posture Security, Cortex Cloud, Cortex Cloud Runtime Security, Cortex XDR, or Cortex AgentiX license.

[/only]

[only AGENTIX]

* [Azure AD Connect Health Feed](https://xsoar.pan.dev/docs/reference/integrations/azure-ad-connect-health-feed): Use the Microsoft Azure AD Connect Health Feed integration to get indicators from the feed. This connector is available with any active Cortex XSIAM or Cortex AgentiX license.
* [AzureFeed](https://xsoar.pan.dev/docs/reference/integrations/azure-feed): This connector is available with any active Cortex XSIAM or Cortex AgentiX license.
* [AzureRiskyUsers](https://xsoar.pan.dev/docs/reference/integrations/azure-risky-users): Azure Risky Users provides access to all at-risk users and risk detections in the Azure AD environment. This connector is available with any active Cortex XSIAM, Cortex Cloud Posture Security, Cortex Cloud, Cortex Cloud Runtime Security, Cortex XDR, or Cortex AgentiX license.
* [Microsoft Graph Groups](https://xsoar.pan.dev/docs/reference/integrations/microsoft-graph-groups): Entra ID Groups integration (formely Azure Active Directory Groups) enables you to create and manage different types of groups and group functionality according to your requirements. This connector is available with any active Cortex XSIAM, Cortex Cloud Posture Security, Cortex Cloud, Cortex Cloud Runtime Security, Cortex XDR, or Cortex AgentiX license.
* [Microsoft Graph User](https://xsoar.pan.dev/docs/reference/integrations/microsoft-graph-user): The Entra ID Users integration (formerly Azure Active Directory Users) is a Unified gateway to security insights - all from a unified Microsoft Graph User API. This connector is available with any active Cortex XSIAM, Cortex Cloud Posture Security, Cortex Cloud, Cortex Cloud Runtime Security, Cortex XDR, or Cortex AgentiX license.
* [MicrosoftGraphApplications](https://xsoar.pan.dev/docs/reference/integrations/microsoft-graph-applications): Use the Entra ID Applications integration (formerly Azure Active Directory Applications) to manage authorized applications. This connector is available with any active Cortex XSIAM, Cortex Cloud Posture Security, Cortex Cloud, Cortex Cloud Runtime Security, Cortex XDR, or Cortex AgentiX license.
* [MicrosoftGraphIdentityandAccess](https://xsoar.pan.dev/docs/reference/integrations/microsoft-graph-identityand-access): Use the Entra ID Identity And Access integration to manage roles and members (formerly Azure Active Directory Identity And Access). This connector is available with any active Cortex XSIAM, Cortex Cloud Posture Security, Cortex Cloud, Cortex Cloud Runtime Security, Cortex XDR, or Cortex AgentiX license.

[/only]

[shared B0025]
