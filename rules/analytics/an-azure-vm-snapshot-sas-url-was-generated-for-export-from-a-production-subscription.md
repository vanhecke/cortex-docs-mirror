# An Azure VM snapshot SAS URL was generated for export from a production subscription
Sev: Informational
Tactic: Exfiltration (TA0010)
Tech: Transfer Data to Cloud Account (T1537)
ReqData: Azure Audit Log
DetMods: Cloud
Tags: Data Detection & Response, Cloud Data Asset Exfiltration
ActP: 14 Days
TestP: N/A (single event)
DedupP: 1 Day
src: analytics-alerts/alerts-by-name/an-azure-vm-snapshot-sas-url-was-generated-for-export-from-a-production-subscription

## Description

A SAS URL for an Azure VM snapshot was generated. The operation was performed within a production subscription. SAS URLs allow others to download or export the snapshot.

## Attacker's goals

Exfiltrate the VM disk image to access sensitive data stored on the disk.

## Investigative actions

Verify if the identity is authorized to generate SAS URLs for VM snapshots. Check if the snapshot export aligns with scheduled maintenance or backup procedures. Review further actions performed by the identity to see if the snapshot was downloaded or accessed.
