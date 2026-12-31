# Azure Function App doesn't use latest TLS version
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_APP_SERVICE
Clouds: AZURE
FID: 60000534
FType: Azure Function App doesn't use latest TLS version
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1600 (T1600)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-function-app-doesn-t-use-latest-tls-version

## Description

Azure Function Apps configured with outdated TLS versions (1.0 or 1.1) pose a significant security risk. These older protocols are vulnerable to known exploits, allowing attackers to intercept or manipulate data transmitted to and from the Function App. Azure Function Apps utilize the TLS protocol for secure communication. Setting the minimum TLS version to 1.2 or higher enhances security by disabling support for vulnerable protocols. Failure to enforce this best practice leaves the Function App susceptible to man-in-the-middle attacks, data breaches, and unauthorized access. A misconfiguration allowing the use of outdated TLS versions can lead to data breaches, impacting confidentiality and integrity. Maintaining the latest TLS versions minimizes the attack surface and ensures the Function App remains protected against known vulnerabilities. Using strong encryption is crucial for protecting sensitive data. To mitigate this risk, explicitly configure Azure Function Apps to use TLS 1.2 or higher. Regularly review and update TLS settings to benefit from the latest security improvements. Proactively monitor for any attempts to connect using outdated TLS versions and consider blocking such connections.

## Remediation

Manual steps: Azure App Service - Manual remediation steps: Log in to the Azure portal Navigate to Function App Click on the reported Function App In the left menu, select 'Configuration' under 'Settings' Click on the 'General settings' tab and navigate to 'Platform Settings' section On Minimum Inbound TLS Version, using the dropdown, select '1.2' or '1.3'
