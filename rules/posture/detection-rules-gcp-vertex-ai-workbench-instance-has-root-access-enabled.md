# GCP Vertex AI Workbench Instance has root access enabled
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: WORKBENCH_INSTANCE
Clouds: GCP
FID: 60001477
FType: GCP Vertex AI Workbench Instance has root access enabled
GenFinding: yes
Tactic: TA0004 (TA0004)
Tech: T1078.004 (T1078.004)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-vertex-ai-workbench-instance-has-root-access-enabled

## Description

GCP Vertex AI Workbench instances with root access enabled pose a significant security risk. Root access allows attackers to completely control the instance, potentially leading to data breaches, system compromise, and unauthorized modifications. Vertex AI Workbench instances provide a managed environment for machine learning workloads. Enabling root access bypasses built-in security controls, increasing the attack surface. An attacker gaining root access could execute arbitrary code, modify configurations, steal sensitive data, or deploy malicious software, crippling operations and leading to significant financial loss. The impact of this misconfiguration is substantial, ranging from data breaches and service disruptions to regulatory fines. Limiting access to only necessary accounts and roles mitigates this risk by applying the principle of least privilege; only authorized users with specific permissions can access the instance. Disable root access on all Vertex AI Workbench instances. Implement strong password policies, multi-factor authentication, and regular security audits. Restrict access using appropriate IAM roles and carefully manage access keys. Monitor for suspicious activity and promptly address any security incidents.

## Remediation

Manual steps: Workbench Instance - Manual remediation steps: Login to the GCP console Navigate to the 'Vertex AI' service In side panel, under 'Notebooks', go to 'Workbench' Under 'INSTANCES' tab, select 'VIEW' as 'INSTANCES' Click on the alerting instance Go to the 'SOFTWARE AND SECURITY' tab Under 'Modify software and security configuration', disable (uncheck) 'Root access to the instance' checkbox At the bottom of the page, click 'SUBMIT'
