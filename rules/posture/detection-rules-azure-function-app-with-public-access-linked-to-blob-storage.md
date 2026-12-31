# Azure Function App with public access linked to Blob Storage
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_APP_SERVICE
Clouds: AZURE
FID: 60001504
FType: Azure function app with public access linked to blob storage
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-function-app-with-public-access-linked-to-blob-storage

## Description

Azure Function App configured with public access and linked to an Azure Blob Storage account presents a significant security misconfiguration. This setup can inadvertently expose sensitive data and application logic to unauthorized entities, creating a broad attack surface for potential exploitation. Azure Function Apps frequently interact with Blob Storage for data operations. Enabling public access on a Function App allows direct internet exposure, potentially bypassing intended access controls. An attacker could exploit misconfigured Function App code or authentication flaws to gain unauthorized entry, subsequently accessing or manipulating data stored in the connected Blob Storage account. This direct exposure escalates the risk of data compromise. The impact of this misconfiguration ranges from data exfiltration and integrity breaches to denial of service. Compromised data could lead to regulatory non-compliance, reputational damage, and financial losses. Securing Azure Function Apps and their linked storage is crucial to maintain confidentiality, integrity, and availability of critical business data and services, aligning with least privilege principles. To mitigate this risk, restrict public access to Azure Function Apps wherever possible. Implement network isolation using Private Endpoints or Virtual Networks for Function Apps and Blob Storage. Ensure robust authentication and authorization mechanisms are in place, such as Managed Identities for Function App access to Blob Storage, limiting the attack surface and protecting data from untrusted IP access.

## Remediation

To restrict access to App Service and secure Azure Blob Storage, refer to the following links for security recommendations: https://learn.microsoft.com/en-us/azure/app-service/app-service-ip-restrictions https://learn.microsoft.com/en-us/azure/storage/blobs/security-recommendations
