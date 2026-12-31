# Azure Application Insights not configured with Azure Active Directory (Azure AD) authentication
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_APPLICATION_INSIGHTS_COMPONENT
Clouds: AZURE
FID: 60000897
FType: Azure Application Insights not configured with Azure Active Directory (Azure AD) authentication
GenFinding: yes
Tactic: TA0112 (TA0112)
Tech: T1685 (T1685)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-application-insights-not-configured-with-azure-active-directory-azure-ad-authentication

## Description

Azure Application Insights instances lacking Azure Active Directory (Azure AD) authentication are vulnerable to unauthorized access. Local authentication enables attackers to potentially compromise the Application Insights resource, leading to data breaches or service disruptions. Application Insights relies on secure authentication to protect sensitive telemetry data. Disabling local authentication and enforcing Azure AD authentication ensures only authorized users can access and manipulate the Application Insights resource and its associated data. Without this, attackers exploiting local authentication credentials could gain access, leading to data exfiltration or manipulation of monitoring data. A successful attack could result in unauthorized access to application performance and usage data, potentially exposing sensitive business information or impacting operational decision-making. Using Azure AD authentication provides a centralized identity and access management system, enhancing security and simplifying administration. To mitigate this misconfiguration, configure all Application Insights instances to use Azure AD authentication. Disable local authentication entirely. Regularly review and update the list of authorized users and their respective permissions.

## Remediation

Manual steps: Azure Application Insights Component - Manual remediation steps: To configure Azure Active Directory (AAD) authentication and disable local authentication on existing Application Insights, follow the below URL instructions: https://docs.microsoft.com/en-us/azure/azure-monitor/app/azure-ad-authentication
