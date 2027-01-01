---
description: >-
  Review the Microsoft Azure permissions that Cortex Cloud uses for serverless
  scans in an outpost, organized by role.
tags:
  - cortex-cloud-runtime
  - cortex-cloud
---

# Serverless permissions

Serverless permissions let the outpost scan your serverless functions. The scanner stores the scan results in the outpost, and Cortex Cloud collects them from there.

The following table lists the roles that serverless scanning uses:

| Role or policy                                                                            | Description                                                                                                                                  | Created           |
| ----------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- | ----------------- |
| [Storage Blob Data Contributor (Built-in role)](serverless/storage-blob-data-contributor) | Lets the serverless scanner read scan input and write scan results. Can read and write blobs only in the outpost's communication containers. | For every outpost |
