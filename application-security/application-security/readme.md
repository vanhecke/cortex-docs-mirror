---
description: >-
  Secure applications across the SDLC with ASPM, Code Security, and Supply Chain
  Security in Cortex Cloud.
tags:
  - cortex-cloud
  - appsec
---

# Cortex Cloud Application Security

The Cortex Cloud Application Security module provides comprehensive security for your applications throughout their entire lifecycle. It offers unified visibility and control over your application's security from development through to deployment.

### Use cases

* **Application Security Posture Management (ASPM)**: Provides a consolidated view of application risks and vulnerabilities across your environment, enabling you to understand and manage your overall security posture. For more information refer to [Application Security Posture Management (ASPM)](../application-security-posture-management-aspm/application-security-posture-management-aspm)
* **Supply Chain Security**: Focuses on securing your continuous integration and continuous delivery pipelines, ensuring the integrity and security of your automated build and deployment processes. For more information refer to [Software supply chain security](../software-supply-chain-security/software-supply-chain-security)
* **Code Security**: Identifies and helps mitigate security issues directly within your source code, including exposed secrets, vulnerabilities in Infrastructure-as-Code (IaC) and open-source components, license miscompliance and package operational risk. from the earliest stages of development. For more information refer to [Code Security](../code-security/code-security-scanners)

### License requirements

To enable and utilize the components of the Application Security module, an active base license is required.

While some features are included by default, others require a dedicated add-on purchase.

#### Base licenses

You must have at least one of the following active base licenses to access the Application Security module:

* Cloud Posture Security or Cloud Runtime Security
* XSIAM Premium

#### Module components

* **Application Security Posture Management** (ASPM): Included with base license
* **Supply Chain Security:** Included with a base license, although features relying on Code security scanning capabilities—such as calculating Artifact (image) Trust Scores, signing artifacts with Cortex-CLI, detecting certain CI/CD environment risks, and recognizing specific supply chain attacks, require the **Application Security Add-on** license
* **Code security**: Requires a separate **Application Security Add-on** purchase in addition to your existing Cloud (Posture or Runtime) or XSIAM Premium base license

### Configure settings

After you onboard data sources, set the tenant-wide rules that control what Cortex Cloud scans, how findings are classified and retained, how fast issues must be fixed, and which signers Cortex Cloud trusts. Refer to [settings](../settings "mention").

### Workflows

Cortex Cloud Application Security can be accessed and managed through multiple workflows tailored to different stages of your software development lifecycle, though not all workflows support every feature:

* **UI (Tenant)**: The default, centralized console interface that provides comprehensive access to all Application Security content, configurations, and visibility dashboards
* [API](https://app.gitbook.com/s/ZuJbX2x7VQJhNovscCwE/aspm-cicd-and-application-security/application-security-overview): Available for programmatic management, automated integrations, and bulk operations where supported
* [CLI](../code-security/application-security-cli): Enables shift-left security by allowing you to run local scans or embed security checks directly into your CI/CD pipelines
* [IDE](../code-security/ide): Surfaces security findings and remediation guidance directly within the developer's local coding environment
* [Terraform](../terraform-workflows/terraform-workflows): Automates the management of ASPM integrations, configurations, policies, and rules at scale using Infrastructure-as-Code

**Workflow documentation**: Instructions are integrated throughout this guide where applicable (for example, Unified AppSec Policy covers all workflows). Additionally, dedicated user guides are available for the CLI and IDE, while API and Terraform workflows are covered both here and in their respective reference guides.

## Upgrade from Prisma Cloud to Cortex Cloud

Prisma Cloud customers can use the Upgrade Helper to copy Application Security data and configurations from their Prisma Cloud tenant to their new Cortex Cloud tenant. For more information refer to [Upgrade from Prisma Cloud to Cortex Cloud](https://app.gitbook.com/s/Hpcayc1yGiwVhvGJ7DK1/onboard-and-configure/deployment-steps-and-checklist/upgrade-from-prisma-cloud-to-cortex-cloud).

{% hint style="info" %}
### Important

**Prerequisite:** To copy Application Security configurations with the Upgrade Helper, your Cortex Cloud tenant must have an active [Application Security add-on](#license-requirements) license in addition to a base license. Without the add-on, the copy fails for every selected Application Security item.
{% endhint %}
