# Publicly impersonatable SA provides a path to data exfiltration from disk
Sev: Critical
Type: Graph
Module: PLATFORM
Clouds: AWS; AZURE; GCP
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-graph-based-rules/graph-rules-by-name/publicly-impersonatable-sa-provides-a-path-to-data-exfiltration-from-disk

## Description

A service account that can be impersonated by everyone provides a path to data exfiltration from a disk volume.

## Remediation

Restrict who can impersonate the service account. Tighten the permissions on the disk volume and apply least-privilege.
