# Microsoft Foundry Account Has a Connection to a Storage Unit with Sensitive Data Which Is Shared with All Projects
Sev: Medium
Type: Detection
Cat: POSTURE
Module: AISPM
Assets: AZURE_AI_FOUNDRY_ACCOUNT
Clouds: AZURE
GenFinding: no
Tactic: TA0009 (TA0009)
Tech: T1213 (T1213)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/microsoft-foundry-account-has-a-connection-to-a-storage-unit-with-sensitive-data-which-is-shared

## Description

Identifies Microsoft Foundry Account that has a connection which is shared with all projects to a storage unit that stores sensitive data. Connections in Microsoft Foundry can either be private only to a specific project under the account, or shared with all projects. In this case, the connection is shared which means that identities with access to any project in the account will have access to the data.

## Remediation

Manual steps: Azure AI Foundry Account - Create the connection only in the relevant project: Navigate to the Microsoft Foundry dashboard in the Azure environment. Select the {entity} Foundry Account and click Go to Foundry portal. Click on Management center. Select the relevant Project and click New connection Create the connection to the storage unit {entity}. Delete the old connection under Connected resource. Note that agents or pipelines that use the old connection will need to be configured with the new one.
