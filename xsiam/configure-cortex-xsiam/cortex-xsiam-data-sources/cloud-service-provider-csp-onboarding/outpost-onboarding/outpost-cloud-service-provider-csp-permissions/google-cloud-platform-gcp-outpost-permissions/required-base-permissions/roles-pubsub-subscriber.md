---
description: >-
  Review the Google Cloud role that Cortex XSIAM uses to receive messages about
  new scan data in an outpost.
tags:
  - cortex-xsiam
---

# Pub/Sub Subscriber (roles/pubsub.subscriber)

Google Cloud predefined role that lets Cortex XSIAM receive messages from the outpost's Pub/Sub subscription. The messages tell Cortex XSIAM that new scan data is available in a communication bucket.

|                  |                                                     |
| ---------------- | --------------------------------------------------- |
| Created          | For every outpost.                                  |
| Assigned to      | The Cortex XSIAM service account (`cortex-engine`). |
| Assignment scope | The outpost's Pub/Sub subscription only.            |
| Used by          | Cortex XSIAM, to find out when scan data is ready.  |

**`roles/pubsub.subscriber` permissions:**

| Permission                | Purpose                                                                                                                                                                                                                      |
| ------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `roles/pubsub.subscriber` | Consume messages from Pub/Sub subscriptions. This facilitates event-driven communication, allowing the Cortex Engine to receive notifications about bucket events or scanning triggers for the bucket-communication process. |
