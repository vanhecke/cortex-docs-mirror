# GCP Log metric filter and alert does not exist for VPC network route changes
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_CLOUD_METRICS
Clouds: GCP
FID: 60000402
FType: GCP Log metric filter and alert does not exist for VPC network route changes
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-log-metric-filter-and-alert-does-not-exist-for-vpc-network-route-changes

## Description

Unmonitored changes to Virtual Private Cloud (VPC) network routes present a significant misconfiguration, potentially allowing unauthorized traffic redirection. The absence of a log metric filter and alert for network route changes leaves a critical blind spot in network security. Attackers could exploit this by inserting new routes to redirect sensitive internal traffic to an untrusted IP or a compromised host, effectively bypassing established security controls. Conversely, deleting legitimate routes could disrupt services or isolate critical assets, leading to a denial-of-service condition. This misconfiguration makes it difficult to detect and respond to malicious network manipulation. The impact of such a misconfiguration includes unauthorized data access, potential data exfiltration, and severe service disruption. Without timely alerts, malicious route changes can persist undetected, allowing attackers extended dwell time. Implementing monitoring for route changes is crucial for maintaining network integrity, ensuring traffic flows as intended, and enabling rapid response to mitigate potential compromises. To mitigate this misconfiguration, establish a log metric filter and alarm for VPC network route changes. This proactive monitoring ensures that any unauthorized or suspicious network route modifications are identified and addressed without delay.

## Remediation

Sign in to GCP Console Navigate to 'Logs-based metrics' under the 'Logging' section. Click on 'CREATE METRIC'. Provide 'Metric Type' and 'Details'. In 'Filter selection', add filter as resource.type="gce_route" AND jsonPayload.event_subtype="compute.routes.delete" OR jsonPayload.event_subtype="compute.routes.insert" Click on 'CREATE METRIC'. Under 'User-defined metrics' section, choose the metric you created in step 6 and click on the kebab menu (Vertical 3 dots) on the right side of the metrics Click on 'Create alert from metric'; it will navigate to 'Create alerting policy' under the section 'Monitoring'. Add the metric name created above if not auto-filled in the Monitoring filter. Choose an appropriate value for other alert condition parameters as desired. Then Click on 'NEXT' Configure all alert trigger settings as desired. Then Click on 'NEXT' Configure notifications as desired and provide an appropriate name for the alert policy. Then Click on 'NEXT' Click on 'CREATE POLICY'.
