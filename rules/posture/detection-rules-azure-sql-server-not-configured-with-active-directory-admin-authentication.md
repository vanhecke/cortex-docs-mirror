# Azure SQL server not configured with Active Directory admin authentication
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_SQL_SERVER
Clouds: AZURE
FID: 60000103
FType: Azure SQL server not configured with Active Directory admin authentication
GenFinding: yes
Tactic: TA0004 (TA0004)
Tech: T1078.004 (T1078.004)
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-sql-server-not-configured-with-active-directory-admin-authentication

## Description

Azure SQL servers lacking Active Directory admin authentication present a significant security risk. This misconfiguration allows attackers to potentially use weak or default credentials to access sensitive data. Azure SQL Database and SQL Data Warehouse offer Azure Active Directory authentication, enabling central identity management. Bypassing this feature exposes the database to brute-force attacks and credential stuffing, potentially leading to data breaches or unauthorized access. Attackers could exploit weak passwords or compromised accounts to gain control. The impact of this misconfiguration includes unauthorized data access, modification, or deletion, resulting in data loss, regulatory non-compliance, and reputational damage. Implementing Active Directory admin authentication enhances security by centralizing identity management and enforcing strong authentication practices. To mitigate this risk, enforce Active Directory admin authentication on all Azure SQL servers. Regularly review and update user accounts and passwords. Restrict network access to the database using network rules and monitor for suspicious login attempts. Implement multi-factor authentication for added security.

## Remediation

Manual steps: Azure SQL Server - Manual remediation steps: Log in to the Azure Portal. Navigate to reported Azure SQL server resource in the Azure Portal. In the left menu under 'Settings', select 'Microsoft Entra ID'. Click the 'Set admin' button at the top of the pane. In the search box, find and select the Microsoft Entra user or group you want to assign as the admin. Click the 'Select' button to confirm your choice. Click the 'Save' button on the Microsoft Entra ID page to apply the new administrator.
