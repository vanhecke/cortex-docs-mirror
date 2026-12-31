# GCP VM instance used by Vertex AI Workbench Instance
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_COMPUTE_ENGINE_VM_INSTANCE
Clouds: GCP
FID: 60001479
FType: GCP VM instance used by Vertex AI Workbench Instance
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-vm-instance-used-by-vertex-ai-workbench-instance

## Description

GCP VM instances utilized by Vertex AI Workbench exhibit a misconfiguration when not adhering to established security best practices. These instances, crucial for backend processing, become vulnerable if improperly configured. Vertex AI Workbench relies on Compute Engine VMs. Insecure configurations, such as inadequate network access controls or insufficient operating system hardening, expose the Workbench and potentially sensitive data to unauthorized access, leading to data breaches or service disruptions. Attackers could exploit misconfigured instances to gain unauthorized access to the Vertex AI environment. Misconfiguration impacts the confidentiality, integrity, and availability of data and services within the Vertex AI Workbench environment. Following best practices ensures that only authorized users and services can access the VMs and associated data, reducing the risk of unauthorized access and data breaches. This strengthens the overall security posture of the Vertex AI Workbench. Implement robust network security controls, including restricting access to only necessary IP addresses and using firewalls. Regularly patch the operating system and applications on the VMs. Employ strong password policies and multi-factor authentication for all user accounts accessing the instances. Regularly review and update instance configurations to ensure alignment with security best practices.

## Remediation

Review and validate the GCP VM instances used by Vertex AI Workbench Instances. Verify the VM instance is configured as per organizational needs.
