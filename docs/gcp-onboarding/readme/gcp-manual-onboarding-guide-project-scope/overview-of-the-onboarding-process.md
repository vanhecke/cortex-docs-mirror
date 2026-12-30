# Overview of the Onboarding Process

Path: GCP Manual Onboarding > GCP Manual Onboarding Guide - Project Scope > Overview of the Onboarding Process
Source: https://cortex-docs.paloaltonetworks.com/google-cloud-platform-manual-onboarding/readme/gcp-manual-onboarding-guide-project-scope/overview-of-the-onboarding-process
Products: cortex-cloud
The following table lists every step in the procedure for manually onboarding Google Cloud Platform (GCP). Use it as a checklist to track your progress. Steps marked as **Required** must be completed for every onboarding. Optional steps depend on the Cortex security capabilities you choose to enable.

| Step | Procedure | Required? | Required for capability | Platform |
| --- | --- | --- | --- | --- |
| **Prerequisites** |  |  |  |  |
| P.1 | [Required admin GCP permissions](prerequisites.md) | Required | — | GCP |
| P.2 | [Enable necessary APIs in GCP](prerequisites.md) | Required | — | GCP |
| P.3 | [Identify and set your target project](prerequisites.md) | Required | — | GCP |
| **Phase 1** | [**Create GCP cloud instance in Cortex**](phase-1-gcp-onboarding-wizard.md) |  |  |  |
| 1.1 | [Start the GCP onboarding wizard](phase-1-gcp-onboarding-wizard.md) | Required | — | Cortex |
| 1.2 | [Download the customized identifiers file](phase-1-gcp-onboarding-wizard.md) | Required | — | Cortex |
| **Phase 2** | [**Deploy platform service account**](phase-2-platform-service-accounts.md) |  |  |  |
| 2.1 | [Create the Platform Service Account](phase-2-platform-service-accounts.md) | Required | — | GCP |
| 2.2 | [Grant predefined managed roles to the Platform Service Account](phase-2-platform-service-accounts.md) | Required | Assets Discovery | GCP |
| 2.3 | [Create the Custom role and grant it to the Platform Service Account](phase-2-platform-service-accounts.md) | Required | Assets Discovery | GCP |
| 2.4 | [Grant the Service Account Token Creator role to the Outpost Service Account](phase-2-platform-service-accounts.md) | Required | — | GCP |
| 2.5 | [Agentless Disk Scanning (ADS)](phase-2-platform-service-accounts.md) | Optional | Agentless Disk Scanning | GCP |
| 2.5.1 | [Create the ADS Connector Role](phase-2-platform-service-accounts.md) | Optional | Agentless Disk Scanning | GCP |
| 2.5.2 | [Grant the ADS Connector role to the Platform Service Account](phase-2-platform-service-accounts.md) | Optional | Agentless Disk Scanning | GCP |
| 2.5.3 | [Create the ADS Scanned Assets Role](phase-2-platform-service-accounts.md) | Optional | Agentless Disk Scanning | GCP |
| 2.5.4 | [Grant the ADS Scanned Assets role to the Platform Service Account](phase-2-platform-service-accounts.md) | Optional | Agentless Disk Scanning | GCP |
| 2.5.5 | [Create the ADS Outpost role](phase-2-platform-service-accounts.md) | Optional | Agentless Disk Scanning | GCP |
| 2.5.6 | [Grant the ADS Outpost role to the Outpost Service Account](phase-2-platform-service-accounts.md) | Optional | Agentless Disk Scanning | GCP |
| 2.6 | [Automation](phase-2-platform-service-accounts.md) | Optional | Automation | GCP |
| 2.6.1 | [Create the Automation role](phase-2-platform-service-accounts.md) | Optional | Automation | GCP |
| 2.6.2 | [Grant the Automation role to the Platform Service Account](phase-2-platform-service-accounts.md) | Optional | Automation | GCP |
| 2.7 | [DSPM: Platform Service Account](phase-2-platform-service-accounts.md) | Optional | DSPM | GCP |
| 2.7.1 | [Create the DSPM Connector role](phase-2-platform-service-accounts.md) | Optional | DSPM | GCP |
| 2.7.2 | [Grant the DSPM Connector role to the Platform Service Account](phase-2-platform-service-accounts.md) | Optional | DSPM | GCP |
| 2.8 | [Kubernetes Security](phase-2-platform-service-accounts.md) | Optional | Kubernetes Security | GCP |
| 2.8.1 | [Create the Kubernetes Security role](phase-2-platform-service-accounts.md) | Optional | Kubernetes Security | GCP |
| 2.8.2 | [Grant the Kubernetes Security role to the Platform Service Account](../gcp-manual-onboarding-guide-folder-scope/phase-2-platform-service-accounts.md) | Optional | Kubernetes Security | GCP |
| **Phase 3** | [**Deploy scanner service account**](phase-3-scanner-service-account.md) |  |  |  |
| 3.1 | [Create the Scanner Service Account](phase-3-scanner-service-account.md) | Required if any scanning capability is enabled | Registry Scanning, DSPM, Serverless Scanning | GCP |
| 3.2 | [Grant the Viewer role to the Scanner Service Account](phase-3-scanner-service-account.md) | Required if any scanning capability is enabled | Registry Scanning, DSPM, Serverless Scanning | GCP |
| 3.3 | [DSPM: Scanner Service Account](phase-3-scanner-service-account.md) | Optional | DSPM | GCP |
| 3.3.1 | [Create the DSPM Outpost role](phase-3-scanner-service-account.md) | Optional | DSPM | GCP |
| 3.3.2 | [Grant the DSPM Outpost role to the Outpost Service Account](phase-3-scanner-service-account.md) | Optional | DSPM | GCP |
| 3.3.3 | [Create the DSPM Scanner Connector role](phase-3-scanner-service-account.md) | Optional | DSPM | GCP |
| 3.3.4 | [Grant the DSPM Scanner Connector role to the Scanner Service Account](phase-3-scanner-service-account.md) | Optional | DSPM | GCP |
| 3.3.5 | [Grant the Storage Object Viewer role to the Scanner Service Account](phase-3-scanner-service-account.md) | Optional | DSPM | GCP |
| 3.3.6 | [Grant the Service Account Token Creator role to the DSPM Scanner Service Account](phase-3-scanner-service-account.md) | Optional | DSPM | GCP |
| 3.4 | [Registry Scanning](phase-3-scanner-service-account.md) | Optional | Registry Scanning | GCP |
| 3.4.1 | [Create the Registry Scanner role](phase-3-scanner-service-account.md) | Optional | Registry Scanning | GCP |
| 3.4.2 | [Grant the Registry Scanner role to the Scanner Service Account](phase-3-scanner-service-account.md) | Optional | Registry Scanning | GCP |
| 3.4.3 | [Grant the Service Account Token Creator role to the Registry Scanner Service Account](phase-3-scanner-service-account.md) | Optional | Registry Scanning | GCP |
| 3.5 | [Serverless Scanning](phase-3-scanner-service-account.md) | Optional | Serverless Scanning | GCP |
| 3.5.1 | [Create the Serverless Scanner role](phase-3-scanner-service-account.md) | Optional | Serverless Scanning | GCP |
| 3.5.2 | [Grant the Serverless Scanner role to the Scanner Service Account](phase-3-scanner-service-account.md) | Optional | Serverless Scanning | GCP |
| 3.5.3 | [Grant the Service Account Token Creator role to the Serverless Scanner Service Account](phase-3-scanner-service-account.md) | Optional | Serverless Scanning | GCP |
| **Phase 4: Connect audit logs** |  |  |  |  |
| 4 | [Audit Logs](phase-4-audit-logs.md) | Optional | Audit Logs | GCP |
| 4.1 | [Create a Pub/Sub Topic to collect and stream audit logs](phase-4-audit-logs.md) | Optional | Audit Logs | GCP |
| 4.2 | [Create a Pub/Sub Subscription for the audit log topic](phase-4-audit-logs.md) | Optional | Audit Logs | GCP |
| 4.3 | [Create a Logging Sink to export audit logs to your Pub/Sub topic](phase-4-audit-logs.md) | Optional | Audit Logs | GCP |
| 4.3.1 | [Retrieve the Writer Identity (Service Account) generated for your new Logging Sink](phase-4-audit-logs.md) | Optional | Audit Logs | GCP |
| 4.4 | [Grant the Pub/Sub Publisher role to the Writer Identity](phase-4-audit-logs.md) | Optional | Audit Logs | GCP |
| 4.5 | [Create the Audit Logs Service Account](phase-4-audit-logs.md) | Optional | Audit Logs | GCP |
| 4.6 | [Grant the Pub/Sub Subscriber role to the Audit Service Account](phase-4-audit-logs.md) | Optional | Audit Logs | GCP |
| 4.7 | [Grant the Service Account Token Creator role to the SaaS Collector Service Account](phase-4-audit-logs.md) | Optional | Audit Logs | GCP |
| **Phase 5: Complete the onboarding wizard** |  |  |  |  |
| 5.1 | [Enter the GCP scope details and service accounts in Cortex](phase-5-complete-the-gcp-onboarding-wizard-in-cortex.md) | Required | — | Cortex |
| 5.2 | [Complete onboarding](phase-5-complete-the-gcp-onboarding-wizard-in-cortex.md) | Required | — | Cortex |
