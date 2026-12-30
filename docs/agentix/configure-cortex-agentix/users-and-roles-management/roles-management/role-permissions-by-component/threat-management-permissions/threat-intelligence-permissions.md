# Threat Intelligence permissions

Path: Cortex AgentiX Documentation > Configure Cortex AgentiX > Users and roles management > Roles management > Role permissions by component > Threat Management permissions > Threat Intelligence permissions
Source: https://cortex-docs.paloaltonetworks.com/cortex-agentix/configure-cortex-agentix/users-and-roles-management/roles-management/role-permissions-by-component/threat-management-permissions/threat-intelligence-permissions
Products: cortex-agentix
Summary: Configure Cortex AgentiX permissions for indicators, threat intelligence feeds, TIM, and Extended Threat Intelligence.
Located under **Threat Management** → **Threat Intelligence** → **Indicators**, these permissions govern how your organization interacts with indicators (IPs, URLs, Domains, Hashes) and intelligence feeds. It allows you to transform raw data from sources like Unit 42 or AlienVault into actionable security logic.

> **Note:** ### Notice
>
> **Note:** The Extended Threat Intelligence (XTI) feature requires the Cortex Agentix Enterprise license, which includes Extended Threat Intelligence (XTI).
>
> **Note:** The Threat Intelligence Management (TIM) requires the Threat Intelligence Management (TIM) license.

For more information, see [Extended Threat Intelligence](../../../../../detect-investigate-and-respond-to-threats/extended-threat-intelligence.md) or [Threat Intel Management](../../../../../detect-investigate-and-respond-to-threats/threat-intel-management.md).

- None: In TIM, no access to the Indicators page.
In XTI, no access to the Indicators, Threat Intel Library, or Threat Intel Dashboard pages. — 
- View: In TIM, users can search the indicator database and view reputation scores.
In XTI, users can search the Threat Intel Library, the Indicator database, and Threat Intel Dashboard. — SOC Tier-1 analysts: View threat intelligence context for investigations.
- View/Edit: SOC Tier-2 and 3 Analysts: Enables creating and editing indicators discovered during investigations, adding context to IOCs, and enriching case artifacts with threat intelligence data.
- View/Edit: Threat Hunter: Enables researching threat actors and campaigns, creating indicators from hunting discoveries, enriching IOCs with contextual data, and documenting threat intelligence findings.
- View/Edit: Security Engineer: Enables integrating threat intel into detection rules, testing indicator-based detections, managing IOC feeds for rule development, and validating threat intel data quality.

**Required and recommended permissions**

Consider adding the following permissions:

| Permission | Permission level | Reason |
| --- | --- | --- |
| Cases & Issues | View | Strongly recommended. Indicator enrichment data appears in case artifacts, and editing indicators from case context requires case access. |
| Query Center | View/Edit | Enables investigating indicator matches via XQL queries. Essential for validating indicator impact before creating rules or blocking. |
| Threat Intel (under Integration Permissions) | View/Edit | Recommended for configuring VirusTotal API keys for indicator enrichment. |
| Integrations | View | Recommended. TIM feed integrations are configured under Integrations. Viewing integrations helps understand which threat intel feeds are active and contributing indicators. |
