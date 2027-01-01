---
description: >-
  Review the Google Cloud role that Cortex Data Security uses to receive
  messages about new scan data in an outpost.
tags:
  - cortex-data-security
---

# Pub/Sub Subscriber (roles/pubsub.subscriber)

Google Cloud predefined role that lets Cortex Data Security receive messages from the outpost's Pub/Sub subscription. The messages tell Cortex Data Security that new scan data is available in a communication bucket.

|                  |                                                             |
| ---------------- | ----------------------------------------------------------- |
| Created          | For every outpost.                                          |
| Assigned to      | The Cortex Data Security service account (`cortex-engine`). |
| Assignment scope | The outpost's Pub/Sub subscription only.                    |
| Used by          | Cortex Data Security, to find out when scan data is ready.  |

**`roles/pubsub.subscriber` permissions:**

| Permission                | Purpose                                                                                                                                                                                                                      |
| ------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `roles/pubsub.subscriber` | Consume messages from Pub/Sub subscriptions. This facilitates event-driven communication, allowing the Cortex Engine to receive notifications about bucket events or scanning triggers for the bucket-communication process. |
