# Threat Intelligence permissions

Path: Cortex XDR Documentation > Reference and developer docs > Role-Based Access Control > Threat Management permissions > Threat Intelligence permissions
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/reference-and-developer-docs/role-based-access-control/threat-management-permissions/threat-intelligence-permissions
Products: cortex-xdr
Summary: Configure permissions for Threat Intelligence.
Located under **Threat Management** → **Threat Intelligence**, these permissions govern how your organization interacts with indicators (IPs, URLs, Domains, Hashes) and intelligence feeds. It allows you to transform raw data from sources like Unit 42 or AlienVault into actionable security logic.

> **Note:** This feature requires the Extended Threat Intelligence (XTI) security add-on.

For more information, see [Extended Threat Intelligence](../../../detect-investigate-and-respond-to-threats/threat-management/extended-threat-intelligence.md).

| Component | Description |
| --- | --- |
| None | No access to the Threat Intel Library, Indicators and Threat Intel Dashboard. |
| View | Users can search the Threat Intel Library and Indicators, and view the Threat Intel Dashboard. |
| View/Edit | Full control to manage indicators and indicator rules. |

**Required and recommended permissions**

Consider adding the following permissions:

| Permission | Permission level | Reason |
| --- | --- | --- |
| Cases & Issues | View | Strongly recommended. Indicator enrichment data appears in case artifacts, and editing indicators from case context requires case access. |
| Detection Rules | View/Edit | Strongly Recommended. Enables creating indicator rules directly from indicators. |
| Query Center | View/Edit | Enables investigating indicators via XQL queries. Essential for validating indicator impact before creating rules or blocking. |
