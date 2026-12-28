---
description: >-
  Use Cortex XDR remediation actions to restore files, scan endpoints, isolate
  devices, and automate recovery workflows.
tags:
  - cortex-xdr
---

# Remediation actions

After you contain a threat, use the following actions to clean up and recover.

| Action                           | Description                                                                                                                                                                                                                                                                                                     |
| -------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Restore quarantined files        | Restore a file, or all files with the same SHA256, from **Action Center** → **File Quarantine**. See [Manage quarantined files](https://cortex-docs.paloaltonetworks.com/cortex-xdr-5.x/detect-investigate-and-respond-to-threats/investigate-and-respond-to-cases/investigate-files/manage-quarantined-files). |
| Scan for malware                 | Run an on-demand scan. See [Scan an endpoint for malware](https://cortex-docs.paloaltonetworks.com/cortex-xdr-5.x/detect-investigate-and-respond-to-threats/investigate-and-respond-to-cases/investigate-endpoints/scan-an-endpoint-for-malware).                                                               |
| Run scripts                      | Run a predefined or custom script on one or many endpoints.                                                                                                                                                                                                                                                     |
| Un-isolate                       | Restore network access after remediation.                                                                                                                                                                                                                                                                       |
| Remediation suggestions          | Where supported, review suggested actions to delete, restore, or rename files, revert registry values, and terminate processes or causality chains.                                                                                                                                                             |
| Block indicators                 | Add hashes to the block list. Add IP addresses and domains to an external dynamic list (EDL) for your firewalls.                                                                                                                                                                                                |
| Identity and third-party actions | Disable users, reset passwords, block senders, or open tickets using Marketplace integrations and playbooks.                                                                                                                                                                                                    |

### Automated remediation and failure handling

When you run remediation from a playbook, configure error handling on each task: retries, **Stop**, **Continue**, or **Continue on error path**. Use an error path to run undo steps, notify an analyst, or open a ticket. Actions on external systems through APIs aren't rolled back automatically, so build the reverse action into your error path where needed. See [Configure script error handling in a playbook](https://cortex-docs.paloaltonetworks.com/cortex-xdr-5.x/detect-investigate-and-respond-to-threats/investigate-and-respond-to-cases/automation/playbooks/build-your-playbook/configure-script-error-handling-in-a-playbook).

Who can run each action depends on the user's response permissions.
