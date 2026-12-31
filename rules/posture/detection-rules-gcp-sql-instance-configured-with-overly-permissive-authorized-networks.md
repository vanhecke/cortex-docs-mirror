# GCP SQL instance configured with overly permissive authorized networks
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_CLOUD_SQL_DB_INSTANCE
Clouds: GCP
FID: 60000073
FType: GCP SQL instance configured with overly permissive authorized networks
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-sql-instance-configured-with-overly-permissive-authorized-networks

## Description

Overly permissive authorized networks on Google Cloud SQL instances allow unauthorized access, potentially leading to data breaches or service disruptions. Cloud SQL instances utilize authorized networks to restrict access based on IP ranges. A misconfiguration, such as using a broadly defined network like '0.0.0.0/0', exposes the instance to connections from any IP address globally. This significantly increases the attack surface, enabling malicious actors to easily connect and potentially compromise the database. The impact of this misconfiguration is substantial, ranging from data exfiltration and modification to complete database takeover. Restricting access to only necessary IP addresses or using the Cloud SQL Proxy mitigates this risk. This best practice ensures only authorized clients can access the database, minimizing the risk of unauthorized access and improving overall security posture. To remediate this, explicitly list specific IP addresses or IP ranges in the authorized networks for each Cloud SQL instance. Consider using the Cloud SQL Proxy for secure connections from your applications, eliminating the need to expose the database publicly. Regularly review and update authorized networks to maintain a strong security posture and reflect current needs.

## Remediation

Manual steps: Google Cloud SQL DB Instance - Manual remediation steps: Login to GCP Portal Navigate to the 'Instances' page on section 'SQL'(Left Panel) Click on the alerted instance name Select the 'Connections' tab on the left panel Inspect for the networks added as Authorized Networks If any public IP is set for 'Authorized networks', review and delete the network by clicking the delete icon on the network Click on 'DONE'. Click on 'SAVE'.
