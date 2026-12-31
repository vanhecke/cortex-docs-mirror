# AWS Network Firewall delete protection is disabled
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AMAZON_NETWORK_FIREWALL
Clouds: AWS
FID: 60000892
FType: AWS Network Firewall delete protection is disabled
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-network-firewall-delete-protection-is-disabled

## Description

AWS Network Firewalls lacking delete protection are susceptible to accidental or malicious deletion, leading to significant security risks. This misconfiguration exposes the associated VPCs to unauthorized access and potential data breaches. AWS Network Firewall provides a crucial layer of security by controlling network traffic within VPCs. Disabling delete protection removes this safeguard, allowing attackers or accidental actions to delete the firewall, effectively eliminating network-level security controls. This compromises the confidentiality, integrity, and availability of resources within the VPC. The impact of a deleted Network Firewall includes complete loss of network segmentation and control, exposing all resources within the affected VPCs to external threats. Enabling delete protection is a critical security best practice that prevents accidental or malicious deletion, ensuring continuous network security and compliance. To mitigate this risk, immediately enable delete protection on all AWS Network Firewalls. Regularly review and verify the delete protection status of all Network Firewalls. Implement change management processes to minimize the risk of accidental deletions.

## Remediation

To enable delete protection on an AWS Network Firewall, perform the following actions: Log into the AWS console Select the specific region from the drop-down in the top right corner for which the alert is generated Navigate to VPC Dashboard In the navigation pane, Under 'Network Firewall', choose 'Firewalls' On the Firewalls page, select the reported firewall In the 'Firewall details' tab, under the 'Change protections' section, click on 'Edit' In the pop-up window, choose the 'Enable' checkbox under the 'Delete protection' option Click on 'Save' to save the changes
