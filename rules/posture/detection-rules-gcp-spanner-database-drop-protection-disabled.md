# GCP Spanner Database drop protection disabled
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_CLOUD_SPANNER_DATABASE
Clouds: GCP
FID: 60001528
FType: GCP Spanner Database drop protection disabled
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-spanner-database-drop-protection-disabled

## Description

GCP Spanner databases lacking drop protection face a significant misconfiguration, leaving critical data susceptible to accidental or malicious deletion, directly impacting data integrity and availability. GCP Spanner database is a critical, globally distributed database service. The 'drop protection' setting, when disabled, removes a crucial safeguard against database or configuration removal. An attacker gaining unauthorized access or an insider with malicious intent could exploit this misconfiguration to intentionally delete entire Spanner databases. Similarly, an accidental command or script execution by an authorized user could lead to the same catastrophic outcome. The impact of a Spanner database deletion due to this misconfiguration is severe, potentially resulting in irreversible data loss, prolonged service outages, and significant financial repercussions. Critical applications relying on the database would cease to function, causing major business disruption. Enabling drop protection acts as a vital last line of defense, preventing such destructive actions and ensuring the continuity and integrity of mission-critical data. To mitigate this risk, it is essential to enable drop protection for all Spanner databases. Regularly review Spanner instance configurations to ensure this safeguard remains active. Implement automated checks to detect instances where drop protection is disabled and enforce policies that mandate its enablement across the environment, thereby securing critical data assets.

## Remediation

Manual steps: Google Cloud Spanner Database - Manual remediation steps: To enable drop protection on a cloud spanner database, use the below CLI command: gcloud spanner databases update <DATABASE_ID> --instance=<INSTANCE_ID> --enable-drop-protection Please refer to the URL mentioned below for more details on how to enable drop protection: https://cloud.google.com/spanner/docs/prevent-database-deletion#enable Please refer to the URL mentioned below for more details on the cloud spanner update command: https://cloud.google.com/sdk/gcloud/reference/spanner/databases/update
