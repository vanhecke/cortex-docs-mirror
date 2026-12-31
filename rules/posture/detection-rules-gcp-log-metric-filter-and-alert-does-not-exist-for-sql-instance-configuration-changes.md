# GCP Log metric filter and alert does not exist for SQL instance configuration changes
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_CLOUD_METRICS
Clouds: GCP
FID: 60000405
FType: GCP Log metric filter and alert does not exist for SQL instance configuration changes
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-log-metric-filter-and-alert-does-not-exist-for-sql-instance-configuration-changes

## Description

Absence of a log metric filter and alert for SQL instance configuration changes hinders rapid detection of unauthorized or erroneous modifications, increasing the risk of security incidents and operational disruptions. SQL instances are critical components, and their configuration settings dictate security posture and data access. Without robust logging and alerting mechanisms, any unauthorized or accidental modification to an SQL instance's configuration can easily bypass existing controls. An attacker could alter network rules, database user permissions, or expose sensitive data by manipulating instance settings without immediate detection, leading to potential data compromise or service outages. Unmonitored configuration changes can result in significant data loss, unauthorized access, and compliance failures. The misconfiguration can severely impact data integrity and availability, leading to prolonged downtime and extensive recovery efforts. Implementing a metric filter and alert provides immediate notification of any deviation from the secure baseline, enabling prompt investigation and remediation to mitigate potential damage effectively. To mitigate this risk, create a log metric filter designed to capture all 'SQL instance configuration change' events within your environment. Configure an associated alert to notify security teams immediately when such events occur. This proactive approach ensures that any modification, whether legitimate or malicious, is promptly identified, allowing for swift action to validate changes and revert unauthorized alterations.

## Remediation

Sign in to GCP Console Navigate to 'Logs-based metrics' under the 'Logging' section. Click on 'CREATE METRIC'. Provide 'Metric Type' and 'Details'. In 'Filter selection', add filter as protoPayload.methodName="cloudsql.instances.update" Click on 'CREATE METRIC'. Under 'User-defined metrics' section, choose the metric you created in step 6 and click on the kebab menu (Vertical 3 dots) on the right side of the metrics Click on 'Create alert from metric'; it will navigate to 'Create alerting policy' under the section 'Monitoring'. Add the metric name created above if not auto-filled in the Monitoring filter. Choose an appropriate value for other alert condition parameters as desired. Then Click on 'NEXT' Configure all alert trigger settings as desired. Then Click on 'NEXT' Configure notifications as desired and provide an appropriate name for the alert policy. Then Click on 'NEXT' Click on 'CREATE POLICY'.
