# Object with insecure permissions
Sev: Informational
Type: Finding
Cat: (uncategorized)
Module: ITDR
Assets: AD_CERTIFICATE_TEMPLATE; AD_CONTAINER; AD_GROUP; AD_GROUP_POLICY_OBJECT; AD_MACHINE_ACCOUNT; AD_ORGANIZATIONAL_UNIT; AD_SERVICE_ACCOUNT; AD_USER
Clouds: ON_PREM
FID: 90000028
FType: Object with insecure permissions
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/object-with-insecure-permissions

## Description

Identifies Active Directory objects that have dangerous permissions granted to non-privileged identities. Captures and aggregates risky ACEs on sensitive objects such as Domain Controllers, privileged users, certificate templates, GPOs, and organizational units.
