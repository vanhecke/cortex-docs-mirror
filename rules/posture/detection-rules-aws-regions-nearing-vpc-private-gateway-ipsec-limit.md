# AWS regions nearing VPC Private Gateway IPSec Limit
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AWS_VPN_CONNECTION_SUMMARY
Clouds: AWS
FID: 60000234
FType: AWS regions nearing VPC Private Gateway IPSec Limit
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-regions-nearing-vpc-private-gateway-ipsec-limit

## Description

AWS accounts nearing the maximum allowed IPSec connections per Virtual Private Cloud (VPC) per region pose a significant security risk. Exceeding this limit prevents establishing new secure connections, hindering network functionality and potentially impacting critical services. The AWS VPC Private Gateway manages IPSec connections for secure communication between on-premises networks and VPCs. Approaching the connection limit indicates a growing reliance on VPN connections, potentially exceeding planned capacity or stemming from misconfiguration. This situation leaves the organization vulnerable to service disruptions and potential denial-of-service attacks if new connections are needed but cannot be established. Failure to address this misconfiguration can lead to business disruption, impacting application availability and productivity. Maintaining sufficient connection capacity is crucial for ensuring reliable network connectivity and mitigating security risks. Proactive management ensures business continuity and prevents unexpected outages. To mitigate this, regularly review the number of active IPSec connections per VPC per region. Increase the connection limit proactively if nearing the threshold, or optimize existing connections. Implement a monitoring system to track connection usage and alert on nearing limits. Consider network segmentation and optimization strategies to reduce reliance on VPN connections.

## Remediation

Manual steps: AWS VPN Connection Summary - Manual remediation steps: Sign in to the AWS console. In the console, select the specific region from region drop down on the top right corner, for which the alert is generated. Navigate to VPC Dashboard Click on 'Site-to-Site VPN Connections' (Left Panel) Choose the VPN connection you want to delete, which more used or required Click on 'Actions' dropdown Click on 'Delete' On 'Delete' popup dialog, Click on 'Delete' NOTE: If existing VPN Connection is properly associated and exhausted your VPC Site-to-Site VPN Connections limit allocation, you can contact AWS for a service limit increase.
