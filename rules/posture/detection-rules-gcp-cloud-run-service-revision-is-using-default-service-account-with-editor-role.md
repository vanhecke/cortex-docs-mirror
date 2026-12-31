# GCP Cloud Run service revision is using default service account with editor role
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_CLOUD_RUN_REVISION
Clouds: GCP
FID: 60000912
FType: GCP Cloud Run service revision is using default service account with editor role
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-cloud-run-service-revision-is-using-default-service-account-with-editor-role

## Description

Cloud Run service revisions using the default service account with the 'editor' role present a significant security risk. This misconfiguration allows the service revision excessive privileges, potentially leading to data breaches or unauthorized resource modification. The default service account in Google Cloud Platform (GCP) is automatically created and assigned the 'editor' role by default for Cloud Run unless explicitly changed. This broad access enables the service revision to perform actions beyond its operational needs. Attackers exploiting this could escalate privileges and compromise the entire GCP environment. The impact of this misconfiguration includes data exfiltration, unauthorized resource modification, and potentially complete system compromise. Restricting access to only necessary permissions significantly reduces the attack surface and improves the overall security posture. Following the principle of least privilege is crucial for robust cloud security. To mitigate this, explicitly grant only the necessary permissions to the service account used by Cloud Run service revisions. Create a dedicated service account with a custom role defining only the required permissions. Regularly review and audit service account permissions to ensure adherence to the principle of least privilege.

## Remediation

Manual steps: Google Cloud Run Revision - Manual remediation steps: Changing a service account of an existing cloud run service revision is impossible. The service revision can be deleted and a new revision with appropriate permissions can be deployed. To delete a cloud run service revision that is serving traffic, please refer to the steps below: Login to the GCP console Navigate to the 'Cloud Run' service Click on the cloud run service on whose revision, alert is generated Go to the 'REVISIONS' tab Click on 'MANAGE TRAFFIC' Click on the delete icon in front of the alerting revision. Adjust traffic distribution appropriately. Click on 'Save' Under the 'REVISIONS' tab, click the actions button (three dots) in front of the alerting revision. Click 'Delete' Click 'DELETE' To delete a cloud run service revision that is not serving any traffic, please refer to the steps below: Login to the GCP console Navigate to the 'Cloud Run' service Click on the cloud run service on whose revision, alert is generated Go to the 'REVISIONS' tab Under the 'REVISIONS' tab, click the actions button (three dots) in front of the alerting revision. Click 'Delete' Click 'DELETE'
