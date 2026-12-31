# Azure Custom Role Administering Resource Locks not assigned
Sev: Medium
Type: Detection
Cat: CONFIGURATION
Module: CSPM
Assets: AZURE_ROLE_ASSIGNMENT
Clouds: AZURE
FID: 60000496
FType: Azure Custom Role Administering Resource Locks not assigned
GenFinding: yes
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/azure-custom-role-administering-resource-locks-not-assigned

## Description

Custom roles specifically designed for administering resource locks remain unassigned to any user, hindering effective protection against unintended resource modifications or deletions. Azure Resource Locks prevent unintended modification or deletion of critical resources. When custom roles designed to administer these locks are not assigned to appropriate users, the ability to effectively manage and enforce these crucial protections is compromised. This misconfiguration increases the risk of accidental or malicious resource changes, potentially allowing an attacker with elevated privileges to bypass safeguards and compromise resource integrity. The impact of this misconfiguration can range from data loss and service disruption to increased operational costs for incident response and recovery. Establishing and assigning custom roles for 'Resource Locks' ensures a clear separation of duties. This best practice guarantees that only authorized personnel can manage critical resource protections, preventing unauthorized changes and strengthening the overall security posture. To mitigate this misconfiguration, create a custom role specifically for administering 'Resource Locks'. Assign this role to the minimal necessary set of users or security principals responsible for managing resource protection. This proactive approach ensures effective governance over critical resource safeguards.

## Remediation

Log in to the Azure portal Navigate to 'Subscriptions', and select the subscription from the list where you want the custom role Select 'Access control (IAM)' If already custom role has been created for resource locks, then go to step 16 Click on 'Add' from top tab and select 'Add custom role' Enter 'Resource Lock Administrator' in the 'Custom role name' field Enter 'Can Administer Resource Locks' in the 'Description' field Select 'Start from scratch' for 'Baseline permissions' Click 'Next' Select 'Add permissions' from top 'Permissions' tab Search for 'Microsoft.Authorization/locks' in the 'Search for a permission' box Select 'Microsoft.Authorization' Click on 'Permission' checkbox to select all permissions Click on 'Add' Click 'Review+create' Click 'Create' to create custom role for resource locks In 'Access control (IAM)' select 'Add role assignment' Select the custom role created above from 'Role' drop down Select 'User, group, or service principal' from 'Assign access to' drop down Search for user to assign the custom role in 'Select' field Click on 'Save'
