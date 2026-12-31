# AWS Opensearch domain audit logging disabled
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AMAZON_ELASTICSEARCH_DOMAIN
Clouds: AWS
FID: 60000925
FType: AWS Opensearch domain audit logging disabled
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685.002 (T1685.002)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-opensearch-domain-audit-logging-disabled

## Description

AWS Opensearch domains lacking audit logging pose a significant security risk, potentially leading to undetected data breaches and unauthorized access. Opensearch audit logs track crucial activities like authentication attempts, data modifications, and search queries. Without these logs, malicious actions can go unnoticed, hindering incident response and investigation. The Opensearch service's audit logging setting controls the generation of logs detailing all domain activities. Disabling this setting prevents the recording of essential security-related events. This misconfiguration leaves the domain vulnerable to unauthorized access, data exfiltration, and malicious modifications, as no record of suspicious activity exists for detection and analysis. The impact of this misconfiguration includes compromised data integrity and confidentiality, hampered incident response, and difficulty in meeting regulatory compliance requirements. Enabling audit logging provides a crucial security control, allowing for the timely detection of suspicious activities and the investigation of security incidents. This is essential for maintaining the confidentiality, integrity, and availability of sensitive data stored within the Opensearch domain. To mitigate this risk, ensure audit logging is enabled on all AWS Opensearch domains. Regularly review the audit logs for suspicious activity. Implement appropriate monitoring and alerting mechanisms to proactively identify potential threats. Consider integrating the Opensearch audit logs with your Security Information and Event Management (SIEM) system for centralized logging and analysis.

## Remediation

Manual steps: Amazon Elasticsearch Domain - Manual remediation steps: To enable the AWS Opensearch domain with audit logs: Sign into the AWS console and navigate to the Opensearch Service Dashboard In the navigation pane, under 'Managed Clusters', select 'Domains' Choose the reported Elasticsearch domain On the Logs tab, select 'Audit logs' and choose 'Enable'. In the 'Set up audit logs' section, in the 'Select log group from CloudWatch logs' setting, Create/Use existing CloudWatch Logs log group as per your requirement In 'Specify CloudWatch access policy', create new/Select an existing policy as per your requirement Click on 'Enable'
