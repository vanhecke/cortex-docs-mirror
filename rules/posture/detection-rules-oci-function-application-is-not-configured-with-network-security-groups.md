# OCI Function Application is not configured with Network Security Groups
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: OCI_FUNCTIONS_APPLICATIONS
Clouds: OCI
FID: 60000966
FType: OCI Function Application is not configured with Network Security Groups
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/oci-function-application-is-not-configured-with-network-security-groups

## Description

OCI Function Applications lacking Network Security Groups (NSGs) are susceptible to unauthorized access. This misconfiguration exposes the applications to attacks from untrusted IP addresses. OCI Function Applications run code in response to events. Without NSGs, inbound and outbound traffic isn't filtered, increasing the risk of unauthorized access and data breaches. Attackers could exploit this lack of network controls to gain access to sensitive data or compromise the application itself. The impact of this misconfiguration includes data breaches, application compromise, and potential service disruption. Implementing NSGs is crucial because it allows for granular control over network traffic, limiting access to only trusted sources and mitigating the risk of unauthorized access. To mitigate this risk, configure NSGs for all OCI Function Applications. Define rules within the NSGs to allow only necessary inbound and outbound traffic. Regularly review and update NSG rules to maintain a strong security posture and adapt to evolving threat landscapes.

## Remediation

To configure Network Security Group for your function application, refer below URL: https://docs.oracle.com/en-us/iaas/Content/Functions/Tasks/functionsusingnsgs.htm NOTE: Before you update Function Application with Network security group, make sure you have a restrictive Network Security Group already created with only specific traffic ports based on requirement.
