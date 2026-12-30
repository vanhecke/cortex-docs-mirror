# Azure Manual Onboarding: Subscription Scope

Path: Azure Manual Onboarding Guide > Azure Manual Onboarding: Subscription Scope
Source: https://cortex-docs.paloaltonetworks.com/microsoft-azure-manual-onboarding/readme/azure-manual-onboarding-subscription-scope
Products: cortex-cloud
## Overview of the onboarding process

The following table lists every step in the procedure for manually onboarding Microsoft Azure. Use it as a checklist to track your progress. Steps marked as **Required** must be completed for every onboarding. Optional steps depend on the Cortex security capabilities you choose to enable.

| Step | Procedure | Required? | Required for capability | Platform |
| --- | --- | --- | --- | --- |
| **Prerequisites** |  |  |  |  |
| P.1 | [Identify and set your target subscription](azure-manual-onboarding-subscription-scope/prerequisites.md) | Required | — | Azure |
| P.2 | [Cortex admin consent](azure-manual-onboarding-subscription-scope/prerequisites.md) | Required | — | Azure |
| **Phase 1: Create Azure cloud instance in Cortex** |  |  |  |  |
| 1.1 | [Start the Azure onboarding wizard](azure-manual-onboarding-subscription-scope/phase-1-create-azure-cloud-instance-in-cortex.md) | Required | — | Cortex |
| 1.2 | [Download the customized identifiers file](azure-manual-onboarding-subscription-scope/phase-1-create-azure-cloud-instance-in-cortex.md) | Required | — | Cortex |
| **Phase 2: Deploy platform identity and base role** |  |  |  |  |
| 2.1 | [Create the shared resource group](azure-manual-onboarding-subscription-scope/phase-2-platform-identity-and-base-role.md) | Required | — | Azure |
| 2.2 | [Create the Cortex-Platform-Base custom role](azure-manual-onboarding-subscription-scope/phase-2-platform-identity-and-base-role.md) | Required | Assets Discovery | Azure |
| 2.3 | [Assign Cortex-Platform-Base to the Cortex service principal](azure-manual-onboarding-subscription-scope/phase-2-platform-identity-and-base-role.md) | Required | Assets Discovery | Azure |
| **Phase 3: Create security capability roles** |  |  |  |  |
| 3.1 | [DSPM - Data Security Posture Management](azure-manual-onboarding-subscription-scope/phase-3-create-security-capability-roles.md) | Optional | DSPM | Azure |
| 3.1.1 | [Create the Cortex-DSPM custom role](azure-manual-onboarding-subscription-scope/phase-3-create-security-capability-roles.md) | Optional | DSPM | Azure |
| 3.1.2 | [Create the Cortex-DSPM-RG custom role](azure-manual-onboarding-subscription-scope/phase-3-create-security-capability-roles.md) | Optional | DSPM | Azure |
| 3.1.3 | [Assign the DSPM roles to the Cortex service principal](azure-manual-onboarding-subscription-scope/phase-3-create-security-capability-roles.md) | Optional | DSPM | Azure |
| 3.2 | [ADS - Agentless Disk Scanning](azure-manual-onboarding-subscription-scope/phase-3-create-security-capability-roles.md) | Optional | ADS | Azure |
| 3.2.1 | [Create the Azure Computer Gallery](azure-manual-onboarding-subscription-scope/phase-3-create-security-capability-roles.md) | Optional | ADS | Azure |
| 3.2.2 | [Create the Cortex-ADS custom role](azure-manual-onboarding-subscription-scope/phase-3-create-security-capability-roles.md) | Optional | ADS | Azure |
| 3.2.3 | [Create the Cortex-ADS-RG custom role](azure-manual-onboarding-subscription-scope/phase-3-create-security-capability-roles.md) | Optional | ADS | Azure |
| 3.2.4 | [Assign ADS custom roles to the Cortex service principal](azure-manual-onboarding-subscription-scope/phase-3-create-security-capability-roles.md) | Optional | ADS | Azure |
| 3.3 | [Registry Scanning](azure-manual-onboarding-subscription-scope/phase-3-create-security-capability-roles.md) | Optional | Registry Scanning | Azure |
| 3.3.1 | [Create the Cortex-Registry custom role](azure-manual-onboarding-subscription-scope/phase-3-create-security-capability-roles.md) | Optional | Registry Scanning | Azure |
| 3.3.2 | [Assign the Cortex-Registry custom role to the Cortex service principal](azure-manual-onboarding-subscription-scope/phase-3-create-security-capability-roles.md) | Optional | Registry Scanning | Azure |
| 3.4 | [Automation](azure-manual-onboarding-subscription-scope/phase-3-create-security-capability-roles.md) | Optional | Automation | Azure |
| 3.4.1 | [Create the Cortex-Automation custom role](azure-manual-onboarding-subscription-scope/phase-3-create-security-capability-roles.md) | Optional | Automation | Azure |
| 3.4.2 | [Assign the Cortex-Automation custom role to the Cortex service principal](azure-manual-onboarding-subscription-scope/phase-3-create-security-capability-roles.md) | Optional | Automation | Azure |
| 3.5 | [Serverless Scanning](azure-manual-onboarding-subscription-scope/phase-3-create-security-capability-roles.md) | Optional | Serverless Scanning | Azure |
| 3.5.1 | [Create the Cortex-Serverless-Private custom role](azure-manual-onboarding-subscription-scope/phase-3-create-security-capability-roles.md) | Optional | Serverless Scanning | Azure |
| 3.5.2 | [Assign the Cortex-Serverless-Private custom role to the Cortex service](azure-manual-onboarding-subscription-scope/phase-3-create-security-capability-roles.md) | Optional | Serverless Scanning | Azure |
| 3.6 | [Kubernetes Security](azure-manual-onboarding-subscription-scope/phase-3-create-security-capability-roles.md) | Optional | Kubernetes | Azure |
| 3.6.1 | [Create the Cortex-KSPM custom role](azure-manual-onboarding-subscription-scope/phase-3-create-security-capability-roles.md) | Optional | Kubernetes | Azure |
| 3.6.2 | [Assign the Cortex-KSPM custom role to the Cortex service principal](azure-manual-onboarding-subscription-scope/phase-3-create-security-capability-roles.md) | Optional | Kubernetes | Azure |
| **Phase 4: Connect audit logs** |  |  |  |  |
| 4 | [Audit Logs](azure-manual-onboarding-subscription-scope/phase-4-audit-logs.md) | Optional | Audit Logs | Azure |
| 4.1 | [Create the user-assigned managed identity (UAMI)](azure-manual-onboarding-subscription-scope/phase-4-audit-logs.md) | Optional | Audit Logs | Azure |
| 4.2 | [Configure workload identity federation for the UAMI](azure-manual-onboarding-subscription-scope/phase-4-audit-logs.md) | Optional | Audit Logs | Azure |
| 4.3 | [Create the storage account](azure-manual-onboarding-subscription-scope/phase-4-audit-logs.md) | Optional | Audit Logs | Azure |
| 4.4 | [Grant the UAMI Storage Blob Data Contributor role on the storage account](azure-manual-onboarding-subscription-scope/phase-4-audit-logs.md) | Optional | Audit Logs | Azure |
| 4.5 | [Create and secure the Event Hubs namespace](azure-manual-onboarding-subscription-scope/phase-4-audit-logs.md) | Optional | Audit Logs | Azure |
| 4.6 | [Create the Event Hub](azure-manual-onboarding-subscription-scope/phase-4-audit-logs.md) | Optional | Audit Logs | Azure |
| 4.7 | [Create an authorization rule on the namespace](azure-manual-onboarding-subscription-scope/phase-4-audit-logs.md) | Optional | Audit Logs | Azure |
| 4.8 | [Create the consumer group](azure-manual-onboarding-subscription-scope/phase-4-audit-logs.md) | Optional | Audit Logs | Azure |
| 4.9 | [Grant the UAMI Azure Event Hubs Data Receiver role on the namespace](azure-manual-onboarding-subscription-scope/phase-4-audit-logs.md) | Optional | Audit Logs | Azure |
| 4.10 | [Route the subscription Activity Log to the Event Hub](azure-manual-onboarding-subscription-scope/phase-4-audit-logs.md) | Optional | Audit Logs | Azure |
| **Phase 5: Complete the onboarding wizard** |  |  |  |  |
| 5.1 | [Enter the Azure details in Cortex](azure-manual-onboarding-subscription-scope/phase-5-complete-the-azure-onboarding-wizard-in-cortex.md) | Required | — | Cortex |
| 5.2 | [Azure value reference guide](azure-manual-onboarding-subscription-scope/phase-5-complete-the-azure-onboarding-wizard-in-cortex.md) | Reference | - | Cortex |
| 5.3 | [Complete onboarding](azure-manual-onboarding-subscription-scope/phase-5-complete-the-azure-onboarding-wizard-in-cortex.md) | Required | — | Cortex |
