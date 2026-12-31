# Forward logs and data from Cortex to external services
> Send Cortex logs and data to external services.
Applies to: CLOUD-PM CLOUD-RT
src: cortex-cloud-posture-management/onboard-and-configure/post-deployment-steps/set-up-your-environment/data-and-log-forwarding/forward-logs-and-data-from-cortex-cloud-to-external-services, cortex-cloud-runtime-security/onboard-and-configure/post-deployment-steps/set-up-your-environment/data-and-log-forwarding/forward-logs-and-data-from-cortex-cloud-to-external-services

You can forward logs, cases, and issues from Cortex to an external service. By forwarding logs and data, you can manage alerts and investigations in external systems and meet data retention requirements. Available services include the following:

* **Slack channel and/or syslog receiver:** Configure the external application with Cortex. After the application is configured, configure notification forwarding, specifying the data/log type you want to forward.
* **Email distribution list:** Configure notification forwarding, specifying the data/log type you want to forward.
* **Splunk, Amazon SQS, Amazon S3, and Webhook:** Only cases and issues can be forwarded to these services. The external application must be configured in Cortex and egress configured in the Cortex Gateway before forwarding to these services.
* **AWS Security Hub:** Only issues can be forwarded to AWS Security Hub. The external application must be configured in Cortex before forwarding. You don't need to configure egress in the Cortex Gateway.

The following table shows the log types supported for each notification type:

| Data/log type | Email | Slack | Syslog | Splunk, Amazon SQS, Amazon S3, Webhook | AWS Security Hub |
|---|---|---|---|---|---|
| Issues | ✓ | ✓ | ✓ | ✓ | ✓ |
| Cases | ✓ | ✓ | — | ✓ | — |
| Management Audit Logs | ✓ | — | ✓ | — | — |
