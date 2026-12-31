# Azure SQL server Transparent Data Encryption (TDE) encryption disabled
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_SQL_SERVER
Clouds: AZURE
FID: 60000723
FType: Azure SQL server Transparent Data Encryption (TDE) encryption disabled
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-sql-server-transparent-data-encryption-tde-encryption-disabled

## Description

Azure SQL servers with Transparent Data Encryption (TDE) disabled are susceptible to data breaches. This misconfiguration exposes sensitive data stored in the database to unauthorized access. The Azure SQL Database TDE setting controls encryption at rest for data files. Disabling TDE leaves data vulnerable to theft or unauthorized modification if the server is compromised. Attackers could gain access to sensitive information, leading to data loss, regulatory fines, and reputational damage. The impact of this misconfiguration is significant. Data breaches can result in financial losses, legal liabilities, and erosion of customer trust. Enabling TDE encrypts data at rest, protecting it even if the server is compromised. This significantly reduces the risk of data theft and ensures compliance with data protection regulations. To mitigate this, ensure TDE is enabled for all Azure SQL servers. Regularly review and monitor the TDE status. Implement a security baseline that mandates TDE encryption and automate checks to ensure compliance. Proactively remediate any detected instances of disabled TDE.

## Remediation

Log in to the Azure Portal Select 'SQL servers' Select the reported SQL server instance you want to modify Select 'Transparent data encryption' under 'Security' Select 'Select a key' Click on 'Save'
