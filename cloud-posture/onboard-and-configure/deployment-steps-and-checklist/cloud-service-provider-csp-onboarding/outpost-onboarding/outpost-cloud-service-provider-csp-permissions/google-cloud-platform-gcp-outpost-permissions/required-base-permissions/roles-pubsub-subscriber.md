---
description: >-
  Review the Google Cloud role that Cortex Cloud uses to receive messages about
  new scan data in an outpost.
tags:
  - cortex-cloud-posture
  - cortex-cloud
---

# Pub/Sub Subscriber (roles/pubsub.subscriber)

Google Cloud predefined role that lets Cortex Cloud receive messages from the outpost's Pub/Sub subscription. The messages tell Cortex Cloud that new scan data is available in a communication bucket.

|                  |                                                     |
| ---------------- | --------------------------------------------------- |
| Created          | For every outpost.                                  |
| Assigned to      | The Cortex Cloud service account (`cortex-engine`). |
| Assignment scope | The outpost's Pub/Sub subscription only.            |
| Used by          | Cortex Cloud, to find out when scan data is ready.  |

**`roles/pubsub.subscriber` permissions:**

| Permission                | Purpose                                                                                                                                                                                                                      |
| ------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `roles/pubsub.subscriber` | Consume messages from Pub/Sub subscriptions. This facilitates event-driven communication, allowing the Cortex Engine to receive notifications about bucket events or scanning triggers for the bucket-communication process. |
