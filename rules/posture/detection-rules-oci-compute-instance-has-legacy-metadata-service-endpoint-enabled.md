# OCI Compute Instance has Legacy MetaData service endpoint enabled
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: OCI_COMPUTE_INSTANCE
Clouds: OCI
FID: 60000487
FType: OCI Compute Instance has Legacy MetaData service endpoint enabled
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/oci-compute-instance-has-legacy-metadata-service-endpoint-enabled

## Description

Oracle Cloud Infrastructure (OCI) Compute Instances with the legacy Instance Metadata Service (IMDSv1) enabled are vulnerable to unauthorized access and data breaches. IMDSv1 lacks robust authentication mechanisms compared to IMDSv2, increasing the risk of attackers exploiting this misconfiguration to gain sensitive information about the instance or even compromise the entire system. The Instance Metadata Service provides metadata about the instance, including its identity, configuration, and security credentials. Disabling IMDSv1 and enabling IMDSv2 enhances security by requiring stronger authentication methods, reducing the attack surface, and mitigating the risk of unauthorized access to sensitive instance data. Failure to enforce this best practice leaves instances susceptible to attacks leveraging the legacy, less secure endpoint. A successful attack could lead to data exfiltration, unauthorized modification of instance settings, lateral movement within the cloud environment, and ultimately a complete system compromise. The impact can range from minor operational disruptions to significant financial and reputational damage. Using IMDSv2 strengthens security posture and protects against potential exploits. To remediate this misconfiguration, disable the legacy IMDSv1 endpoint on all OCI Compute Instances. Ensure all instances are configured to use IMDSv2 and implement appropriate network security controls, such as restricting access to the instance metadata service using security lists or network policies, to further minimize the risk. Regularly review and audit instance configurations to maintain a secure cloud environment.

## Remediation

Login to the OCI Console Type the resource reported in the alert into the Search box at the top of the Console. Click the resource reported in the alert from the Resources submenu In the Instance Details section, next to Instance Metadata Service, click Edit. For the Allowed IMDS version, select the Version 2 only option. Click Save Changes. Note : If you disable IMDSv1 on an instance that does not support IMDSv2, you might not be able to connect to the instance when you launch it. To re enable IMDSv1: using the Console, on the Instance Details page, next to Instance Metadata Service, click Edit. Select the Version 1 and version 2 option, save your changes, and then restart the instance. Using the API, use the UpdateInstance operation. FMI : https://docs.cloud.oracle.com/en-us/iaas/Content/Compute/Tasks/gettingmetadata.htm#upgrading-v2
