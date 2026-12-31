# GCP SQL Instances without any Label information
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_CLOUD_SQL_DB_INSTANCE
Clouds: GCP
FID: 60000070
FType: GCP SQL Instances without any Label information
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-sql-instances-without-any-label-information

## Description

Unlabeled Google Cloud SQL instances pose a significant security risk by hindering identification, organization, and access management. These instances lack crucial metadata for efficient management and auditing, increasing the attack surface. Google Cloud SQL instances require labels for proper organization and resource tracking. Without labels, identifying specific instances becomes difficult, impeding security investigations and incident response. This lack of metadata also increases the risk of misconfigurations and unauthorized access, potentially leading to data breaches or service disruptions. The impact of unlabeled SQL instances includes difficulty in auditing, compliance violations, and increased vulnerability to attacks due to poor resource management. Implementing proper labeling allows for streamlined access control, easier identification of compromised resources, and improved security posture. To mitigate this, apply descriptive labels to all Google Cloud SQL instances. These labels should categorize instances by environment (e.g., production, development, testing), owner, and purpose. Regularly review and update labels to maintain accuracy and ensure effective resource management.

## Remediation

Manual steps: Google Cloud SQL DB Instance - Manual remediation steps: Login to GCP Console. On left Navigation, Click on SQL Select the reported SQL instance. Click on EDIT, Add labels with the appropriate Key:Value information. Click Save
