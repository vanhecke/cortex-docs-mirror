# Azure Application gateways listener that allow connection requests over HTTP
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_APPLICATION_GATEWAY
Clouds: AZURE
FID: 60000440
FType: Azure Application gateways listener that allow connection requests over HTTP
GenFinding: yes
Tactic: TA0009 (TA0009)
Tech: T1530 (T1530)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-application-gateways-listener-that-allow-connection-requests-over-http

## Description

Azure Application Gateways configured to accept HTTP connections pose a significant security risk. Unencrypted communication exposes sensitive data transmitted between clients and the application gateway to eavesdropping and manipulation. Application Gateways act as reverse proxies, routing traffic to backend servers. Using HTTP instead of HTTPS leaves data vulnerable during transit. Attackers can intercept data, perform man-in-the-middle attacks, or inject malicious code. This lack of encryption significantly increases the risk of data breaches and compromises. The impact of this misconfiguration is the exposure of sensitive data, leading to potential data breaches, loss of confidentiality, and reputational damage. HTTPS encrypts communication, protecting data from unauthorized access. Implementing HTTPS is a fundamental security best practice that reduces the attack surface and strengthens the overall security posture. To mitigate this, ensure all Application Gateway listeners use HTTPS. Configure certificates appropriately. Regularly review and update listener configurations to maintain a secure environment and prevent unauthorized HTTP access.

## Remediation

Manual steps: Azure Application Gateway - Manual remediation steps: Log in to the Azure Portal Select 'All services' Select 'Application gateways', under NETWORKING Select the Application gateways needed to be modified Select 'Listeners' under Settings To add HTTPS listener follow below step, if already HTTPS listener present jump to point 10 Click on 'Add listener', enter 'Listener name', 'Frontend IP' Select 'Protocol' as HTTPS and fill in 'Https Settings' and 'Additional settings' and click on 'Add' Click on 'Rules' in the left pane and click on 'Request routing rule' and associate HTTPS listener to a rule Click on three dots on the right corner of a row containing 'Protocol' as HTTP Click on 'Delete'
