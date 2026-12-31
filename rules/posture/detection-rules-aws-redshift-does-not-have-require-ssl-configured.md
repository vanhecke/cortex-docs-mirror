# AWS Redshift does not have require_ssl configured
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: REDSHIFT_CLUSTER
Clouds: AWS
FID: 60000040
FType: AWS Redshift does not have require_ssl configured
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1600 (T1600)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-redshift-does-not-have-require-ssl-configured

## Description

Untrusted connections to AWS Redshift clusters pose a significant security risk, enabling eavesdropping and data manipulation during transit. Redshift databases lacking 'require_ssl' configuration allow connections without encryption, exposing sensitive data to interception. AWS Redshift's 'require_ssl' setting dictates whether SSL/TLS encryption is mandatory for all connections. Disabling this setting exposes data transmitted to and from the Redshift cluster to potential attacks such as man-in-the-middle attacks, data breaches, and unauthorized access. Attackers can intercept sensitive data during transit without encryption. The impact of this misconfiguration is the exposure of sensitive data stored within the Redshift database to unauthorized access and modification. Maintaining data confidentiality and integrity mandates enforcing encrypted connections. Requiring SSL/TLS for all connections ensures that data remains protected during transit. To mitigate this risk, enforce the 'require_ssl' setting for all AWS Redshift clusters. Regularly review and update cluster configurations to ensure this setting remains enabled.

## Remediation

Manual steps: Redshift Cluster - Manual remediation steps: Login to the AWS and navigate to the 'Amazon Redshift' service. Expand the identified 'Redshift' cluster and make a note of the 'Cluster Parameter Group' In the navigation panel, click on the 'Parameter group'. Select the identified 'Parameter Group' and click on 'Edit Parameters'. Review the require_ssl flag. Update the parameter 'require_ssl' to true and save it. Note: If the current parameter group is a Default parameter group, it cannot be edited. You will need to create a new parameter group and point it to an affected cluster.
