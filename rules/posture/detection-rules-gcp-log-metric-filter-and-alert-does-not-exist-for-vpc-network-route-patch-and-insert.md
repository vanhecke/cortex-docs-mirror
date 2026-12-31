# GCP Log metric filter and alert does not exist for VPC network route patch and insert
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_CLOUD_METRICS
Clouds: GCP
FID: 60000726
FType: GCP Log metric filter and alert does not exist for VPC network route patch and insert
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-log-metric-filter-and-alert-does-not-exist-for-vpc-network-route-patch-and-insert

## Description

Lack of GCP Log metric filter and alert for VPC network route patch and insert events presents a significant security misconfiguration, potentially allowing unauthorized alteration of network traffic flows within the cloud environment. GCP VPC network route patch and insert activities dictate critical network traffic flow. Without a log metric filter and alert, any unauthorized modification to network routes could go undetected. An attacker compromising an account could alter routes to redirect sensitive traffic, facilitating data exfiltration, bypassing security appliances, or enabling access to internal resources, thus compromising network integrity and confidentiality. This misconfiguration can lead to severe impacts, including undetected network traffic rerouting, potential data breaches, and compromised network segmentation. Lack of visibility allows malicious actors to operate stealthily, undermining security controls. Establishing a robust monitoring mechanism provides real-time awareness of network infrastructure modifications, ensuring prompt identification and addressing of any deviation, thereby preserving network integrity and compliance. To mitigate this misconfiguration, implement a log metric filter specifically targeting network route patch and insert events. Link this filter to an alert mechanism, such as email or notification channels, for immediate notification. Regularly review these alerts to investigate any unexpected or unauthorized changes to VPC network routes. Proactive monitoring and rapid response are crucial for maintaining a secure network posture.

## Remediation

Sign in to GCP Console Navigate to 'Logs-based metrics' under the 'Logging' section. Click on 'CREATE METRIC'. Provide 'Metric Type' and 'Details'. In 'Filter selection', add filter as resource.type="gce_route" AND protoPayload.methodName="beta.compute.routes.patch" OR protoPayload.methodName="beta.compute.routes.insert" Click on 'CREATE METRIC'. Under 'User-defined metrics' section, choose the metric you created in step 6 and click on the kebab menu (Vertical 3 dots) on the right side of the metrics Click on 'Create alert from metric'; it will navigate to 'Create alerting policy' under the section 'Monitoring'. Add the metric name created above if not auto-filled in the Monitoring filter. Choose an appropriate value for other alert condition parameters as desired. Then Click on 'NEXT' Configure all alert trigger settings as desired. Then Click on 'NEXT' Configure notifications as desired and provide an appropriate name for the alert policy. Then Click on 'NEXT' Click on 'CREATE POLICY'.
