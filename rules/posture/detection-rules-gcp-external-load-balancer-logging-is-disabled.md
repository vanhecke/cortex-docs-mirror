# GCP External Load Balancer logging is disabled
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_CLOUD_EXTERNAL_BACKEND_SERVICE
Clouds: GCP
FID: 60000884
FType: GCP External Load Balancer logging is disabled
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685.002 (T1685.002)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-external-load-balancer-logging-is-disabled

## Description

External load balancers on Google Cloud Platform (GCP) without logging enabled pose a significant security risk. Disabling logging prevents the capture of crucial information about incoming and outgoing traffic, hindering incident response and security monitoring. GCP External Load Balancers utilize HTTP, HTTPS, or HTTP/2 protocols. The 'logging' feature records detailed traffic data, including requests, responses, errors, and latency. Without logging, attackers can exploit misconfigurations or vulnerabilities undetected, potentially leading to data breaches, denial-of-service attacks, or unauthorized access. Comprehensive logging is essential for identifying malicious activity and ensuring system integrity. The impact of this misconfiguration includes a lack of visibility into system activity, making it difficult to detect and respond to security incidents or performance issues. This significantly increases the risk of successful attacks and compromises, impacting service availability and potentially violating compliance regulations. Enabling logging provides the necessary audit trail for security monitoring and troubleshooting. To mitigate this risk, enable logging for all GCP External Load Balancers. Configure logging to send logs to a centralized logging system for comprehensive analysis and monitoring. Regularly review logs for suspicious activity and ensure the logging system itself is adequately secured.

## Remediation

Manual steps: Google Cloud External Backend Service - Manual remediation steps: Log in to the GCP console. Navigate to 'Network Services' and select 'Load Balancing' from the left panel. Click on 'BACKENDS'. Click on the load balancer link under the 'Load balancer' column for the reported backend service. On the Load Balancer details page, click on 'EDIT'. Click on 'Backend configuration', and then click the edit icon next to the reported backend service under the 'Backend services' section. Under 'Logging', select 'Enable logging' checkbox. Choose the appropriate Sample rate. To finish editing the backend service, click 'UPDATE'. To finish editing the load balancer, click 'UPDATE'.
