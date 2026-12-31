# Azure ACR HTTPS not enabled for webhook
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: CONTAINER_REGISTRY
Clouds: AZURE
FID: 60000279
FType: Azure ACR HTTPS not enabled for webhook
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1600 (T1600)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-acr-https-not-enabled-for-webhook

## Description

Unsecured Azure Container Registry (ACR) webhooks expose sensitive data during container image pushes, leading to data breaches and unauthorized access. Webhooks using HTTP instead of HTTPS transmit data in plain text, easily intercepted by attackers. Azure Container Registry's webhook feature allows automated notifications upon container image events. However, configuring webhooks with HTTP instead of HTTPS introduces a significant security risk. Attackers can easily eavesdrop on HTTP traffic, stealing sensitive information like authentication tokens and potentially manipulating webhook payloads to execute malicious actions. A misconfiguration allowing unencrypted webhook communication can result in data breaches, unauthorized deployments, and supply chain attacks. Requiring HTTPS encrypts communication, ensuring data confidentiality and integrity, protecting against unauthorized access and manipulation of sensitive information. To mitigate this, always configure ACR webhooks to use HTTPS. Verify that all webhook endpoints utilize secure HTTPS connections. Regularly review and update webhook configurations to ensure only trusted endpoints are used.

## Remediation

Manual steps: Container Registry - Manual remediation steps: Update your container registry webhook URI to use HTTPS. Sign in to the Azure portal. Navigate to the container registry in which you want to modify the webhook. Under Services, select Webhooks. Select your existing webhook. Near the top of the next window pane, select Configure. Under Service URI in the next window, modify your URI to use https:// and click Save.
