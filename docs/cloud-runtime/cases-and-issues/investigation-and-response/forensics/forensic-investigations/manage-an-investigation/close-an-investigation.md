# Close an investigation

Path: Cortex Cloud Runtime Security > Cases and issues > Investigation and response > Forensics > Forensic investigations > Manage an investigation > Close an investigation
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/cases-and-issues/investigation-and-response/forensics/forensic-investigations/manage-an-investigation/close-an-investigation
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/detect-investigate-and-respond-to-threats/investigate-and-respond-to-cases/forensics/forensic-investigations/manage-an-investigation/close-an-investigation
Applies to: Cortex Cloud, Cortex XDR
Products: cortex-cloud, cortex-cloud-runtime
Summary: Close an investigation and manage its 24-hour grace period.

Close an investigation when it is resolved or no longer needed.

> **Note:** Closing starts a 24-hour grace period. Collections are deleted after that period. You can cancel the close request before deletion.

1. In the **Forensic Investigations** table, right-click the investigation.
2. Select **Close**.
3. In **Close Investigation**, review the investigation's exported evidence collections.

The investigation status changes to **Close Pending**. The timestamp shows when the investigation expires and data is deleted.

While closure is pending, right-click the investigation to select one of these actions:

* **Edit** — Update the name, description, or user permissions.
* **Open** — Cancel the close request.
* **Permanently delete** — Delete the investigation and associated data immediately. This action cannot be canceled.

***
