# GCP VM instance template with IP forwarding enabled
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_COMPUTE_ENGINE_INSTANCE_TEMPLATE
Clouds: GCP
FID: 60000550
FType: GCP VM instance template with IP forwarding enabled
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-vm-instance-template-with-ip-forwarding-enabled

## Description

Unintentional IP forwarding enabled on GCP VM instance templates creates a significant security risk. This allows VMs to act as routers, potentially exposing internal networks to external threats. IP forwarding, a feature enabling VMs to route traffic, is often misconfigured. Enabling it without proper justification exposes the VM and potentially the entire network to attacks. Untrusted traffic can be routed through the VM, bypassing network security controls. Attackers could leverage this to perform man-in-the-middle attacks or pivot laterally within the network. The impact of this misconfiguration is substantial. Compromised VMs with IP forwarding enabled become entry points for attackers to infiltrate the organization's network, leading to data breaches, service disruption, and reputational damage. Disabling IP forwarding ensures that only intended traffic reaches the VM, strengthening the network's security posture. To mitigate this risk, ensure that IP forwarding is disabled on all VM instance templates unless explicitly required.

## Remediation

GCP VM instance templates are used to create VM instances based on a preexisting configuration. GCP VM instance templates IP forwarding feature cannot be updated. After an instance template is created, the IP forwarding field becomes read-only. So to fix this alert, Create a new VM instance template with IP forwarding disabled, migrate all required data from the reported template to the newly created one, and delete the reported VM instance template. To create a new VM Instance template with IP forwarding disabled: Login to GCP Portal Go to 'Computer Engine' (Left Panel) Go to 'Instance templates' Click on 'CREATE INSTANCE TEMPLATE' Specify the mandatory parameters as required Click 'Management, security, disk, networking, sole tenancy' Click 'Networking' Click on the specific Network interfaces Set 'IP forwarding' to 'Off' Click on 'Create' button To Delete VM instance template which has IP forwarding enabled: Login to GCP Portal Go to Computer Engine (Left Panel) Go to 'Instance templates' From the list, choose the reported templates Click on the 'Delete' button
