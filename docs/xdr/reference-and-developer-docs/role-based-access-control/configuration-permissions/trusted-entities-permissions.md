# Trusted Entities permissions

Path: Cortex XDR Documentation > Reference and developer docs > Role-Based Access Control > Configuration permissions > Trusted Entities permissions
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/reference-and-developer-docs/role-based-access-control/configuration-permissions/trusted-entities-permissions
Products: cortex-xdr
Summary: Manage access to Cloud Identity Security trusted domains and trusted users in Cortex XDR.
Controls access to trusted entities: the external domains and users that Cortex XDR treats as trusted. When Cortex XDR discovers an external identity, it checks the identity against these lists and marks it as **Trusted** or **Untrusted**, so that only untrusted sharing and access are highlighted.

Users manage trusted entities by going to **Settings** → **Configurations** → **Identity Configuration** → **Trusted Entities**. The page has two lists, **Allowed Domains** and **Allowed Users**.

> **Note:** **Applies to:** Cloud Identity Security only. Requires a Cloud Posture Security or Cloud Runtime Security license.

For more information, see Configure Cloud Identity Security.

- None: No access to trusted entities. The **Trusted Entities** page is hidden. — Users who don't work with Cloud Identity Security.
- View: SOC Tier-1, 2, and 3 Analysts: Check whether an external identity is trusted during triage and investigation.
- View: Threat Hunter: Understand which external domains and users are excluded from untrusted access findings.
- View/Edit: All View capabilities, plus adding, editing, and deleting trusted domains and trusted users. You can add up to 1,000 trusted domains and 1,000 trusted users. — Security Engineer: Maintain the trusted domains and trusted users lists.

**Predefined user roles**

* **Identity Security Administrator:** View/Edit.
* **Identity Security Viewer:** View.

> **Note:** The ITDR built-in roles (Identity Security Runtime Administrator and Identity Security Runtime Viewer) don't include this permission.

#### Required and recommended permissions

Trusted entities affect how Cloud Identity Security classifies identities and access. Consider adding these permissions:

| Permission | Permission Level | Reason |
| --- | --- | --- |
| Identity Security | View | Recommended. Lets users see the external identities and access that trusted entities apply to. |
| Cases & Issues | View | Recommended. Lets users review the identity issues raised for untrusted external access. |
| Audit | View | Recommended to track changes to the trusted entities lists. |
