# Publicly impersonatable SA provides a path to account takeover via impersonation of admin SA
Sev: Critical
Type: Graph
Module: PLATFORM
Clouds: AWS; AZURE; GCP
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-graph-based-rules/graph-rules-by-name/publicly-impersonatable-sa-provides-a-path-to-account-takeover-via-impersonation-of-admin-sa

## Description

A service account that can be impersonated by everyone provides a path to account takeover by impersonating a service account that has administrative permissions.

## Remediation

Restrict who can impersonate the service account. Remove the ability to impersonate the privileged service account or reduce the service account's permissions.
