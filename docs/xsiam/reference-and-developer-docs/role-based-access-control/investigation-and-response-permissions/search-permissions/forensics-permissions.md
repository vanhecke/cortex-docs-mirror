# Forensics permissions

Path: Cortex XSIAM Documentation > Reference and developer docs > Role-Based Access Control > Investigation and Response permissions > Search permissions > Forensics permissions
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/reference-and-developer-docs/role-based-access-control/investigation-and-response-permissions/search-permissions/forensics-permissions
Products: cortex-xsiam
Summary: Manage access to Cortex XSIAM forensic investigations, collections, and threat hunts.
Controls access to Forensics (**Investigation & Response** → **Forensics**). Forensic investigations streamline your case response, data collection, threat hunting, and analysis of your endpoints.

> **Note:** ### Notice
>
> **Note:** You need the Forensics add-on to view Forensic investigations.

For more information, see [Forensic investigations](../../../../detect-investigate-and-respond-to-threats/investigation-and-response/forensics.md).

- None: Users cannot see forensic artifacts or trigger new collections. — 
- View: SOC Tier-1 Analyst: View forensics data for context, but cannot initiate collections.
- View: SOC Tier-2 Analyst: View forensics data and escalate to Tier-3 for collections.
- View: Security Engineer: View forensics for understanding data as not the primary function.
- View/Edit: SOC Tier-3 Analyst: Full forensics capabilities, including triage and hunt.
- View/Edit: Threat Hunter: Full forensics for deep-dive investigations.

**Required and recommended Permissions**

Consider adding the following permissions:

| Permission | Permission Level | Reason |
| --- | --- | --- |
| Agent Administrations | View | Forensics displays endpoint data extensively. Without this, endpoint information within forensics investigations will fail to load or show errors. Required. |
| Query Center | View | Strongly recommended to run queries on the host data. |
| Cases & Issues | View | Strongly recommended to view issues associated with forensic investigations. |
