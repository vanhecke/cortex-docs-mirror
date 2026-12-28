---
description: >-
  Review the Google Cloud Platform (GCP) permissions that Cortex Data Security
  requests for the OutpostServerlessScannerConnectorRole role in the Serverless
  Scan capability.
tags:
  - cortex-data-security
---

# OutpostServerlessScannerConnectorRole

Each permission for this role applies only to the Cloud Functions and Cloud Storage objects within that scope.

| Permission                             | Purpose                                                                                                                                                                                              |
| -------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| cloudfunctions.functions.get           | Retrieve metadata and configuration for Cloud Functions. Cortex Data Security uses this permission to obtain function details such as runtime, memory, and timeout for serverless security scanning. |
| cloudfunctions.functions.sourceCodeGet | Retrieve the source code of a Cloud Function. Cortex Data Security uses this permission to download and inspect function code for vulnerabilities and misconfigurations during serverless scanning.  |
| storage.objects.get                    | Retrieve data from Cloud Storage objects. Cortex Data Security uses this permission to download function deployment packages and source code stored in buckets for security analysis.                |
