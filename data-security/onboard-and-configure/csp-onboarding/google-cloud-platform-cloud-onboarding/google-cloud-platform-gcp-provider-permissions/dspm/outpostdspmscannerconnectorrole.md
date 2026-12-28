---
description: >-
  Review the Google Cloud Platform (GCP) permissions that Cortex Data Security
  requests for the OutpostDSPMScannerConnectorRole role in the DSPM capability.
tags:
  - cortex-data-security
---

# OutpostDSPMScannerConnectorRole

The following table lists the permissions in the `OutpostDSPMScannerConnectorRole` role and their purposes:

| Permission               | Purpose                                                                                                                                                                                                                                                                                                                                                                                                    |
| ------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| bigtable.instances.get   | Retrieve Bigtable instance metadata from the Outpost scanner runner. Cortex Data Security grants this permission to the scanner service account (impersonated via the DSPM scanner service account) so that the off-host scanner can locate the target instance before reading rows for data classification, without granting the scanner direct access to the broader Cortex Data Security platform role. |
| bigtable.tables.get      | Retrieve Bigtable table metadata (schema, column families) from the Outpost scanner runner. Cortex Data Security uses this on the scanner-side service account so that table layout can be inspected immediately before row reads, keeping the role surface area of the platform service account smaller.                                                                                                  |
| bigtable.tables.readRows | Read row data from Bigtable tables for sensitive-data classification. Cortex Data Security grants this permission to the Outpost scanner-side service account only, so that the production-data read path is isolated from the connector / control-plane service account.                                                                                                                                  |
