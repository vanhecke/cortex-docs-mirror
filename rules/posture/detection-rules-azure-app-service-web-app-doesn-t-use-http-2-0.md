# Azure App Service Web app doesn't use HTTP 2.0
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_APP_SERVICE
Clouds: AZURE
FID: 60000297
FType: Azure App Service Web app doesn't use HTTP 2.0
GenFinding: yes
Tactic: TA0009 (TA0009)
Tech: T1530 (T1530)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-app-service-web-app-doesn-t-use-http-2-0

## Description

Azure App Services configured without HTTP 2.0 are susceptible to performance degradation and potential security risks. Using HTTP 1.1 leaves applications vulnerable to head-of-line blocking, reducing overall speed and efficiency. Azure App Service's HTTP settings control the protocol used for communication between the web app and clients. Disabling HTTP 2.0 negates performance benefits like header compression and request prioritization. This slower performance could impact user experience and potentially create opportunities for attackers to exploit timing-based attacks or denial-of-service conditions by saturating resources. The impact of this misconfiguration is reduced application performance and increased latency. HTTP 2.0 offers significant performance improvements, leading to faster load times and better user experience. Prioritizing its use improves application resilience and reduces the window of opportunity for attacks. To mitigate this, ensure all Azure App Services are configured to utilize HTTP 2.0. This can typically be achieved through the application's configuration settings within the Azure portal. Regularly review and update configurations to ensure ongoing compliance and optimal performance.

## Remediation

Manual steps: Azure App Service - Manual remediation steps: Log in to the Azure portal Navigate to App Services Click on the reported App Under Setting section, Click on 'Configuration' Under 'General Settings' tab, In 'Platform settings', Set 'HTTP version' to '2.0'
