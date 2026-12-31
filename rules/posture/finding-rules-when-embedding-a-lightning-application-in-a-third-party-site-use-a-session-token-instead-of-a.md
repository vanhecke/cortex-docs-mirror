# When embedding a Lightning application in a third-party site, use a session token instead of a session cookie.
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: SALESFORCE_ORGANIZATION
FID: 160000168
FType: When embedding a Lightning application in a third-party site, use a session token instead of a session cookie. is not enforced
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/when-embedding-a-lightning-application-in-a-third-party-site-use-a-session-token-instead-of-a

## Description

Browsers are restricting the use of third-party cookies, so we created an org setting as an alternative to requiring that users disable browser settings, such as Safari’s Prevent cross-site tracking setting. The org setting replaces the authentication cookie with a session token when a Lightning app is in a third-party context, such as Lightning Out or the Salesforce integration with Outlook. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: From the Setup page search 'Session Settings' in the quick find box and go to it. Set the suggested value for the 'When embedding a Lightning application in a third-party site, use a session token instead of a session cookie.' check box. Click 'save' at the bottom of the page.
