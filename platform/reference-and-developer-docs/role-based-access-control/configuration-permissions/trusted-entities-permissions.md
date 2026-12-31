# Trusted Entities permissions
> Manage access to Cloud Identity Security trusted domains and trusted users in Cortex.
Applies to: XSIAM XDR
src: cortex-xsiam/reference-and-developer-docs/role-based-access-control/configuration-permissions/trusted-entities-permissions, cortex-xdr/reference-and-developer-docs/role-based-access-control/configuration-permissions/trusted-entities-permissions

Controls access to trusted entities: the external domains and users that Cortex treats as trusted. When Cortex discovers an external identity, it checks the identity against these lists and marks it as **Trusted** or **Untrusted**, so that only untrusted sharing and access are highlighted.

Users manage trusted entities by going to **Settings** → **Configurations** → **Identity Configuration** → **Trusted Entities**. The page has two lists, **Allowed Domains** and **Allowed Users**.

[only XSIAM]

**Note:**
**Applies to:** Cloud Identity Security only. Requires a Cloud Posture Security, Cloud Runtime Security, or Cortex XSIAM Premium license.

[/only]

[only XDR]

**Note:**
**Applies to:** Cloud Identity Security only. Requires a Cloud Posture Security or Cloud Runtime Security license.

[/only]

For more information, see [Configure Cloud Identity Security](../../../cloud-security/cortex-cloud-identity-security/configure-cortex-cloud-identity-security.md).

| Permission | Description | Roles Example |
|---|---|---|
| None | No access to trusted entities. The **Trusted Entities** page is hidden. | Users who don't work with Cloud Identity Security. |
| View | Read-only access to the **Allowed Domains** and **Allowed Users** lists. Users can't add, edit, or delete entries. |

- SOC Tier-1, 2, and 3 Analysts: Check whether an external identity is trusted during triage and investigation.

- Threat Hunter: Understand which external domains and users are excluded from untrusted access findings.

|
| View/Edit | All View capabilities, plus adding, editing, and deleting trusted domains and trusted users. You can add up to 1,000 trusted domains and 1,000 trusted users. | Security Engineer: Maintain the trusted domains and trusted users lists. |

**Predefined user roles**

* **Identity Security Administrator:** View/Edit.
* **Identity Security Viewer:** View.

**Note:**
The ITDR built-in roles (Identity Security Runtime Administrator and Identity Security Runtime Viewer) don't include this permission.

#### Required and recommended permissions

Trusted entities affect how Cloud Identity Security classifies identities and access. Consider adding these permissions:

| Permission | Permission Level | Reason |
|---|---|---|
| Identity Security | View | Recommended. Lets users see the external identities and access that trusted entities apply to. |
| Cases & Issues | View | Recommended. Lets users review the identity issues raised for untrusted external access. |
| Audit | View | Recommended to track changes to the trusted entities lists. |
