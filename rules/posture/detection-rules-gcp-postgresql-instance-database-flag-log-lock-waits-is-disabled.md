# GCP PostgreSQL instance database flag log_lock_waits is disabled
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_CLOUD_SQL_DB_INSTANCE
Clouds: GCP
FID: 60000412
FType: GCP PostgreSQL instance database flag log_lock_waits is disabled
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-postgresql-instance-database-flag-log-lock-waits-is-disabled

## Description

PostgreSQL instances with the log_lock_waits flag disabled are susceptible to performance degradation and potential attacks. This misconfiguration allows attackers to exploit resource starvation by holding locks excessively, impacting application performance and potentially causing denial-of-service. The log_lock_waits flag in Google Cloud Platform (GCP) PostgreSQL instances controls logging of lock wait events. Disabling this flag prevents monitoring of lock contention, hindering the detection of performance bottlenecks and malicious activities aimed at resource exhaustion. Attackers can leverage this lack of visibility to execute prolonged lock-holding attacks, impacting database availability and performance. A disabled log_lock_waits flag leaves the database vulnerable to performance issues and subtle attacks that are hard to detect. Enabling this flag provides crucial insights into database activity, facilitating the timely identification and mitigation of performance problems and malicious attempts to monopolize resources. This proactive approach enhances database security and resilience. To mitigate this misconfiguration, ensure the log_lock_waits flag is enabled on all GCP PostgreSQL instances. Regularly review database logs for unusual lock wait times, indicating potential performance problems or malicious activity. Implementing robust monitoring and alerting systems that trigger on significant increases in lock wait times is crucial for proactive threat detection and response.

## Remediation

Log in to GCP console Navigate SQL Instances page Click on reported PostgreSQL instance Click EDIT NOTE: If the instance is stopped, You need to START instance first to edit the configurations, then Click on EDIT. If the flag has not been set on the instance, Under 'Configuration options', click on 'Add item' in 'Flags' section, choose the flag 'log_lock_waits' from the drop-down menu and set the value as 'On' OR If the flag has been set to off, Under 'Configuration options', In 'Flags' section choose the flag 'log_lock_waits' and set the value as 'On' Click Save
