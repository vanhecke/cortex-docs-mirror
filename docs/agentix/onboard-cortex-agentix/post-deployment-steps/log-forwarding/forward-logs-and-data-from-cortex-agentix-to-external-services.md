# Forward Cortex AgentiX logs and data to external services

Path: Cortex AgentiX Documentation > Onboard Cortex AgentiX > Post-deployment steps > Log forwarding > Forward Cortex AgentiX logs and data to external services
Source: https://cortex-docs.paloaltonetworks.com/cortex-agentix/onboard-cortex-agentix/post-deployment-steps/log-forwarding/forward-logs-and-data-from-cortex-agentix-to-external-services
Products: cortex-agentix
Summary: Forward Cortex AgentiX logs, cases, and issues to Slack, syslog, email, Splunk, Amazon SQS, Amazon S3, AWS Security Hub, and webhooks.
Use Cortex AgentiX log forwarding and data forwarding to send logs, cases, and issues to external services. Forwarded data supports alert management, investigations, and data retention in external systems.

You can forward notifications to these external services:

* **Slack channel and/or syslog receiver:** Configure the external application in Cortex AgentiX. Then configure notification forwarding and select the data or log type.
* **Email distribution list:** Configure notification forwarding and select the data or log type.
* **Splunk, Amazon SQS, Amazon S3, and Webhook:** Forward cases and issues only. Configure the external application in Cortex AgentiX and egress in Cortex Gateway first.
* **AWS Security Hub:** Only issues can be forwarded to AWS Security Hub. The external application must be configured in Cortex AgentiX before forwarding. You don't need to configure egress in the Cortex Gateway.

### Supported data types by notification destination

**Issues**
- Email: ✅
- Slack: ✅
- Syslog: ✅
- Splunk, Amazon SQS, Amazon S3, Webhook: ✅
- AWS Security Hub: ✅

**Cases**
- Email: ✅
- Slack: ✅
- Syslog: —
- Splunk, Amazon SQS, Amazon S3, Webhook: ✅
- AWS Security Hub: —

**Management Audit Logs**
- Email: ✅
- Slack: —
- Syslog: ✅
- Splunk, Amazon SQS, Amazon S3, Webhook: —
- AWS Security Hub: —

**Health Issues (Deprecated)**
- Email: ✅
- Slack: ✅
- Syslog: ✅
- Splunk, Amazon SQS, Amazon S3, Webhook: —
- AWS Security Hub: —
