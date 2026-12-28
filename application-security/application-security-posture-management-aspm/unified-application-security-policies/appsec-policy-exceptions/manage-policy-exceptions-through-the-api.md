---
description: Create and manage policy exceptions from automation through the public API.
tags:
  - cortex-cloud
  - appsec
---

# Manage policy exceptions through the API

Use the public API to manage policy exceptions from automation, for example to create time-bound policy exceptions from a ticketing workflow. The API enforces the same validation and approval rules as the console. A policy exception created with an API key that holds the **Approval** permission is approved immediately. To keep independent review for automated policy exceptions, use an API key whose role does not include **Approval**.

This page is an operation reference only. For complete API details, including request bodies and response schemas, see the [ASPM, CI/CD, and Application Security Overview](https://app.gitbook.com/s/ZuJbX2x7VQJhNovscCwE/aspm-cicd-and-application-security/application-security-overview "mention").

All endpoints are relative to `/public_api/appsec/v1/policies/exceptions`.

| Operation     | Method   | Endpoint       | Description                                                                                                                                                                                   |
| ------------- | -------- | -------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Create        | `POST`   | `/`            | Creates a policy exception. Returns `201` with the policy exception, including its `id` and `status`. The status is `APPROVED` if the caller holds **Approval**, otherwise `PENDING_APPROVAL` |
| List          | `GET`    | `/`            | Returns all policy exceptions                                                                                                                                                                 |
| Update        | `PATCH`  | `/{id}`        | Updates the supplied fields and returns the policy exception. The status does not change                                                                                                      |
| Change status | `POST`   | `/{id}/status` | Approves or rejects a policy exception. Requires **Approval**. Returns `204`                                                                                                                  |
| Delete        | `DELETE` | `/{id}`        | Permanently deletes a policy exception in any status. Returns `204`                                                                                                                           |

Bind policy exceptions to policies from either side:

* **Policy exception side**: Set the `bindings` field. On `PATCH`, `bindings` replaces the whole array. To add one policy, send the complete list of policies the policy exception should cover
* **Policy side**: Set `exceptionIds` on the Application Security policy create or update request. `exceptionIds` replaces the policy's full set of attached policy exceptions. Only approved, unexpired policy exceptions with `SPECIFIC` binding can be attached. Global policy exceptions apply automatically

{% hint style="danger" %}
#### Caution

The API shows no confirmation dialog. A delete takes effect immediately. Approving a global policy exception with no end date, by a create call from an **Approval** holder or by a status change to `APPROVED`, can resolve the open issues that match its conditions at the next periodic scan. To stop a policy exception and keep its record, change its status to `REJECTED`.
{% endhint %}

{% hint style="warning" %}
#### Important

An approver's `PATCH` to an approved policy exception takes effect at the next scan without a new approval. Through the API, an approver can also `PATCH` a **Rejected** policy exception, which the console does not offer.
{% endhint %}
