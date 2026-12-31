# GCP VM instance with the external IP address
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_COMPUTE_ENGINE_VM_INSTANCE
Clouds: GCP
FID: 60000432
FType: GCP VM instance with the external IP address
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-vm-instance-with-the-external-ip-address

## Description

GCP Virtual Machine instances with public IP addresses present a significant security risk. Publicly accessible Virtual Machines increase the attack surface, exposing them to various threats. The policy monitors for GCP Virtual Machines assigned public IP addresses. Using a public IP without proper security measures, such as firewalls and intrusion detection systems, allows direct internet access to the Virtual Machine. This exposes it to unauthorized access, brute-force attacks, and malware infections. A compromised Virtual Machine can lead to data breaches and service disruptions. The impact of this misconfiguration can range from unauthorized access and data exfiltration to complete system compromise. Employing private IP addressing and secure access methods like VPNs or load balancers significantly reduces the risk of external attacks. This best practice minimizes the attack surface and strengthens the overall security posture. To mitigate this risk, ensure Virtual Machines only use private IP addresses unless explicitly required. Restrict access using VPNs or load balancers for controlled and secure connections to public-facing services.

## Remediation

Login to the GCP console Navigate to 'Compute Engine' and then 'VM instances' Click on the reported VM instance Stop the VM by clicking on the 'STOP' button. Click the 'STOP' button on the confirmation dialogue Once the the VM has been stopped, click on the 'EDIT' button Under 'Network interfaces', expand the network interface with the public external IP assigned Select 'IPv4 (single-stack)' under IP stack type Select 'None' under 'External IPv4 address' Click on 'Save' Click on 'START/RESUME' from the top menu
