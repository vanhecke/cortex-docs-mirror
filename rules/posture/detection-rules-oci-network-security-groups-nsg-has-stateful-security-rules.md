# OCI Network Security Groups (NSG) has stateful security rules
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: OCI_NETWORKING_NSG
Clouds: OCI
FID: 60000485
FType: OCI Network Security Groups (NSG) has stateful security rules
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/oci-network-security-groups-nsg-has-stateful-security-rules

## Description

Oracle Cloud Infrastructure (OCI) Network Security Groups (NSGs) with stateful ingress rules present a security risk. Stateful rules maintain connection tracking, increasing the impact of denial-of-service (DoS) attacks by allowing established connections to persist even after an attack begins. OCI NSGs control network traffic to Virtual Machines (VMs) and other resources. Stateless rules examine each packet individually, providing better protection against DoS attacks as they don't maintain connection state. Stateful rules, however, maintain connection state, meaning an attacker can leverage existing connections to bypass security controls during a DoS attack, potentially leading to resource exhaustion and service disruption. A successful DoS attack against a Virtual Machine protected by a stateful NSG rule could lead to service unavailability, impacting business operations and potentially exposing other resources. Stateless rules mitigate this risk by not maintaining connection state, forcing the attacker to establish new connections, which are more easily blocked. Implement stateless ingress rules on all OCI NSGs. Regularly review and update NSG rules to ensure they align with security best practices. Employ robust monitoring to quickly detect and respond to unusual network traffic patterns indicative of a DoS attack. Consider using rate limiting and other traffic shaping techniques to further enhance protection.

## Remediation

Manual steps: OCI Networking NSG - Manual remediation steps: Login to the OCI Console Type the resource reported in the alert into the Search box at the top of the Console. Click the resource reported in the alert from the Resources submenu Select the security rule from Security rules pane where Stateless is set to No and Direction set to Ingress Click on Edit Select the checkbox STATELESS Click on Save Changes
