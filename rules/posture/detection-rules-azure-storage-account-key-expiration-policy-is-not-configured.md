# Azure Storage account key expiration policy is not configured
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_STORAGE_ACCOUNT
Clouds: AZURE
FID: 60001502
FType: Azure storage account key expiration policy is not configured
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-storage-account-key-expiration-policy-is-not-configured

## Description

The absence of an Azure Storage account key expiration policy increases the risk of unauthorized access due to stagnant access keys. Azure Storage accounts utilize access keys for authentication, granting full control over data. Without a configured key expiration policy, these critical keys remain unchanged indefinitely, increasing the exposure window if a key is compromised. Attackers could exploit a leaked or stolen key to gain persistent, unauthorized access to sensitive data within the storage account, leading to data exfiltration, tampering, or service disruption without detection. The impact of this misconfiguration includes potential data breaches, compliance violations, and significant reputational damage. Regular key rotation is a fundamental security practice that limits the lifespan of a compromised key, reducing the window of opportunity for an attacker. Implementing an expiration policy ensures keys are periodically refreshed, significantly enhancing the overall security posture of the storage account. To mitigate this risk, configure a key expiration policy for all Azure Storage accounts. Establish a suitable expiration period based on organizational security requirements and compliance standards. Regularly review and enforce the rotation of storage account access keys to minimize the window of exposure and protect stored data effectively.

## Remediation

Manual steps: Azure Storage Account - Manual remediation steps: Log in to Azure Portal Navigate to the Storage Accounts dashboard Click on the reported Storage account Under the 'Security + networking', select 'Access keys' Select the 'Set rotation reminder' button. If the Set rotation reminder button is grayed out, you will need to rotate each of your keys manually. In Set a reminder to rotate access keys, select the 'Enable key rotation reminders' checkbox and set a frequency for the reminder. Click on 'Save' NOTE: Before you can create a key expiration policy, you may need to rotate each of your account access keys at least once.
