# Azure Function App authentication is off
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_APP_SERVICE
Clouds: AZURE
FID: 60000539
FType: Azure Function App authentication is off
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-function-app-authentication-is-off

## Description

Azure Function Apps with authentication disabled are susceptible to unauthorized access. This allows any actor to execute functions without proper authorization, potentially leading to data breaches or service disruptions. Azure Function Apps offer authentication settings to control access. Disabling authentication removes this crucial security layer, exposing the application to unauthenticated requests. Untrusted IPs can directly invoke functions, potentially executing malicious code or accessing sensitive data without any restrictions. The impact of this misconfiguration is significant. Compromised functions can lead to data exfiltration, unauthorized resource manipulation, or even complete application takeover. Implementing strong authentication mechanisms is crucial for securing Azure Function Apps and mitigating these risks. It prevents unauthorized access and ensures only legitimate users can interact with the application. To remediate, enable authentication on all Azure Function Apps. Utilize appropriate authentication methods like Active Directory, Azure Active Directory, or other identity providers. Regularly review and update authentication settings to maintain a robust security posture.

## Remediation

Log in to the Azure portal Navigate to Function App Click on the reported Function App Under Settings section, Click on 'Authentication' Click on 'Add identity provider' Select an identity provider from the dropdown and choose other parameters as per your requirement Click on 'Add'
