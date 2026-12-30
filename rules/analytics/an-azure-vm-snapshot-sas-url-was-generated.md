# An Azure VM snapshot SAS URL was generated

ID: analytics/an-azure-vm-snapshot-sas-url-was-generated
Severity: Informational
Type: analytics_bioc
MITRE: Transfer Data to Cloud Account (T1537)
Tactics: Exfiltration (TA0010)
Data sources: Azure Audit Log
Modules: Cloud
Tags: Data Detection & Response, Cloud Data Asset Exfiltration

An identity generated a SAS URL for an Azure VM snapshot. SAS URLs allow others to download or export the snapshot.

## Goal

Exfiltrate the VM disk image to access sensitive data stored on the disk.

## Response

Verify if the identity is authorized to generate SAS URLs for VM snapshots. Check if the snapshot export aligns with scheduled maintenance or backup procedures. Review further actions performed by the identity to see if the snapshot was downloaded or accessed. Check whether the identity has generated SAS URLs for other Azure VM snapshots.

## Variation 1: An identity generated a SAS URL for an Azure VM snapshot with unusual characteristics

Name: An identity generated a SAS URL for an Azure VM snapshot with unusual characteristics
Severity: Low
