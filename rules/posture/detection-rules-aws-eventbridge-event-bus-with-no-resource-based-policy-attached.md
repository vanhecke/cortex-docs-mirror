# AWS EventBridge event bus with no resource-based policy attached
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AMAZON_EVENTBRIDGE_EVENTBUS
Clouds: AWS
FID: 60000916
FType: AWS EventBridge event bus with no resource-based policy attached
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/aws-eventbridge-event-bus-with-no-resource-based-policy-attached

## Description

AWS EventBridge custom event buses lacking resource-based policies present a significant security risk. An unconstrained event bus allows any principal within the account to publish and subscribe to events, potentially leading to unauthorized data access or modification. EventBridge, a serverless event bus service, facilitates communication between applications and services. A resource-based policy controls access to the event bus; its absence allows unrestricted access by any entity within the account. This misconfiguration exposes the event bus to unauthorized actions, enabling attackers to publish malicious events or subscribe to sensitive event streams. The impact of this misconfiguration could be widespread, ranging from data breaches to service disruptions. Attackers might inject malicious events, causing unintended actions or data corruption. Implementing a restrictive resource-based policy is crucial for limiting access to authorized entities only, enhancing security posture and preventing unauthorized event manipulation. Mitigate this risk by attaching a resource-based policy to each EventBridge custom event bus. Define explicit 'AWS:SourceArn' and 'AWS:Resources' permissions, granting access only to the intended services and IAM roles. Regularly review and update these policies to maintain a least privilege access model, and monitor for unauthorized access attempts.

## Remediation

Manual steps: Amazon EventBridge Eventbus - Manual remediation steps: To attach a resource based policy to the event bus, please follow the below steps: Log into the AWS console and navigate to the EventBridge dashboard In the left navigation pane, choose 'Event buses' Select the event bus reported Under the 'Permissions' tab, click on 'Manage permissions' Add the resource based policy JSON with permissions to grant on the event bus Click on 'Update'.
