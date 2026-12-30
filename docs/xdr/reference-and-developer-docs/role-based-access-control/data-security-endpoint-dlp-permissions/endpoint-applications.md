# Endpoint Applications

Path: Cortex XDR Documentation > Reference and developer docs > Role-Based Access Control > Data Security - Endpoint DLP permissions > Endpoint Applications
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/reference-and-developer-docs/role-based-access-control/data-security-endpoint-dlp-permissions/endpoint-applications
Products: cortex-xdr
Summary: Configure permissions for endpoint applications.
Endpoint Applications is a catalog of applications that can be referenced in Data-in-motion Rules. It includes predefined applications (web applications, local file-sharing applications, cloud storage applications, USB devices) and allows creation of custom local and web applications. Each application entry defines process names, URLs/domains, and application type that the DLP engine uses to identify data movement channels.

For more information, see Create endpoint applications.

Users access Endpoint Applications by going to **Modules** → **Data Security** → **Endpoint Data-in-Motion Rules** → **Endpoint Applications**.

> **Warning:** ### Caution
>
> **Warning:** Predefined (system) applications cannot be edited or deleted regardless of permissions.

- None: SOC Tier-1 Analyst: Application catalog management is outside the Tier-1 scope.
- None: IT Admin: Application catalog management is outside the IT infrastructure administration scope.
- View: SOC Tier-2 and 3 Analysts: May need to review application definitions when investigating DLP issues.
- View: Threat Hunter: May need to understand monitored applications for threat hunting context.
- View/Edit: Security Engineer: Responsible for defining custom applications for DLP rule targeting.
- View/Edit: Security Admin: Full administrative access to all DLP configurations.

**Required and recommended permissions**

Endpoint Applications act as the building blocks for your DLP rules. To effectively manage the application catalog, administrators must understand how these applications are grouped and enforced.

| Permission | Permission Level | Reason |
| --- | --- | --- |
| Endpoint Application Groups | View | Strongly recommended. Groups contain applications; viewing the application catalog helps when managing groups. |
| Data-in-Motion Rules | View | Strongly Recommended. DLP rules directly reference the applications defined in this catalog. Viewing these rules provides essential context on where and how specific applications are actively being monitored or blocked. |
