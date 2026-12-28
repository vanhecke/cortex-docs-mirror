---
description: Send Cortex XDR logs, cases, and issues to external services.
tags:
  - cortex-xdr
---

# Forward logs and data from Cortex XDR to external services

You can forward logs, cases, and issues from Cortex XDR to an external service. By forwarding logs and data, you can manage alerts and investigations in external systems and meet data retention requirements. Available services include the following:

* **Slack channel and/or syslog receiver:** Configure the external application with Cortex XDR. After the application is configured, configure notification forwarding, specifying the data/log type you want to forward.
* **Email distribution list:** Configure notification forwarding, specifying the data/log type you want to forward.
* **Splunk, Amazon SQS, Amazon S3, and Webhook:** Only cases and issues can be forwarded to these services. The external application must be configured in Cortex XDR and egress configured in the Cortex Gateway before forwarding to these services.
*   **AWS Security Hub:** Only issues can be forwarded to AWS Security Hub. The external application must be configured in Cortex XDR before forwarding. You don't need to configure egress in the Cortex Gateway.

    <br>

The following table shows the log types supported for each notification type:

| Data/log type                                                                                                                                                               | Email | Slack | Syslog | Splunk, Amazon SQS, Amazon S3, Webhook | AWS Security Hub |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----- | ----- | ------ | -------------------------------------- | ---------------- |
| Issues                                                                                                                                                                      | ✓     | ✓     | ✓      | ✓                                      | ✓                |
| Cases                                                                                                                                                                       | ✓     | ✓     | —      | ✓                                      | —                |
| <p>Agent Audit Logs</p><div data-gb-custom-block data-tag="hint" data-style="info" class="hint hint-info"><p><strong>Notice</strong></p><p>Requires an XDR Agent.</p></div> | ✓     | —     | ✓      | —                                      | —                |
| Management Audit Logs                                                                                                                                                       | ✓     | —     | ✓      | —                                      | —                |
