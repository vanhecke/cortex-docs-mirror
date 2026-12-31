# AWS Elastic Load Balancer v2 (ELBv2) with access log disabled
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AWS_LOAD_BALANCER
Clouds: AWS
FID: 60000170
FType: AWS Elastic Load Balancer v2 (ELBv2) with access log disabled
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685.002 (T1685.002)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-elastic-load-balancer-v2-elbv2-with-access-log-disabled

## Description

AWS Elastic Load Balancers v2 (ELBv2) lacking access logs present a significant security risk. Disabling access logging prevents the tracking of inbound traffic, hindering incident response and security analysis. ELBv2 access logs record crucial data like request timestamps, client IP addresses, and response codes. Without these logs, identifying malicious activity, such as DDoS attacks or unauthorized access attempts, becomes significantly more difficult. Untrusted IP addresses accessing the load balancer cannot be easily identified or blocked, increasing the potential for compromise. The impact of this misconfiguration includes compromised system security, difficulty in auditing and compliance efforts, and increased response time to security incidents. Enabling access logging provides crucial insights into traffic patterns, facilitating quicker identification of threats and efficient troubleshooting. Detailed logs are essential for security monitoring and regulatory compliance. To mitigate this, ensure all ELBv2 instances have access logging enabled. Regularly review access logs to identify suspicious activity. Implement security monitoring solutions that analyze these logs for anomalies and potential threats. Configure appropriate alerts for significant deviations in traffic patterns.

## Remediation

Manual steps: AWS Load Balancer - Manual remediation steps: Sign into the AWS console In the console, select the specific region from region drop down on the top right corner, for which the alert is generated Navigate to EC2 dashboard In the navigation pane, under 'LOAD BALANCING', click on 'Load Balancers' Select reported Elastic Load Balancer Click on 'Actions' drop-down Click on 'Edit load balancer attributes' In the 'Edit load balancer attributes' popup box, Choose 'Enable' for 'Access logs' under 'Monitoring' section and configure S3 location where you want to store ELB logs. Click on 'Save changes'
