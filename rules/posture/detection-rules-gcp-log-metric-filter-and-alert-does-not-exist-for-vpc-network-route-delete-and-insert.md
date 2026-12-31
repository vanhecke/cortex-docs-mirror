# GCP Log metric filter and alert does not exist for VPC network route delete and insert
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_CLOUD_METRICS
Clouds: GCP
FID: 60000727
FType: GCP Log metric filter and alert does not exist for VPC network route delete and insert
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-log-metric-filter-and-alert-does-not-exist-for-vpc-network-route-delete-and-insert

## Description

Critical network misconfigurations can go unnoticed without proper monitoring for changes in VPC network routes. Undetected route alterations could facilitate unauthorized traffic redirection, impacting network segmentation and data flow integrity within the cloud environment. Cloud environments rely on VPC network routes to dictate traffic flow. Without a log metric filter and alert for route deletion and insertion events, unauthorized modifications can occur undetected. An attacker who gains access could manipulate these routes to divert network traffic, bypass existing security controls like firewalls, or redirect sensitive data to an unintended destination, potentially an exfiltration point. The misconfiguration of unmonitored VPC route changes can lead to severe impacts, including data breaches through traffic redirection, unauthorized access to internal services, and significant service disruptions. Implementing monitoring ensures that any unauthorized or accidental route changes are immediately flagged, enabling security teams to respond swiftly, prevent potential compromises, and maintain adherence to security policies and compliance requirements. To mitigate this misconfiguration, implement robust log metric filters and corresponding alerts for all VPC network route deletion and insertion activities. These filters should capture events indicative of route changes, triggering immediate notifications. Integrating these alerts into your security operations center (SOC) or incident response workflow will ensure prompt investigation and remediation of any suspicious or unauthorized route modifications, safeguarding network integrity.

## Remediation

Sign in to GCP Console Navigate to 'Logs-based metrics' under the 'Logging' section. Click on 'CREATE METRIC'. Provide 'Metric Type' and 'Details'. In 'Filter selection', add filter as resource.type="gce_route" AND (protoPayload.methodName:"compute.routes.delete" OR protoPayload.methodName:"compute.routes.insert") Click on 'CREATE METRIC'. Under 'User-defined metrics' section, choose the metric you created in step 6 and click on the kebab menu (Vertical 3 dots) on the right side of the metrics Click on 'Create alert from metric'; it will navigate to 'Create alerting policy' under the section 'Monitoring'. Add the metric name created above if not auto-filled in the Monitoring filter. Choose an appropriate value for other alert condition parameters as desired. Then Click on 'NEXT' Configure all alert trigger settings as desired. Then Click on 'NEXT' Configure notifications as desired and provide an appropriate name for the alert policy. Then Click on 'NEXT' Click on 'CREATE POLICY'.
