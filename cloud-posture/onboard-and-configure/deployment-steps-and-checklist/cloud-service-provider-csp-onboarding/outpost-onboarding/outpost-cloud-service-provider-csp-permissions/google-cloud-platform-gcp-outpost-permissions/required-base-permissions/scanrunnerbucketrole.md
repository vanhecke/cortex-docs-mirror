---
description: >-
  Review the Google Cloud Platform (GCP) outpost permissions that Cortex Cloud
  requests for the scanRunnerBucketRole role in the Required base permissions
  module.
tags:
  - cortex-cloud-posture
  - cortex-cloud
---

# scanRunnerBucketRole

The following GCP permissions are granted by the `scanRunnerBucketRole` role.

| Permission               | Description                                                                                                                                                   |
| ------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `storage.objects.create` | Create or upload objects. This allows the scanner to write scan results, logs, or other artifacts to the designated communication or customer-data buckets.   |
| `storage.objects.delete` | Delete objects. This is used to remove temporary files, logs, or scan results from the artifact bucket once they have been processed or are no longer needed. |
| `storage.objects.list`   | List objects. This allows the DSPM service to list objects written by GCP managed services to the customer-data bucket, facilitating data discovery.          |
