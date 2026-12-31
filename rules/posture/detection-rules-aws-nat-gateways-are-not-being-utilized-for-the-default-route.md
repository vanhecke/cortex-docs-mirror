# AWS NAT Gateways are not being utilized for the default route
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: EC2_VPC_ROUTE_TABLE
Clouds: AWS
FID: 60000177
FType: AWS NAT Gateways are not being utilized for the default route
GenFinding: yes
Tactic: TA0003 (TA0003)
Tech: T1078.004 (T1078.004)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-nat-gateways-are-not-being-utilized-for-the-default-route

## Description

AWS Route Tables configured with NAT instances as the default route present a security risk. Using NAT instances instead of NAT Gateways introduces scalability and resilience challenges, potentially leading to outbound internet connectivity issues during peak loads or failures. The AWS NAT Gateway service offers a managed, highly available solution for outbound internet traffic from private subnets. Employing NAT instances for the default route lacks the inherent scalability and fault tolerance of NAT Gateways. This misconfiguration can lead to denial-of-service conditions for outbound connections or compromise the availability of applications relying on internet access. An improperly configured default route using NAT instances can result in application downtime and service disruptions. The lack of high availability and scalability inherent in NAT Gateways increases the risk of outages and impacts business operations. Using NAT Gateways ensures consistent outbound connectivity, improving application reliability. To mitigate this risk, replace NAT instances used as the default route in all Route Tables with NAT Gateways. Ensure all Route Tables within the VPC utilize NAT Gateways for the default route to guarantee highly available and scalable outbound internet connectivity for private subnets. Regularly review and audit Route Table configurations to maintain this best practice.

## Remediation

Manual steps: EC2 VPC Route Table - Manual remediation steps: To create a NAT gateway: Sign into the AWS console In the console, select the specific region from region drop down on the top right corner, for which the alert is generated Navigate to VPC Dashboard In the navigation pane, choose 'NAT Gateways' Click on 'Create NAT Gateway', Specify the subnet in which to create the NAT gateway, and select the allocation ID of an Elastic IP address to associate with the NAT gateway. When you're done, Click on 'Create a NAT Gateway'. The NAT gateway displays in the console. After a few moments, its status changes to Available, after which it's ready for you to use. To update Route Table: After you've created your NAT gateway, you must update your route tables for your private subnets to point internet traffic to the NAT gateway. We use the most specific route that matches the traffic to determine how to route the traffic. Sign into the AWS console In the console, select the specific region from region drop down on the top right corner, for which the alert is generated Navigate to VPC Dashboard In the navigation pane, choose 'Route Tables' Select the reported route table associated with your private subnet Choose 'Routes' and Click on 'Edit routes' Replace the current route that points to the NAT instance with a route to the NAT gateway Click on 'Save routes'
