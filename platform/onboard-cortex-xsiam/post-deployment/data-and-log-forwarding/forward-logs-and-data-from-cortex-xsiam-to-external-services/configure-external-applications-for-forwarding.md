# Configure external applications for forwarding
> Configure external applications in Cortex to forward cases, issues, and logs to email, Slack, syslog, Amazon S3, Amazon SQS, Splunk, and webhooks.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT DSPM AGENTIX
Topics: data-retention
src: cortex-xsiam/onboard-cortex-xsiam/post-deployment/data-and-log-forwarding/forward-logs-and-data-from-cortex-xsiam-to-external-services/configure-external-applications-for-forwarding, cortex-xdr/onboard-cortex-xdr/post-deployment-steps/set-up-your-environment/data-and-log-forwarding/forward-logs-and-data-from-cortex-xdr-to-external-services/configure-external-applications-for-forwarding, cortex-cloud-posture-management/onboard-and-configure/post-deployment-steps/set-up-your-environment/data-and-log-forwarding/forward-logs-and-data-from-cortex-cloud-to-external-services/configure-external-applications-for-forwarding, cortex-cloud-runtime-security/onboard-and-configure/post-deployment-steps/set-up-your-environment/data-and-log-forwarding/forward-logs-and-data-from-cortex-cloud-to-external-services/configure-external-applications-for-forwarding, data-security-documentation/onboard-and-configure/post-onboarding/set-up-your-environment/data-and-log-forwarding/forward-logs-and-data-from-cortex-cloud-to-external-services/configure-external-applications-for-forwarding, cortex-agentix/onboard-cortex-agentix/post-deployment-steps/log-forwarding/forward-logs-and-data-from-cortex-agentix-to-external-services/configure-external-applications-for-forwarding

Cases, issues, and logs can be forwarded to third-party external services. The external service must be configured in Cortex before you set up notification forwarding.

[only XSIAM XDR CLOUD-PM CLOUD-RT AGENTIX]

Only cases and issues can be forwarded to Slack, Amazon S3, Amazon SQS, Splunk, and Webhook. Only issues can be forwarded to AWS Security Hub. Before forwarding cases or issues to Splunk, Amazon S3, Amazon SQS, or Webhook, you need to configure egress in the Cortex Gateway.

[/only]

[only DSPM]

Only cases and issues can be forwarded to Slack, Amazon S3, Amazon SQS, Splunk, and Webhook. Before forwarding cases or issues to Splunk, Amazon S3, Amazon SQS, or Webhook, you need to configure egress in the Cortex Gateway.

[/only]

You do not need to configure egress for email, Slack, or syslog forwarding. No prior configuration is required to send data or logs to an email distribution list.

**Note:**
You can configure external applications using either of these methods:

[only XSIAM XDR CLOUD-PM CLOUD-RT]

* Pre-configuration: Navigate to **Settings → Configurations → Integrations → External Applications** and follow the setup guide for your specific service:
  * [forward-notifications-to-amazon-sqs](configure-external-applications-for-forwarding/forward-notifications-to-amazon-sqs.md)
  * [forward-notifications-to-amazon-s3](configure-external-applications-for-forwarding/forward-notifications-to-amazon-s3.md)
  * [forward-notifications-to-aws-security-hub](configure-external-applications-for-forwarding/forward-notifications-to-aws-security-hub.md)
  * [forward-notifications-to-splunk](configure-external-applications-for-forwarding/forward-notifications-to-splunk.md)
  * [forward-notifications-to-webhook](configure-external-applications-for-forwarding/forward-notifications-to-webhook.md)
  * [integrate-a-syslog-receiver](configure-external-applications-for-forwarding/integrate-a-syslog-receiver.md)
  * [integrate-slack-for-outbound-notifications](configure-external-applications-for-forwarding/integrate-slack-for-outbound-notifications.md)
* In-workflow configuration: Navigate to **Settings → Configurations → General → Notifications → Add Forwarding Notifications**. Define the configuration and notification scope, then click **Add Application** and complete the setup steps for your chosen service.

[/only]

[only DSPM]

* Pre-configuration: Navigate to **Settings → Configurations → Integrations → External Applications** and follow the setup guide for your specific service:
  * [Forward notifications to Amazon SQS](configure-external-applications-for-forwarding/forward-notifications-to-amazon-sqs.md)
  * [Forward notifications to Amazon S3](configure-external-applications-for-forwarding/forward-notifications-to-amazon-s3.md)
  * [Forward notifications to Splunk](configure-external-applications-for-forwarding/forward-notifications-to-splunk.md)
  * [Forward notifications to webhook](configure-external-applications-for-forwarding/forward-notifications-to-webhook.md)
  * [Integrate a syslog receiver](configure-external-applications-for-forwarding/integrate-a-syslog-receiver.md)
  * [Integrate Slack for outbound notifications](configure-external-applications-for-forwarding/integrate-slack-for-outbound-notifications.md)
* In-workflow configuration: Navigate to **Settings → Configurations → General → Notifications → Add Forwarding Notifications**. Define the configuration and notification scope, then click **Add Application** and complete the setup steps for your chosen service.

[/only]

[only AGENTIX]

* Pre-configuration: Navigate to **Settings → Configurations → Integrations → External Applications** and follow the setup guide for your specific service:
  * [forward-notifications-to-amazon-sqs](configure-external-applications-for-forwarding/forward-notifications-to-amazon-sqs.md)
  * [forward-notifications-to-amazon-s3](configure-external-applications-for-forwarding/forward-notifications-to-amazon-s3.md)
  * [forward-notifications-to-aws-security-hub](configure-external-applications-for-forwarding/forward-notifications-to-aws-security-hub.md)
  * [Forward notifications to Splunk](configure-external-applications-for-forwarding/forward-notifications-to-splunk.md)
  * [Forward notifications to webhook](configure-external-applications-for-forwarding/forward-notifications-to-webhook.md)
  * [integrate-a-syslog-receiver](../../../../onboard-cortex-agentix/post-deployment-steps/log-forwarding/forward-logs-and-data-from-cortex-agentix-to-external-services/configure-external-applications-for-forwarding/integrate-a-syslog-receiver.md)
  * [integrate-slack-for-outbound-notifications](../../../../onboard-cortex-agentix/post-deployment-steps/log-forwarding/forward-logs-and-data-from-cortex-agentix-to-external-services/configure-external-applications-for-forwarding/integrate-slack-for-outbound-notifications.md)
* In-workflow configuration: Navigate to **Settings → Configurations → General → Notifications → Add Forwarding Notifications**. Define the configuration and notification scope, then click **Add Application** and complete the setup steps for your chosen service.

[/only]
