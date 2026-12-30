# AWS Elastic Load Balancer (Classic) with cross-zone load balancing disabled

ID: posture/detection-rules-aws-elastic-load-balancer-classic-with-cross-zone-load-balancing-disabled
Severity: Low
Type: Detection
MITRE: T1685 (T1685) (T1685)
Tactics: TA0112 (TA0112) (TA0112)
Tags: cortex-data-security, cortex-cloud-posture, cortex-cloud, cortex-xdr, cortex-xsiam

AWS Classic Elastic Load Balancers lacking cross-zone load balancing are susceptible to availability issues and single points of failure. The Elastic Load Balancer (ELB) distributes incoming traffic across multiple Availability Zones (AZs). Disabling cross-zone load balancing means the ELB only distributes traffic within a single AZ. This creates a single point of failure; if that AZ experiences an outage, the entire application becomes unavailable. Attackers could exploit this by targeting a specific AZ, leading to application downtime or data loss. Without cross-zone load balancing, the application's resilience is severely compromised. A single AZ outage results in complete application unavailability, impacting service availability and potentially causing significant financial losses. Enabling cross-zone load balancing ensures high availability and fault tolerance by distributing the load across multiple AZs. To mitigate this misconfiguration, enable cross-zone load balancing on all AWS Classic Elastic Load Balancers. This distributes traffic across multiple AZs, ensuring application availability even if one AZ fails.

## Response

Manual steps: AWS Classic Load Balancer - Manual remediation steps: Sign into the AWS console In the console, select the specific region from region drop down on the top right corner, for which the alert is generated Navigate to EC2 dashboard Click on 'Load Balancers' (Left Panel) Select the reported ELB On the Description tab, choose 'Change cross-zone load balancing setting' On the 'Configure Cross-Zone Load Balancing' popup dialog, select 'Enable' Click on 'Save'
