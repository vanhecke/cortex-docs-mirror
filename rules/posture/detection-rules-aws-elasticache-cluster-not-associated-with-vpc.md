# AWS ElastiCache cluster not associated with VPC
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AMAZON_ELASTICACHE_REPLICATION_GROUP
Clouds: AWS
FID: 60000173
FType: AWS ElastiCache cluster not associated with VPC
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-elasticache-cluster-not-associated-with-vpc

## Description

ElastiCache clusters not associated with a Virtual Private Cloud (VPC) present a significant security risk. AWS ElastiCache is a managed in-memory data store and caching service. By default, ElastiCache clusters created before December 4, 2013, might exist outside a VPC, exposing them to the broader internet. This misconfiguration allows unauthorized access to sensitive data stored within the cache, potentially leading to data breaches and service disruptions. Attackers could exploit this lack of network segmentation to gain unauthorized access. The impact of this misconfiguration includes data exfiltration, unauthorized modification of cached data, and denial-of-service attacks. Associating ElastiCache with a VPC provides a logically isolated network segment, enhancing security by restricting access to authorized IP addresses only. This best practice limits the attack surface and mitigates risks. To remediate this, ensure all ElastiCache clusters are associated with a VPC. Deploy appropriate security groups within the VPC to control network access to the ElastiCache cluster, allowing only trusted IP addresses. Regularly review and update these security groups to maintain a strong security posture. For legacy clusters, consider migrating them to a VPC to benefit from improved security. NOTE: If you created your AWS account before 2013-12-04, you might have support for the EC2-Classic platform in some regions. AWS has deprecated the use of Amazon EC2-Classic for launching ElastiCache clusters. All current generation nodes are launched in Amazon Virtual Private Cloud only. So this rule only applies legacy ElastiCache clusters which are created using EC2-Classic.

## Remediation

AWS ElastiCache cluster VPC association can be done only at the time of the creation of the cluster. So to fix this alert, create a new cluster with VPC, then migrate all required ElastiCache cluster data from the reported ElastiCache cluster to this newly created cluster and delete reported ElastiCache cluster. To create new ElastiCache cluster with at-rest encryption set, perform the following: Sign into the AWS console In the console, select the specific region from region drop down on the top right corner, for which the alert is generated Navigate to ElastiCache Dashboard Click on Redis or Memcached based on your requirement Choose cluster parameters as per your requirement Click on 'Advanced Redis settings' to expand the cluster advanced settings panel Select desired VPC for 'Subnet group' along with other parameters NOTE: If you don't specify a subnet when you launch a cluster, the cluster launches into your default Amazon VPC. Click on 'Create' button to launch your new ElastiCache cluster To delete reported ElastiCache cluster, perform the following: Sign into the AWS console In the console, select the specific region from region drop down on the top right corner, for which the alert is generated Navigate to ElastiCache Dashboard Select reported cluster Click on 'Delete' button In the 'Delete Cluster' dialog box, if you want a backup for your cluster select 'Yes' from the 'Create final backup' dropdown menu, provide a name for the cluster backup, then click on 'Delete'.
