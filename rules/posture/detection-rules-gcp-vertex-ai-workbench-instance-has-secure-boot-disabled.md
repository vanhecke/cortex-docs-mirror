# GCP Vertex AI Workbench Instance has Secure Boot disabled

ID: posture/detection-rules-gcp-vertex-ai-workbench-instance-has-secure-boot-disabled
Severity: Low
Type: Detection
MITRE: T1685 (T1685) (T1685)
Tactics: TA0112 (TA0112) (TA0112)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

GCP Vertex AI Workbench instances with Secure Boot disabled are susceptible to unauthorized boot-level modifications. The Vertex AI Workbench service allows users to create and manage machine learning instances. A key security setting, Secure Boot, verifies the integrity of the boot process, preventing malicious software from loading during startup. Disabling Secure Boot leaves instances vulnerable to rootkits and bootkits, potentially leading to complete system compromise and data breaches. Attackers could inject malicious code at the boot level, gaining persistent access even after a system reset. Compromised instances could lead to data exfiltration, unauthorized model training, and manipulation of machine learning outputs. Enabling Secure Boot ensures that only trusted software loads during startup, mitigating these risks and maintaining the integrity of the Vertex AI Workbench environment. This strengthens the security posture of the entire machine learning pipeline. To mitigate this misconfiguration, enable Secure Boot on all GCP Vertex AI Workbench instances. Regularly audit instance configurations to ensure Secure Boot remains enabled. Implement automated monitoring to alert on any changes to this critical security setting.

## Response

Manual steps: Workbench Instance - Manual remediation steps: Login to the GCP console Navigate to the 'Vertex AI' service In side panel, under 'Notebooks', go to 'Workbench' Under 'INSTANCES' tab, select 'VIEW' as 'INSTANCES' Click on the alerting instance Under the 'SYSTEM' tab, in front of 'VM details', click on the 'View in Compute Engine' link Stop the VM by clicking on the 'STOP' button. Click the 'STOP' button on the confirmation dialogue. Once the the VM has been stopped, click on the 'EDIT' button Under 'Shielded VM', enable 'Turn on Secure Boot' Click on 'Save' Click on 'START/RESUME' from the top menu
