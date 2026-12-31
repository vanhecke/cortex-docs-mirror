# Azure App Services Remote debugging is enabled
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_APP_SERVICE
Clouds: AZURE
FID: 60000481
FType: Azure App Services Remote debugging is enabled
GenFinding: yes
Tactic: TA0001 (TA0001)
Tech: T1133 (T1133)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-app-services-remote-debugging-is-enabled

## Description

Azure App Services with remote debugging enabled pose a significant security risk. Enabling this feature opens inbound network ports, creating a potential attack vector for unauthorized access. Remote debugging allows developers to connect to and troubleshoot applications running within Azure App Services. However, leaving this feature enabled after development exposes the application to potential exploitation via these open ports from untrusted IPs. Attackers could exploit this access to gain unauthorized control or steal sensitive data. The impact of this misconfiguration could range from data breaches and service disruptions to complete application compromise. Disabling remote debugging after development is a crucial security best practice, minimizing the attack surface and protecting the application from external threats. To mitigate this risk, disable remote debugging on Azure App Services once development and testing are complete. Regularly review App Service configurations to ensure this setting remains disabled unless explicitly required for troubleshooting. Implement robust network security controls, including firewalls and intrusion detection systems, to further enhance protection.

## Remediation

Manual steps: Azure App Service - Manual remediation steps: Log in to the Azure Portal Select 'App Services' from the left pane Select the reported App Services Go to 'Configurations' under 'Settings' Click on 'General settings' Select 'Off' for 'Remote debugging' under the 'Debugging' section Click on 'Save'
