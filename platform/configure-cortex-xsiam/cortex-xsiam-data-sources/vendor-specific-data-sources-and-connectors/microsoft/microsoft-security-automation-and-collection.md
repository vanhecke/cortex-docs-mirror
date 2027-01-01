# Microsoft Security Automation and Collection
> Use Microsoft Security Automation and Collection data with Cortex.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT AGENTIX
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/vendor-specific-data-sources-and-connectors/microsoft/microsoft-security-automation-and-collection, cortex-xdr/configure-cortex-xdr/cortex-xdr-data-sources/vendor-specific-data-sources/microsoft/microsoft-security-automation-and-collection, cortex-cloud-posture-management/cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/microsoft/microsoft-security-automation-and-collection, cortex-cloud-runtime-security/cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/microsoft/microsoft-security-automation-and-collection, cortex-agentix/configure-cortex-agentix/cortex-agentix-data-sources-and-connectors/vendor-specific-data-sources-and-connectors/microsoft/microsoft-security-automation-and-collection

**Warning:**
**Important**

[only XSIAM XDR AGENTIX]

[shared B0037]

[/only]

[only CLOUD-PM CLOUD-RT]

[shared B0038]

[/only]

Integrate with Microsoft products.

[shared B0024]

[only XSIAM]

* [Azure Security Center v2](https://xsoar.pan.dev/docs/reference/integrations/azure-security-center-v2): Unified security management and advanced threat protection across hybrid cloud workloads. This sub-capability is available with any active Cortex XSIAM or Cortex AgentiX license.
* [Azure Sentinel](https://xsoar.pan.dev/docs/reference/integrations/azure-sentinel): Microsoft Sentinel is a scalable, cloud-native solution that provides: Security information and event management (SIEM) Security orchestration, automation, and response (SOAR). This sub-capability is available with any active Cortex XSIAM or Cortex AgentiX license.
* [Microsoft 365 Defender](https://xsoar.pan.dev/docs/reference/integrations/microsoft-365-defender): Microsoft 365 Defender is a unified pre- and post-breach enterprise defense suite that natively coordinates detection, prevention, investigation, and response across endpoints, identities, email, and applications to provide integrated protection against sophisticated attacks. This sub-capability is available with any active Cortex XSIAM, Cortex Cloud, Cortex Cloud Runtime Security, Cortex XDR, or Cortex AgentiX license.
* [Microsoft Defender Advanced Threat Protection](https://xsoar.pan.dev/docs/reference/integrations/microsoft-defender-advanced-threat-protection): Microsoft Defender for Endpoint (previously Microsoft Defender Advanced Threat Protection (ATP)) is a unified platform for preventative protection, post-breach detection, automated investigation, and response. This sub-capability is available with any active Cortex XSIAM or Cortex AgentiX license.
* [Microsoft Defender for Cloud Apps Event Collector](https://xsoar.pan.dev/docs/reference/integrations/microsoft-defender-for-cloud-apps-event-collector): This sub-capability is available with any active Cortex XSIAM license.
* [Microsoft Defender for Cloud Event Collector](https://xsoar.pan.dev/docs/reference/integrations/microsoft-defender-for-cloud-event-collector): XSIAM collector for Microsoft Defender for Cloud alerts. This sub-capability is available with any active Cortex XSIAM license.
* [Microsoft Graph](https://xsoar.pan.dev/docs/reference/integrations/microsoft-graph): This sub-capability is available with any active Cortex XSIAM, Cortex Cloud Posture Security, Cortex Cloud, Cortex Cloud Runtime Security, Cortex XDR, or Cortex AgentiX license.
* [MicrosoftCloudAppSecurity](https://xsoar.pan.dev/docs/reference/integrations/microsoft-cloud-app-security): Microsoft Cloud App Security is a multimode Cloud Access Security Broker (CASB). It provides rich visibility, control over data travel, and sophisticated analytics to identify and combat cyber threats across all your cloud services. Use the integration to view and resolve alerts, view activities, view files, and view user accounts. This sub-capability is available with any active Cortex XSIAM or Cortex AgentiX license.
* [MicrosoftDefenderThreatIntelligence](https://xsoar.pan.dev/docs/reference/integrations/microsoft-defender-threat-intelligence): Use the Microsoft Defender Threat Intelligence integration to query enriched threat intelligence data such as articles, threat actor profiles, WHOIS records, and host-related infrastructure. This sub-capability is available with any active Cortex XSIAM or Cortex AgentiX license.
* [O365 Defender SafeLinks](https://xsoar.pan.dev/docs/reference/integrations/o365-defender-safe-links): Provides URL scanning and rewriting of inbound email messages in mail flow, and time-of-click verification of URLs and links in email messages and other locations. This sub-capability is available with any active Cortex XSIAM, Cortex Cloud, Cortex Cloud Runtime Security, Cortex XDR, or Cortex AgentiX license.

[/only]

[only XDR CLOUD-RT]

* [Microsoft 365 Defender](https://xsoar.pan.dev/docs/reference/integrations/microsoft-365-defender): Microsoft 365 Defender is a unified pre- and post-breach enterprise defense suite that natively coordinates detection, prevention, investigation, and response across endpoints, identities, email, and applications to provide integrated protection against sophisticated attacks. This sub-capability is available with any active Cortex, or Cortex license.
* [Microsoft Graph](https://xsoar.pan.dev/docs/reference/integrations/microsoft-graph): This sub-capability is available with any active Cortex Posture Security, Cortex, or Cortex license.
* [O365 Defender SafeLinks](https://xsoar.pan.dev/docs/reference/integrations/o365-defender-safe-links): Provides URL scanning and rewriting of inbound email messages in mail flow, and time-of-click verification of URLs and links in email messages and other locations. This sub-capability is available with any active Cortex, or Cortex license.

[/only]

[only CLOUD-PM]

* [Microsoft 365 Defender](https://xsoar.pan.dev/docs/reference/integrations/microsoft-365-defender): Microsoft 365 Defender is a unified pre- and post-breach enterprise defense suite that natively coordinates detection, prevention, investigation, and response across endpoints, identities, email, and applications to provide integrated protection against sophisticated attacks. This connector is available with any active Cortex XSIAM, Cortex Cloud, Cortex Cloud Runtime Security, Cortex XDR, or Cortex AgentiX license.
* [Microsoft Graph](https://xsoar.pan.dev/docs/reference/integrations/microsoft-graph): This connector is available with any active Cortex XSIAM, Cortex Cloud Posture Security, Cortex Cloud, Cortex Cloud Runtime Security, Cortex XDR, or Cortex AgentiX license.
* [O365 Defender SafeLinks](https://xsoar.pan.dev/docs/reference/integrations/o365-defender-safe-links): Provides URL scanning and rewriting of inbound email messages in mail flow, and time-of-click verification of URLs and links in email messages and other locations. This connector is available with any active Cortex XSIAM, Cortex Cloud, Cortex Cloud Runtime Security, Cortex XDR, or Cortex AgentiX license.

[/only]

[only AGENTIX]

* [Azure Security Center v2](https://xsoar.pan.dev/docs/reference/integrations/azure-security-center-v2): Unified security management and advanced threat protection across hybrid cloud workloads. This connector is available with any active Cortex XSIAM or Cortex AgentiX license.
* [Azure Sentinel](https://xsoar.pan.dev/docs/reference/integrations/azure-sentinel): Microsoft Sentinel is a scalable, cloud-native solution that provides: Security information and event management (SIEM) Security orchestration, automation, and response (SOAR). This connector is available with any active Cortex XSIAM or Cortex AgentiX license.
* [Microsoft 365 Defender](https://xsoar.pan.dev/docs/reference/integrations/microsoft-365-defender): Microsoft 365 Defender is a unified pre- and post-breach enterprise defense suite that natively coordinates detection, prevention, investigation, and response across endpoints, identities, email, and applications to provide integrated protection against sophisticated attacks. This connector is available with any active Cortex XSIAM, Cortex Cloud, Cortex Cloud Runtime Security, Cortex XDR, or Cortex AgentiX license.
* [Microsoft Defender Advanced Threat Protection](https://xsoar.pan.dev/docs/reference/integrations/microsoft-defender-advanced-threat-protection): Microsoft Defender for Endpoint (previously Microsoft Defender Advanced Threat Protection (ATP)) is a unified platform for preventative protection, post-breach detection, automated investigation, and response. This connector is available with any active Cortex XSIAM or Cortex AgentiX license.
* [Microsoft Graph](https://xsoar.pan.dev/docs/reference/integrations/microsoft-graph): This connector is available with any active Cortex XSIAM, Cortex Cloud Posture Security, Cortex Cloud, Cortex Cloud Runtime Security, Cortex XDR, or Cortex AgentiX license.
* [MicrosoftCloudAppSecurity](https://xsoar.pan.dev/docs/reference/integrations/microsoft-cloud-app-security): Microsoft Cloud App Security is a multimode Cloud Access Security Broker (CASB). It provides rich visibility, control over data travel, and sophisticated analytics to identify and combat cyber threats across all your cloud services. Use the integration to view and resolve alerts, view activities, view files, and view user accounts. This connector is available with any active Cortex XSIAM or Cortex AgentiX license.
* [MicrosoftDefenderThreatIntelligence](https://xsoar.pan.dev/docs/reference/integrations/microsoft-defender-threat-intelligence): Use the Microsoft Defender Threat Intelligence integration to query enriched threat intelligence data such as articles, threat actor profiles, WHOIS records, and host-related infrastructure. This connector is available with any active Cortex XSIAM or Cortex AgentiX license.
* [O365 Defender SafeLinks](https://xsoar.pan.dev/docs/reference/integrations/o365-defender-safe-links): Provides URL scanning and rewriting of inbound email messages in mail flow, and time-of-click verification of URLs and links in email messages and other locations. This connector is available with any active Cortex XSIAM, Cortex Cloud, Cortex Cloud Runtime Security, Cortex XDR, or Cortex AgentiX license.

[/only]

[shared B0025]
