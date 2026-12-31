# GCP Vertex AI Workbench Instance has Integrity monitoring disabled
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: WORKBENCH_INSTANCE
Clouds: GCP
FID: 60001466
FType: GCP Vertex AI Workbench Instance has Integrity monitoring disabled
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685.002 (T1685.002)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-vertex-ai-workbench-instance-has-integrity-monitoring-disabled

## Description

GCP Vertex AI Workbench instances with integrity monitoring disabled are vulnerable to unauthorized modifications and tampering. The Vertex AI Workbench service relies on integrity monitoring to safeguard the underlying Virtual Machine's boot, kernel, and persistent data integrity. Disabling this feature exposes the instance to attacks like rootkits and bootkits, potentially leading to data breaches or unauthorized access. Attackers could exploit a compromised instance to gain access to sensitive data or launch further attacks against other systems. A compromised Vertex AI Workbench instance could result in data loss, unauthorized access to sensitive models and data, and disruption of AI workflows. Enabling integrity monitoring is crucial to ensure the trustworthiness and security of the entire AI development environment. Continuous verification of the VM's integrity allows for proactive threat detection and immediate remediation. Enable integrity monitoring for all Vertex AI Workbench instances. Regularly review and update the integrity monitoring settings to ensure they remain effective against evolving threats. Utilize automated alerts to quickly identify and respond to any integrity violations. Implement strong access controls to limit who can modify these settings.

## Remediation

Manual steps: Workbench Instance - Manual remediation steps: Login to the GCP console Navigate to the 'Vertex AI' service In side panel, under 'Notebooks', go to 'Workbench' Under 'INSTANCES' tab, select 'VIEW' as 'INSTANCES' Click on the alerting instance Under the 'SYSTEM' tab, in front of 'VM details', click on the 'View in Compute Engine' link Stop the VM by clicking on the 'STOP' button. Click the 'STOP' button on the confirmation dialogue. Once the the VM has been stopped, click on the 'EDIT' button Under 'Shielded VM', enable 'Turn on vTPM' Enable 'Turn on Integrity Monitoring' Click on 'Save' Click on 'START/RESUME' from the top menu
