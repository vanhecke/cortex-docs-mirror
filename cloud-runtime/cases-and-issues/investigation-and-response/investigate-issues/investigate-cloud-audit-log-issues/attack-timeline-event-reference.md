---
description: >-
  Reference for event panel fields and action status values in cloud audit log
  attack timelines.
tags:
  - cortex-cloud-runtime
  - cortex-cloud
---

# Attack timeline event reference

Event panel fields and action status values in the attack timeline of a cloud audit log issue.

### Event panel fields

The event panel shows the following fields for the selected event. A field is hidden when the event has no value for the field.

| Field                     | Description                                   |
| ------------------------- | --------------------------------------------- |
| **Source**                | Log source that recorded the event            |
| **Action name**           | Cloud operation performed                     |
| **Action status**         | Outcome of the operation                      |
| **Provider**              | Cloud provider: AWS, GCP, or Azure            |
| **Log source account**    | Cloud account that produced the log           |
| **Actor**                 | Identity that performed the operation         |
| **Actor account**         | Cloud account of the actor                    |
| **Source IP address**     | IP address the request came from              |
| **Source IP geolocation** | Country of the source IP address              |
| **Source IP ASN org**     | Network organization of the source IP address |
| **User agent**            | Client or tool that sent the request          |
| **Target asset type**     | Type of the resource acted on                 |
| **Target asset sub type** | Subtype of the resource acted on              |
| **Target asset name**     | Name of the resource acted on                 |
| **Raw event (JSON)**      | Original provider record, with **Copy**       |

### Action status values

An event shows one of the following action statuses.

| Status                | Meaning                                                            | Investigation signal                                                      |
| --------------------- | ------------------------------------------------------------------ | ------------------------------------------------------------------------- |
| **Success**           | The operation completed.                                           | Treat the operation as an effect that might need remediation.             |
| **Failed**            | The operation didn't complete.                                     | Repeated failures can show probing.                                       |
| **Error**             | The provider returned an error.                                    | Check the raw event for the error code.                                   |
| **Permission denied** | The actor didn't have permission for the operation.                | Repeated denials can show enumeration or attempts to escalate privileges. |
| **Pending**           | The operation hadn't completed when the provider logged the event. | Look for a later event with the final outcome.                            |
