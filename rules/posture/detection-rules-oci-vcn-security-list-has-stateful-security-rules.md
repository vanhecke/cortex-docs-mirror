# OCI VCN Security list has stateful security rules
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: OCI_NETWORKING_SECURITY_LIST
Clouds: OCI
FID: 60000488
FType: OCI VCN Security list has stateful security rules
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/oci-vcn-security-list-has-stateful-security-rules

## Description

Stateful security rules in OCI Virtual Cloud Networks (VCN) security lists allow inbound traffic only if corresponding outbound traffic has already occurred, increasing the attack surface. This misconfiguration increases the risk of denial-of-service (DoS) attacks. OCI VCN security lists control network traffic flow. Stateless rules evaluate each packet individually, providing better protection against DoS attacks by not relying on prior connection establishment. Stateful rules, conversely, require a reciprocal outbound connection, making them vulnerable to attacks that flood inbound traffic without triggering a legitimate outbound response. This allows attackers to exhaust resources and disrupt services. A successful attack exploiting this misconfiguration could lead to significant service disruption, data loss, and potential compromise of the Virtual Cloud Network. Stateless rules provide better protection because they evaluate each packet independently, preventing an attacker from leveraging established connections to overwhelm the network. This is crucial for maintaining service availability and security. To mitigate this risk, configure all OCI VCN security lists with stateless ingress rules. Regularly review and update security list rules to ensure only necessary traffic is allowed. Prioritize explicit deny-all rules to further enhance security and limit potential attack vectors.

## Remediation

Login to the OCI Console Type the resource reported in the alert into the Search box at the top of the Console. Click the resource reported in the alert from the Resources submenu Go to section 'Security rules'. Navigate to Ingress Rules. Click on Ingress rule where Stateless column is set to No Click on Edit Toggle the checkbox to select Stateless Click on Save Changes
