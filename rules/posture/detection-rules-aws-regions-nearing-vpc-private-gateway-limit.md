# AWS regions nearing VPC Private Gateway limit
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AWS_VPN_VIRTUAL_PRIVATE_GATEWAY_SUMMARY
Clouds: AWS
FID: 60000218
FType: AWS regions nearing VPC Private Gateway limit
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-regions-nearing-vpc-private-gateway-limit

## Description

AWS Virtual Private Gateways nearing the resource limit per VPC per Region indicate a potential misconfiguration. Exceeding the limit prevents creation of new gateways, hindering network connectivity and impacting application availability. The Virtual Private Gateway service allows secure connection between on-premises networks and AWS VPCs. Approaching the limit signifies insufficient capacity planning and increased risk of service disruption. A sudden surge in gateway needs, possibly due to unexpected expansion or an attack leveraging the near-exhaustion, could leave the organization unable to establish secure connections. This misconfiguration directly impacts operational efficiency and business continuity. Reaching the limit prevents provisioning new gateways, leading to network outages and application downtime. Maintaining sufficient headroom avoids disruption and facilitates quick scaling as needed. Implement robust capacity planning based on projected growth. Regularly monitor gateway usage and proactively increase limits when necessary, following AWS best practices for resource allocation. This prevents exceeding the limit and ensures uninterrupted network connectivity.

## Remediation

Manual steps: AWS VPN Virtual Private Gateway Summary - Manual remediation steps: Sign in to the AWS console In the console, select the specific region from region drop down on the top right corner, for which the alert is generated Navigate to VPC Dashboard Click on 'Virtual Private Gateways' (Left Panel) Choose the Virtual Private Gateway you want to delete, which is not used or required Click on 'Actions' dropdown Click on 'Delete Virtual Private Gateway'. NOTE: If Virtual Private Gateway is already in use it cannot be deleted. Make sure gateways unassociated before going to deleting it. On 'Delete Virtual Private Gateway' popup dialog, Click on 'Yes, Delete'. NOTE: If existing Virtual Private Gateways are properly associated and exhausted your VPC Virtual Private Gateway limit allocation, you can contact AWS for a service limit increase.
