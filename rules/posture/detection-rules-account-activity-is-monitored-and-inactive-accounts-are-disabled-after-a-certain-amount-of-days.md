# Account activity is monitored and inactive accounts are disabled after a certain amount of days
Sev: Low
Type: Detection
Cat: CONFIGURATION
Module: SSPM
Assets: CELONIS_INSTANCE; CISCO_DUO_INSTANCE; CISCO_MERAKI_ORGANIZATION; DOCHUB_ORGANIZATION; GOTOMEETING_ORGANIZATION; MICROSOFT_365_TENANT; MIRO_ORGANIZATION; QUALTRICS_ORGANIZATION; SERVICENOW_INSTANCE; SHOPIFY_INSTANCE; WORKDAY_TENANT
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/detection-rules-by-name/account-activity-is-monitored-and-inactive-accounts-are-disabled-after-a-certain-amount-of-days

## Description

Accounts that are inactive for a long period of time may indicate that the job duties of a user have changed such that the access is no longer required, the user has transferred to another role, or the user has left the organization. To prevent misuse of the account, such as a different user impersonating the account owner and performing unauthorized actions, also known as spoofing or repudiation threats.

## Remediation

Celonis: Celonis Instance - Please follow steps below to remediate violation for : Lock users with days of inactivity bigger than, Please follow steps below to remediate violation for : Days to notify users before locking Cisco Duo: Cisco Duo Instance - Please follow steps below to remediate violation for : Inactive users, Please follow steps below to remediate violation for : Trash duration Cisco Meraki: Cisco Meraki Organization - Please follow steps below to remediate violation for : Idle timeout Dochub: Dochub Organization - Please follow steps below to remediate violation for : Expire Inactive Signers by Default, Please follow steps below to remediate violation for : Expiration Period for Sign Requests Goto Meeting: Gotomeeting Organization - Please follow steps below to remediate violation for : User Status Inactivity Timer Microsoft 365: Microsoft 365 Tenant - Please follow steps below to remediate violation for : Remove dormant accounts from sensitive groups Miro: Miro Organization - Please follow steps below to remediate violation for : Organization level: Block deactivated users Qualtrics: Qualtrics Organization - Please follow steps below to remediate violation for : Disable Inactive Accounts ServiceNow: Servicenow Instance - Please follow steps below to remediate violation for : Minimize One-Time Out of Band Verifier Lifetime Duration Shopify: Shopify Instance - Please follow steps below to remediate violation for : Inactive Users Workday: Workday Tenant - Please follow steps below to remediate violation for : Subevent Threshold, Please follow steps below to remediate violation for : Enable Access to Report Run History
