# GCP Vertex AI Workbench Instance JupyterLab interface access mode set to single user
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: WORKBENCH_INSTANCE
Clouds: GCP
FID: 60001494
FType: GCP Vertex AI Workbench Instance JupyterLab interface access mode set to single user
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-vertex-ai-workbench-instance-jupyterlab-interface-access-mode-set-to-single-user

## Description

GCP Vertex AI Workbench Instance configured with JupyterLab interface access mode set to single user presents a security risk. This setup can restrict team collaboration, increase the likelihood of credential sharing, and impede effective security audits and reviews. Vertex AI Workbench Instances offer a web-based JupyterLab interface for interactive development. The configured access mode dictates how users authenticate. Restricting it to a single user forces multiple individuals to share credentials or creates bottlenecks. This misconfiguration hinders attributing actions, facilitating unauthorized access or malicious activity under a shared identity without clear accountability. The primary impact of this misconfiguration is a compromised security posture due to weakened accountability and increased risk of unauthorized access. If the single user's credentials are breached, an attacker gains full control over the workbench instance, potentially accessing sensitive data, executing arbitrary code, or disrupting operations. This also complicates incident response and forensic analysis, as distinguishing between legitimate and malicious activity becomes challenging. To mitigate this misconfiguration, avoid configuring Vertex AI Workbench Instances with a single user access mode for the JupyterLab interface. Instead, configure the access mode to utilize a service account. This approach allows granular control, eliminates credential sharing, and enables proper logging and auditing of individual actions, significantly enhancing security and compliance.

## Remediation

Manual steps: Workbench Instance - Manual remediation steps: Access mode cannot be changed for existing Vertex AI Workbench Instances. A new Vertex AI Workbench instance should be created. To create a new Vertex AI Workbench instance with access mode set to service account, please refer to the steps below: Login to the GCP console Navigate to the 'Vertex AI' service In side panel, under 'Notebooks', go to 'Workbench' Select 'INSTANCES' tab Click 'CREATE NEW' Click 'ADVANCED OPTIONS' Configure the instance as required Go to 'IAM and security' tab Select 'Service account' Click 'CREATE'
