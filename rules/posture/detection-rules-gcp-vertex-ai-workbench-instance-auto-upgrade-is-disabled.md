# GCP Vertex AI Workbench Instance auto-upgrade is disabled
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: WORKBENCH_INSTANCE
Clouds: GCP
FID: 60001490
FType: GCP Vertex AI Workbench Instance auto-upgrade is disabled
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-vertex-ai-workbench-instance-auto-upgrade-is-disabled

## Description

Disabling auto-upgrade on GCP Vertex AI Workbench instances leaves them vulnerable to security exploits and performance issues. Outdated software versions lack crucial security patches, increasing the risk of successful attacks and data breaches. GCP Vertex AI Workbench instances rely on automatic upgrades to maintain optimal functionality and security. Disabling this feature prevents the application of critical security updates and bug fixes. Attackers can exploit known vulnerabilities in outdated software to gain unauthorized access, potentially leading to data exfiltration or system compromise. The impact of this misconfiguration includes increased vulnerability to exploits, performance degradation, and potential compliance violations. Enabling auto-updates ensures that instances benefit from the latest security patches and performance improvements, reducing the attack surface and maintaining system stability. This directly mitigates the risk of successful attacks and data breaches. To remediate this misconfiguration, enable automatic upgrades for all GCP Vertex AI Workbench instances. Regularly review and update the instance configurations to ensure that auto-upgrades remain enabled. Implement monitoring to detect instances where auto-upgrades are disabled and trigger alerts to facilitate prompt remediation.

## Remediation

Manual steps: Workbench Instance - Manual remediation steps: Login to the GCP console Navigate to the 'Vertex AI' service In side panel, under 'Notebooks', go to 'Workbench' Select 'INSTANCES' tab Click on the reported notebook Go to 'SYSTEM' tab Enable 'Environment auto-upgrade' Configure upgrade schedule as required Click 'SUBMIT'
