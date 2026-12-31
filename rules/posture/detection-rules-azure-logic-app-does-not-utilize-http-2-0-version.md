# Azure Logic App does not utilize HTTP 2.0 version
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_APP_SERVICE
Clouds: AZURE
FID: 60000939
FType: Azure Logic App does not utilize HTTP 2.0 version
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-logic-app-does-not-utilize-http-2-0-version

## Description

Azure Logic Apps configured with HTTP 1.0 are vulnerable to performance bottlenecks and potential security risks. Using HTTP 1.0 exposes applications to known vulnerabilities and lacks the security enhancements of HTTP 2.0. Azure Logic Apps rely on HTTP for communication. HTTP 1.0 lacks features like header compression and request prioritization, leading to slower performance and increased latency. This inefficiency can impact application responsiveness and potentially create opportunities for attackers to exploit network vulnerabilities. Failure to utilize HTTP 2.0 results in reduced performance and increased vulnerability to attacks. HTTP 2.0 offers improvements in security and efficiency, mitigating head-of-line blocking and improving data streaming. Prioritizing HTTP 2.0 enhances overall application security and performance. To remediate this misconfiguration, explicitly configure all Azure Logic Apps to use HTTP 2.0. Regularly review and update Logic App configurations to ensure compliance.

## Remediation

Manual steps: Azure App Service - Manual remediation steps: Log in to Azure portal Navigate to Logic apps Click on the reported Logic app Under 'Setting' section, click on 'Configuration' Under 'General settings' tab, Set 'HTTP version' to '2.0' Click on 'Save'
