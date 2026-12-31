# Azure Resource Group does not have a resource lock
Sev: Informational
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_RESOURCE_GROUP
Clouds: AZURE
FID: 60000254
FType: Azure Resource Group does not have a resource lock
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-resource-group-does-not-have-a-resource-lock

## Description

Resource Groups lacking resource locks in Azure are susceptible to unauthorized modification or deletion. This misconfiguration exposes sensitive data and applications to compromise. Azure Resource Manager locks, set to 'CanNotDelete' or 'ReadOnly', prevent unintended changes to resources within a Resource Group. Without these locks, attackers or even accidental actions by authorized users can delete or modify critical resources, resulting in data loss, service disruption, and potential breaches. The impact of this misconfiguration includes data breaches, application downtime, and significant financial losses due to recovery efforts. Implementing resource locks is crucial for maintaining the integrity and security of Azure deployments and preventing unauthorized access. To mitigate this, apply appropriate resource locks ('CanNotDelete' or 'ReadOnly') to all critical Resource Groups. Regularly review and update lock configurations, ensuring only authorized personnel can make changes to essential resources. Prioritize securing Resource Groups containing sensitive data and production applications.

## Remediation

Log in to the Azure portal Navigate to 'Resource groups' dashboard Select the resource group that you want to lock Select 'Locks' under 'Settings' from left panel, then click on 'Add' Specify the lock name and type Select on 'OK' to save your changes
