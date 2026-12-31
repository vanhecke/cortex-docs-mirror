# AWS EMR cluster Master Security Group allows all traffic to port 8088
Sev: High
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: EMR_CLUSTER
Clouds: AWS
FID: 60000600
FType: AWS EMR cluster Master Security Group allows all traffic to port 8088
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1686.001 (T1686.001)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-emr-cluster-master-security-group-allows-all-traffic-to-port-8088

## Description

Unrestricted inbound access on port 8088 of the AWS EMR cluster master security group poses a significant security risk. This allows unauthorized access to the master node's web interfaces, potentially leading to cluster compromise and data breaches. The EMR cluster master node's web interface, accessible via port 8088, manages the cluster's resources and configurations. Allowing all inbound traffic on this port bypasses security controls, enabling attackers to exploit known vulnerabilities or misconfigurations within the master node, ultimately gaining full control of the cluster and its associated data. Successful exploitation could result in data exfiltration, unauthorized resource modification, denial-of-service attacks, and potentially compromise of other connected AWS resources. Restricting access to this port is crucial for maintaining the integrity and security of the EMR cluster. Implement strict inbound rules on the master security group, limiting access to port 8088 only from trusted IP addresses or via secure SSH tunnels. Regularly update these rules to reflect changes in network requirements and security best practices. Consider using least privilege principles and network segmentation to further enhance the security posture of the EMR cluster.

## Remediation

Manual steps: EMR Cluster - Manual remediation steps: Before making any changes, please check the impact to your applications/services. Log in to the AWS Console Select Clusters in left side pane Select the EMR Cluster reported in the alert Select the Security groups for Master link under Security and access Choose ElasticMapReduce-master from the list Click on the 'Inbound Rule' Delete the rule which has 'Source' value as 0.0.0.0/0 or ::/0 and 'Port Range' value as 8088 (or range containing 8088)
