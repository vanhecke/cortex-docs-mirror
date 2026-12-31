# AWS Elastic Load Balancer v2 (ELBv2) with cross-zone load balancing disabled
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AWS_LOAD_BALANCER
Clouds: AWS
FID: 60000607
FType: AWS Elastic Load Balancer v2 (ELBv2) with cross-zone load balancing disabled
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-elastic-load-balancer-v2-elbv2-with-cross-zone-load-balancing-disabled

## Description

AWS Elastic Load Balancers (ELBs) v2 lacking cross-zone load balancing are susceptible to performance degradation and outages. Disabling this feature concentrates traffic within a single Availability Zone (AZ), creating a single point of failure. ELBv2's cross-zone load balancing distributes traffic across multiple AZs, enhancing application resilience. Without it, a single AZ failure can severely impact application availability and responsiveness. This misconfiguration increases the risk of denial-of-service attacks or application unavailability. The impact of this misconfiguration is reduced application availability and performance. High traffic volume concentrated in one AZ can overwhelm resources, leading to slowdowns or complete unavailability. Enabling cross-zone load balancing ensures traffic distribution, improving resilience and preventing single points of failure. To mitigate this risk, ensure cross-zone load balancing is enabled for all ELBv2 instances. Regularly review ELB configurations and implement automated checks to detect and remediate any misconfigurations. Consider implementing monitoring to identify AZ-specific performance issues proactively.

## Remediation

Manual steps: AWS Load Balancer - Manual remediation steps: To enable cross-zone load balancing, please follow the below steps: Log in to the AWS console. Go to the EC2 Dashboard and select 'Load Balancers' Click on the reported load balancer. Under the 'Actions' dropdown, select 'Edit load balancer attributes'. For Gateway load balancers, under 'Availability Zone routing Configuration', enable 'Cross-zone load balancing'. For Network load balancers, under 'Availability Zone routing Configuration', select the 'Enable cross-zone load balancing' option. Click on 'Save changes'.
