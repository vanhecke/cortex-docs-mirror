# AWS EKS control plane logging disabled
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: EKS_CLUSTER
Clouds: AWS
FID: 60000272
FType: AWS EKS control plane logging disabled
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685.002 (T1685.002)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-eks-control-plane-logging-disabled

## Description

Disabling Amazon EKS control plane logging exposes the cluster to potential security breaches and operational issues, hindering effective monitoring and incident response. The Amazon EKS control plane generates crucial logs detailing cluster activities, including authentication attempts, API calls, and infrastructure changes. Disabling logging prevents visibility into these activities, making it difficult to detect malicious actions such as unauthorized access or configuration changes. Attackers could exploit this lack of visibility to compromise the cluster undetected. Without control plane logging, security monitoring and incident response are severely hampered. Investigating security incidents or troubleshooting operational problems becomes significantly more challenging, potentially leading to extended downtime and data breaches. Maintaining comprehensive logging is crucial for auditing and regulatory compliance. To mitigate this misconfiguration, ensure that Amazon EKS control plane logging is enabled for all clusters. Configure log delivery to CloudWatch Logs, selecting appropriate log types based on your security and operational requirements. Regularly review the logs for suspicious activities. Implement centralized log monitoring and analysis to enhance threat detection and response capabilities.

## Remediation

Manual steps: Amazon EKS - Manual remediation steps: To enable control plane logs: Login to AWS Console Navigate to the Amazon EKS dashboard Choose the name of the cluster to display your cluster information Under Logging, choose 'Manage logging' For each individual log type, choose Enabled Click on 'Save changes'
