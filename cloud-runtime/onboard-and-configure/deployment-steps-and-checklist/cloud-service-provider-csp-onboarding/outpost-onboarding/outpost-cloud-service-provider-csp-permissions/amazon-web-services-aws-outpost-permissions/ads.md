---
description: >-
  Review the AWS permissions that Cortex Cloud uses for ADS scans in an outpost,
  organized by policy.
tags:
  - cortex-cloud-runtime
  - cortex-cloud
---

# Agentless Disk Scanning (ADS) permissions

ADS permissions let the outpost scan the disks of your workloads without an agent. Cortex Cloud creates temporary volumes for the scan, attaches them to a scanner VM, and deletes them after the scan.

The following table lists the policies that ADS uses:

| Role or policy                                                                  | Description                                                                                          | Created           |
| ------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ----------------- |
| [Main outpost role EC2 policy (saas-role-policy-ec2)](ads/saas-role-policy-ec2) | Lets Cortex Cloud create, attach, and delete the temporary volumes for scans in the outpost account. | For every outpost |
