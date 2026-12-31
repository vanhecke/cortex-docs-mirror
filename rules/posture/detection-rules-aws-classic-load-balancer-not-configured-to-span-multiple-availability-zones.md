# AWS Classic Load Balancer not configured to span multiple Availability Zones
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AWS_CLASSIC_LOAD_BALANCER
Clouds: AWS
FID: 60000694
FType: AWS Classic Load Balancer not configured to span multiple Availability Zones
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-classic-load-balancer-not-configured-to-span-multiple-availability-zones

## Description

AWS Classic Load Balancers configured to operate within a single Availability Zone present a significant risk of service disruption. A single point of failure exists, meaning an outage in that zone immediately impacts application availability. The Classic Load Balancer service allows configuration to span multiple Availability Zones, providing high availability and resilience. Failure to configure this feature creates a single point of failure; if the designated Availability Zone experiences an outage, the load balancer becomes unavailable, resulting in application downtime and potential data loss. Attackers could exploit this by targeting a specific Availability Zone. The impact of this misconfiguration is significant application downtime and potential revenue loss. Maintaining high availability is crucial for business continuity and user satisfaction. Configuring the Classic Load Balancer across multiple Availability Zones ensures redundancy and mitigates the risk of service interruption due to regional failures. To remediate, configure the Classic Load Balancer to span multiple Availability Zones during initial setup or as an update. This ensures that if one zone becomes unavailable, traffic is automatically redirected to instances in other zones, maintaining application availability and resilience.

## Remediation

Manual steps: AWS Classic Load Balancer - Manual remediation steps: To configure AWS Classic Load Balancer to span multiple Availability Zones follow the steps mentioned in below URL: https://docs.aws.amazon.com/elasticloadbalancing/latest/classic/enable-disable-az.html#add-availability-zone
