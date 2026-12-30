# Alibaba Cloud disk encryption is disabled misconfiguration detected in code

ID: appsec/appsec_ali_7
Severity: Low
Tags: cortex-cloud, appsec

This rule identifies disks for which encryption is disabled. As a best practice enable disk encryption to improve data security without making changes to your business or applications. Snapshots created from encrypted disks and new disks created from these snapshots are automatically encrypted.

## Response

To mitigate this issue, ensure the encrypted attribute of the alicloud_disk resource is set to true. This enables encryption for the disk. Example: resource "alicloud_disk" "example" { ... + encrypted = true }
