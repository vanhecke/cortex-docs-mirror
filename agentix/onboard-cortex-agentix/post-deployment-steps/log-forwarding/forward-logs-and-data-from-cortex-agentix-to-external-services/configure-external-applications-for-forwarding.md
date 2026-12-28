---
description: >-
  Configure Cortex AgentiX external applications and Cortex Gateway egress for
  forwarding cases, issues, and logs to third-party services.
tags:
  - cortex-agentix
---

# Configure external applications for forwarding

Cases, issues, and logs can be forwarded to third-party external services. The external service must be configured in Cortex AgentiX before you set up notification forwarding.

Only cases and issues can be forwarded to Slack, Amazon S3, Amazon SQS, Splunk, and Webhook. Only issues can be forwarded to AWS Security Hub. Before forwarding cases or issues to Splunk, Amazon S3, Amazon SQS, or Webhook, you need to configure egress in the Cortex Gateway.

You do not need to configure egress for email, Slack, or syslog forwarding. No prior configuration is required to send data or logs to an email distribution list.

{% hint style="info" %}
You can configure external applications using either of these methods:

* Pre-configuration: Navigate to **Settings → Configurations → Integrations → External Applications** and follow the setup guide for your specific service:
  * [forward-notifications-to-amazon-sqs](configure-external-applications-for-forwarding/forward-notifications-to-amazon-sqs "mention")
  * [forward-notifications-to-amazon-s3](configure-external-applications-for-forwarding/forward-notifications-to-amazon-s3 "mention")
  * [forward-notifications-to-aws-security-hub](configure-external-applications-for-forwarding/forward-notifications-to-aws-security-hub "mention")
  * [Forward notifications to Splunk](https://app.gitbook.com/s/AEIjuYE3RXcIfmuQnBbm/onboard-cortex-xsiam/post-deployment/data-and-log-forwarding/forward-logs-and-data-from-cortex-xsiam-to-external-services/configure-external-applications-for-forwarding/forward-notifications-to-splunk "mention")
  * [Forward notifications to webhook](https://app.gitbook.com/s/AEIjuYE3RXcIfmuQnBbm/onboard-cortex-xsiam/post-deployment/data-and-log-forwarding/forward-logs-and-data-from-cortex-xsiam-to-external-services/configure-external-applications-for-forwarding/forward-notifications-to-webhook "mention")
  * [integrate-a-syslog-receiver](configure-external-applications-for-forwarding/integrate-a-syslog-receiver "mention")
  * [integrate-slack-for-outbound-notifications](configure-external-applications-for-forwarding/integrate-slack-for-outbound-notifications "mention")
* In-workflow configuration: Navigate to **Settings → Configurations → General → Notifications → Add Forwarding Notifications**. Define the configuration and notification scope, then click **Add Application** and complete the setup steps for your chosen service.
{% endhint %}
