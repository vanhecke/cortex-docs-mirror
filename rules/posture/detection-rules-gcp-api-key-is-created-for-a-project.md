# GCP API key is created for a project
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: GOOGLE_CLOUD_PROJECT
Clouds: GCP
FID: 60000737
FType: GCP API key is created for a project
GenFinding: yes
Tactic: TA0006 (TA0006)
Tech: T1552 (T1552)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/gcp-api-key-is-created-for-a-project

## Description

The creation of API keys for a project presents a security concern due to their public visibility and potential for unauthorized access, bypassing robust authentication mechanisms. API keys, when used in a project, act as credentials for accessing various services. Unlike standard authentication flows that involve dynamic tokens and user context, API keys are static and can be embedded directly into client-side code or applications. This setup significantly increases the risk of the key being exposed through source code inspection, network traffic interception, or compromised client devices. An exposed API key can be leveraged by malicious actors to make unauthorized calls to associated APIs, potentially leading to data exfiltration or service abuse. The misconfiguration of relying solely on API keys can result in significant financial penalties from unexpected service usage, data breaches, and reputational damage. An attacker with a compromised API key could impersonate the application or user, accessing sensitive data or consuming resources at the organization's expense. The best practice is to adopt stronger, more dynamic authentication methods to ensure credentials are not easily discoverable or reusable, limiting the attack surface. To mitigate this risk, prioritize standard authentication flows such as OAuth 2.0, which provide secure token-based access without exposing long-lived secrets. If API keys are absolutely necessary for specific use cases, implement strict API restrictions, limiting their scope to only the required APIs and IP addresses. Additionally, enforce API key rotation policies and monitor their usage for any anomalous activity.

## Remediation

Manual steps: GCP Project - Manual remediation steps: Use of API keys is generally considered as less secure authentication mechanism and should be avoided. A secure authentication mechanism should be used. Follow the below mentioned URL to evaluate an alternate, suitable authentication mechanism: https://cloud.google.com/endpoints/docs/openapi/authentication-method To delete an API Key: Log in to google cloud console Navigate to section 'Credentials', under 'APIs & Services'. To delete API Key, go to 'API Keys' section, click the Actions button (three dots) in front of key name. Click on 'Delete API key' button. In the 'Delete credential' dialog, click 'DELETE' button. Note: Deleting API keys might break dependent applications. It is recommended to thoroughly review and evaluate the impact of API key before deletion.
