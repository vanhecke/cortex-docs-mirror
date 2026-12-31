# GCP Log metric filter and alert does not exist for VPC Network Firewall rule changes
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_CLOUD_METRICS
Clouds: GCP
FID: 60000401
FType: GCP Log metric filter and alert does not exist for VPC Network Firewall rule changes
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-log-metric-filter-and-alert-does-not-exist-for-vpc-network-firewall-rule-changes

## Description

Absence of GCP log metric filters and alerts for VPC Network Firewall rule modifications presents a significant security misconfiguration. VPC Network Firewall rules govern network traffic flow, and unauthorized changes can severely impact security and availability. Without real-time monitoring and alerting on rule modifications (additions, deletions, or updates), organizations are vulnerable to undetected attacks, misconfigurations, and performance issues. This oversight creates an opportunity for attackers to bypass security controls or disrupt critical services. The impact of unmonitored firewall changes includes potential data exfiltration, service outages, and regulatory non-compliance. Implementing comprehensive monitoring ensures the integrity and security of the network infrastructure by enabling prompt detection of any unauthorized or malicious alterations. This proactive approach is essential for maintaining a strong security posture. To mitigate this misconfiguration, it is crucial to configure log metric filters and alerts for all network firewall rule changes. This best practice provides real-time visibility into modifications, facilitating immediate response to suspicious activity and ensuring continuous control over network security.

## Remediation

Sign in to GCP Console Navigate to 'Logs-based metrics' under the 'Logging' section. Click on 'CREATE METRIC'. Provide 'Metric Type' and 'Details'. In 'Filter selection', add filter as resource.type="gce_firewall_rule" AND protoPayload.methodName:"compute.firewalls.patch" OR protoPayload.methodName:"compute.firewalls.insert" OR protoPayload.methodName:"compute.firewalls.delete" Click on 'CREATE METRIC'. Under 'User-defined metrics' section, choose the metric you created in step 6 and click on the kebab menu (Vertical 3 dots) on the right side of the metrics Click on 'Create alert from metric'; it will navigate to 'Create alerting policy' under the section 'Monitoring'. Add the metric name created above if not auto-filled in the Monitoring filter. Choose an appropriate value for other alert condition parameters as desired. Then Click on 'NEXT' Configure all alert trigger settings as desired. Then Click on 'NEXT' Configure notifications as desired and provide an appropriate name for the alert policy. Then Click on 'NEXT' Click on 'CREATE POLICY'.
