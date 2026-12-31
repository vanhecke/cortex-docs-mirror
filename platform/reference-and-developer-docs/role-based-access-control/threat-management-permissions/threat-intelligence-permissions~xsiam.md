# Threat Intelligence permissions
> Configure Threat Intelligence permissions in Cortex
Applies to: XSIAM AGENTIX
Other versions: XDR `threat-intelligence-permissions.md`
src: cortex-xsiam/reference-and-developer-docs/role-based-access-control/threat-management-permissions/threat-intelligence-permissions, cortex-agentix/configure-cortex-agentix/users-and-roles-management/roles-management/role-permissions-by-component/threat-management-permissions/threat-intelligence-permissions

[only XSIAM]

Located under **Threat Management** → **Threat Intelligence**, these permissions govern how your organization interacts with indicators (IPs, URLs, Domains, Hashes) and intelligence feeds. It allows you to transform raw data from sources like Unit 42 or AlienVault into actionable security logic.

[/only]

[only AGENTIX]

Located under **Threat Management** → **Threat Intelligence** → **Indicators**, these permissions govern how your organization interacts with indicators (IPs, URLs, Domains, Hashes) and intelligence feeds. It allows you to transform raw data from sources like Unit 42 or AlienVault into actionable security logic.

[/only]

**Note:**
### Notice

[only XSIAM]

The Extended Threat Intelligence feature requires the Cortex XSIAM Premium license or another XSIAM license with the Extended Threat Intelligence (XTI) add-on.

[/only]

[only AGENTIX]

The Extended Threat Intelligence (XTI) feature requires the Cortex Agentix Enterprise license, which includes Extended Threat Intelligence (XTI).

[/only]

The Threat Intelligence Management (TIM) requires the Threat Intelligence Management (TIM) license.

[only XSIAM]

For more information, see [Extended Threat Intelligence](../../../detect-investigate-and-respond-to-threats/threat-management/extended-threat-intelligence~xsiam.md) if you are using XTI, or [Threat Intel Management](../../../detect-investigate-and-respond-to-threats/threat-management/threat-intel-management.md) if you are using TIM.

[/only]

[only AGENTIX]

For more information, see [Extended Threat Intelligence](../../../detect-investigate-and-respond-to-threats/threat-management/extended-threat-intelligence~xsiam.md) or [Threat Intel Management](../../../detect-investigate-and-respond-to-threats/threat-intel-management.md).

[/only]

| Component | Description | Roles Example |
|---|---|---|
| None | In TIM, no access to the Indicators page.
In XTI, no access to the Indicators, Threat Intel Library, or Threat Intel Dashboard pages.
| |
| View | In TIM, users can search the indicator database and view reputation scores.
In XTI, users can search the Threat Intel Library, the Indicator database, and Threat Intel Dashboard.
| SOC Tier-1 analysts: View threat intelligence context for investigations. |
| View/Edit | In TIM, full control to manage indicator rules, manually override reputation scores, and configure intelligence feeds. In XTI, full control to manage indicators and indicator rules.
|

- SOC Tier-2 and 3 Analysts: Enables creating and editing indicators discovered during investigations, adding context to IOCs, and enriching case artifacts with threat intelligence data.

- Threat Hunter: Enables researching threat actors and campaigns, creating indicators from hunting discoveries, enriching IOCs with contextual data, and documenting threat intelligence findings.

- Security Engineer: Enables integrating threat intel into detection rules, testing indicator-based detections, managing IOC feeds for rule development, and validating threat intel data quality.

|

**Required and recommended permissions**

Consider adding the following permissions:

[only XSIAM]

| Permission | Permission level | Reason |
|---|---|---|
| Cases & Issues | View | Strongly recommended. Indicator enrichment data appears in case artifacts, and editing indicators from case context requires case access. |
| Detection Rules | View/Edit | Strongly Recommended. Enables creating indicator or IOC rules directly from indicators. |
| Allow/Block List | Checked | Strongly recommended. Add to Block List is a primary action on indicators. |
| EDL | View | Strongly recommended. Add to EDL is a primary action on IP/domain indicators. |
| Query Center | View/Edit | Enables investigating indicator matches via XQL queries. Essential for validating indicator impact before creating rules or blocking. |
| Threat Intel (under Integration Permissions) | View/Edit | Recommended for configuring VirusTotal API keys for indicator enrichment. |
| Exclusion List | View/Edit | Recommended to manage indicator exclusions. Useful for managing false positive indicators. |
| Integrations | View | Recommended. TIM feed integrations are configured under Integrations. Viewing integrations helps understand which threat intel feeds are active and contributing indicators. |

[/only]

[only AGENTIX]

| Permission | Permission level | Reason |
|---|---|---|
| Cases & Issues | View | Strongly recommended. Indicator enrichment data appears in case artifacts, and editing indicators from case context requires case access. |
| Query Center | View/Edit | Enables investigating indicator matches via XQL queries. Essential for validating indicator impact before creating rules or blocking. |
| Threat Intel (under Integration Permissions) | View/Edit | Recommended for configuring VirusTotal API keys for indicator enrichment. |
| Integrations | View | Recommended. TIM feed integrations are configured under Integrations. Viewing integrations helps understand which threat intel feeds are active and contributing indicators. |

[/only]
