# GCP PostgreSQL instance database flag log_duration is not set to on
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_CLOUD_SQL_DB_INSTANCE
Clouds: GCP
FID: 60000583
FType: GCP PostgreSQL instance database flag log_duration is not set to on
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-postgresql-instance-database-flag-log-duration-is-not-set-to-on

## Description

PostgreSQL database instances with the log_duration flag set to off are vulnerable to performance issues and potential attacks. This misconfiguration prevents logging of query execution times, hindering performance monitoring and the detection of malicious activities. The log_duration flag within a GCP PostgreSQL instance controls whether the execution time of each SQL statement is logged. Disabling this setting prevents monitoring of query performance, making it difficult to identify slow or resource-intensive queries that could indicate performance bottlenecks or malicious activity such as slowloris attacks. Attackers could exploit this lack of visibility to launch denial-of-service attacks or other performance-based exploits undetected. Without query duration logging, identifying performance problems or malicious activity becomes significantly more difficult. Resource exhaustion due to inefficient or malicious queries may go unnoticed, leading to service disruption and potential data breaches. Enabling log_duration provides crucial insights into query performance, facilitating proactive identification and mitigation of issues. To mitigate this misconfiguration, ensure the log_duration flag is set to on for all GCP PostgreSQL instances. Regularly review and monitor query execution times using the logs generated. Implementing appropriate alerting mechanisms on unusually long query durations can further improve detection capabilities and assist in identifying and addressing performance issues or potential threats promptly.

## Remediation

Log in to GCP console Navigate SQL Instances page Click on reported PostgreSQL instance Click EDIT If the flag has not been set on the instance, Under 'Customize your instance', click on 'ADD FLAG' in 'Flags' section, choose the flag 'log_duration' from the drop-down menu and set the value as 'on' OR If the flag has been set to other than on, Under 'Customize your instance', In 'Flags' section choose the flag 'log_duration' and set the value as 'on' Click on 'DONE' and then 'SAVE'
