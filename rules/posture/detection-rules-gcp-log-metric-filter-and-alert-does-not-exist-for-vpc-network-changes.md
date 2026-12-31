# GCP Log metric filter and alert does not exist for VPC network changes
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_CLOUD_METRICS
Clouds: GCP
FID: 60000403
FType: GCP Log metric filter and alert does not exist for VPC network changes
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-log-metric-filter-and-alert-does-not-exist-for-vpc-network-changes

## Description

Absence of log metric filters and alerts for VPC network changes presents a critical security misconfiguration, leaving network modifications unmonitored and potentially undetected. VPC network configurations, including insertionsb, patching, deletions, and peering modifications, are foundational to infrastructure security. Without dedicated log metric filters and real-time alerts, critical changes within the network could go unnoticed. This lack of visibility enables attackers to alter network routes, estalish unauthorized access points, or exfiltrate data by manipulating traffic flows, all without immediate detection, compromising the entire environment. An unmonitored network allows misconfigurations to persist, leading to severe impacts like data breaches, service disruptions, and unauthorized resource access. Attackers exploiting such blind spots can establish persistence or pivot laterally. Implementing proactive monitoring provides immediate awareness of any network alteration, enabling rapid incident response and maintaining a strong security posture, which is essential for preserving data confidentiality, integrity, and availability. Establish log metric filter and associated alert configuration to monitor all VPC network configuration activities. This practice ensures that any unauthorized or accidental alterations trigger immediate notifications, facilitating swift investigation and remediation to prevent potential security incidents or service disruptions.

## Remediation

Sign in to GCP Console Navigate to 'Logs-based metrics' under the 'Logging' section. Click on 'CREATE METRIC'. Provide 'Metric Type' and 'Details'. In 'Filter selection', add filter as resource.type="gce_network" AND protoPayload.methodName:"compute.networks.insert" OR protoPayload.methodName:"compute.networks.patch" OR protoPayload.methodName:"compute.networks.delete" OR protoPayload.methodName:"compute.networks.removePeering" OR protoPayload.methodName:"compute.networks.addPeering" Click on 'CREATE METRIC'. Under 'User-defined metrics' section, choose the metric you created in step 6 and click on the kebab menu (Vertical 3 dots) on the right side of the metrics Click on 'Create alert from metric'; it will navigate to 'Create alerting policy' under the section 'Monitoring'. Add the metric name created above if not auto-filled in the Monitoring filter. Choose an appropriate value for other alert condition parameters as desired. Then Click on 'NEXT' Configure all alert trigger settings as desired. Then Click on 'NEXT' Configure notifications as desired and provide an appropriate name for the alert policy. Then Click on 'NEXT' Click on 'CREATE POLICY'.
