---
description: >-
  Follow the IBM Cloud onboarding wizard and Cortex XSIAM creates a custom
  Terraform authentication template to be deployed in IBM Cloud.
tags:
  - cortex-xsiam
  - data-ingestion
  - onboarding
---

# IBM Cloud cloud onboarding

Cortex XSIAM onboarding is the process of connecting your IBM Cloud account to Cortex XSIAM so it can continuously monitor your cloud resources. You gain visibility into your IBM Cloud infrastructure through resource discovery.

IBM Cloud doesn't support keyless trust between cloud providers, so IBM Cloud onboarding works differently from the other cloud service providers. The Terraform authentication template creates a read-only service ID in your IBM Cloud account and an API key for it. You then provide the API key to Cortex XSIAM, which stores it encrypted and uses it to read your account configuration.

Onboarding an IBM Cloud account follows this flow:

1. Run the IBM Cloud onboarding wizard in Cortex XSIAM. Cortex XSIAM creates a cloud instance in Pending status and generates a Terraform authentication template.
2. Download the template and run it with Terraform. The template creates the read-only service ID, its access policies, and an API key.
3. Manually connect the pending cloud instance by entering the Terraform outputs in Cortex XSIAM. The instance connects and the first discovery scan starts.

The following topics describe the available capabilities, the resources created, the security model, and the step-by-step onboarding process.
