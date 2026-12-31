# Third-Party SA provides a path to a secret hosted on a cloud data store
Sev: High
Type: Graph
Module: PLATFORM
Clouds: AWS; AZURE; GCP
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-graph-based-rules/graph-rules-by-name/third-party-sa-provides-a-path-to-a-secret-hosted-on-a-cloud-data-store

## Description

A developer secret is stored in plain text on a cloud data store that a service account which can be impersonated by a third-party vendor can access. The secret is exposed to the vendor, and to anyone who gains the vendor's access.

## Remediation

Remove the secret from the data store and rotate it, since it should be treated as compromised. Store secrets in a secrets manager instead of in plain text. Then review the vendor's ability to impersonate the service account, and tighten the permissions on the data store applying least-privilege.
