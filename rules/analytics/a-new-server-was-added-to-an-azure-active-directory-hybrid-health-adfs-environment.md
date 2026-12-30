# A New Server was Added to an Azure Active Directory Hybrid Health ADFS Environment

ID: analytics/a-new-server-was-added-to-an-azure-active-directory-hybrid-health-adfs-environment
Severity: Informational
Type: analytics_bioc
MITRE: Account Discovery (T1087)
Tactics: Discovery (TA0007)
Data sources: Azure Audit Log
Modules: Cloud

A new server has been added to an Azure Active Directory Hybrid Health AD FS Environment.

## Goal

Gain access to sensitive data stored in the new server.* Gain access to other servers in the Azure Active Directory Hybrid Health AD FS Environment.* Gain access to user accounts in the Azure Active Directory Hybrid Health AD FS Environment.

## Response

Check the Azure Active Directory Hybrid Health Monitor to identify the new server.* Verify that the new server is correctly configured for ADFS.* Check the logs for any errors related to the new server.
