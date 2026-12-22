---
description: >-
  Review the Google Cloud Platform (GCP) permissions that Cortex XSIAM requests
  for the OutpostRegistryScannerConnectorRole role in the Registry Scan
  capability.
tags:
  - cortex-xsiam
---

# OutpostRegistryScannerConnectorRole

This role contains a single permission, which applies only to Artifact Registry repositories within that scope.

| Permission                                      | Purpose                                                                                                                                                                                                                                                                           |
| ----------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| artifactregistry.repositories.downloadArtifacts | Download artifacts (container images, packages) from Artifact Registry repositories. Cortex XSIAM uses this permission to pull container images for security scanning, enabling vulnerability detection and compliance assessment of container workloads stored in your registry. |
