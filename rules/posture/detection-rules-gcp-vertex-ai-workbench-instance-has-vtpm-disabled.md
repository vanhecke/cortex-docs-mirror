# GCP Vertex AI Workbench Instance has vTPM disabled
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: WORKBENCH_INSTANCE
Clouds: GCP
FID: 60001465
FType: GCP Vertex AI Workbench Instance has vTPM disabled
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-vertex-ai-workbench-instance-has-vtpm-disabled

## Description

GCP Vertex AI Workbench instances with disabled vTPM are susceptible to unauthorized access and data breaches. Disabling vTPM weakens the security posture of the instance, bypassing crucial security features. Vertex AI Workbench instances leverage vTPM for secure boot and key management. Disabling this feature eliminates the protection offered by vTPM against malicious actors who could compromise the operating system or exploit elevated privileges. This lack of protection increases the risk of data exfiltration, unauthorized modification, and complete system compromise. The impact of a disabled vTPM includes a significantly increased attack surface, potentially leading to data breaches, unauthorized access, and operational disruption. Enabling vTPM is crucial for maintaining the integrity and confidentiality of the Vertex AI Workbench environment, enhancing overall security and mitigating potential risks. To remediate, ensure that vTPM is enabled for all GCP Vertex AI Workbench instances. Regularly audit instance configurations to verify vTPM status. Implement monitoring and alerting to detect and respond swiftly to instances where vTPM has been disabled.

## Remediation

Manual steps: Workbench Instance - Manual remediation steps: Login to the GCP console Navigate to the 'Vertex AI' service In side panel, under 'Notebooks', go to 'Workbench' Under 'INSTANCES' tab, select 'VIEW' as 'INSTANCES' Click on the alerting instance Under the 'SYSTEM' tab, in front of 'VM details', click on the 'View in Compute Engine' link Stop the VM by clicking on the 'STOP' button. Click the 'STOP' button on the confirmation dialogue. Once the the VM has been stopped, click on the 'EDIT' button Under 'Shielded VM', enable 'Turn on vTPM' Click on 'Save' Click on 'START/RESUME' from the top menu
