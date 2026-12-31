# Third-Party SA provides a path to data destruction in storage bucket
Sev: High
Type: Graph
Module: PLATFORM
Clouds: AWS; AZURE; GCP
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-graph-based-rules/graph-rules-by-name/third-party-sa-provides-a-path-to-data-destruction-in-storage-bucket

## Description

A service account that can be impersonated by a third-party vendor provides a path to data destruction in a storage bucket.

## Remediation

Restrict the vendor's ability to impersonate the service account. Tighten the permissions on the storage bucket and apply least-privilege.
