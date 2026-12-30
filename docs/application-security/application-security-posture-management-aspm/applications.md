# Business applications

Path: Cortex Cloud Application Security > Application Security Posture Management (ASPM) > Business applications
Source: https://cortex-docs.paloaltonetworks.com/application-security/application-security-posture-management-aspm/applications
Products: cortex-cloud, appsec
Summary: Build and manage applications as holistic entities. Gain centralized visibility across the SDLC to monitor assets and remediate threats based on business risk.
Business applications (applications) provide a unified business view of code, open-source components, infrastructure, and runtime assets. They connect security findings to ownership and business context across the software development lifecycle (SDLC).

## Core capabilities

* **Creation methods**: You can build applications [manually](applications/manually-build-an-application.md), dynamically using **code** or **cloud** [Criteria](applications/defining-business-applications.md), by import-applications-from-a-csv-file or [programmatically via APIs](applications/manage-applications-via-public-apis.md)
* **Risk management**: Use applications to define boundaries, assess risk, and prioritize remediation for your critical services
* **Access control**: [Application Scope-Based Access Control (SBAC)](applications/scope-user-access-to-applications-application-sbac.md) limits user access to assigned applications, supporting least-privilege access across data, issues, and policies

## Choose a creation method

Choose how you create applications based on where your application definitions live:

* **Criteria**: You define grouping rules, and Cortex Cloud creates and maintains many applications from them as assets change
* **Manual**: You create a single application by selecting specific assets
* **Import (CSV)** definitions and business metadata outside Cortex Cloud, or you need to create or refresh many applications with their business context in one operation

## View and manage applications

To review and maintain your existing applications, refer to application-management-and-visibility.

## Business application assets

To visually explore asset relationships and gain deeper risk context across your environment, refer to business-application-assets.

## Related topics

* defining-business-applications
* manually-build-an-application
* reference-business-application-fields
* import-applications-from-a-csv-file
* application-management-and-visibility
* manage-applications-via-public-apis
* scope-user-access-to-applications-application-sbac
* business-application-assets
