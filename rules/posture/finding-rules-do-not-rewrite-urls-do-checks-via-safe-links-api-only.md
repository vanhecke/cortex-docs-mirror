# Do not rewrite URLs, do checks via Safe Links API only
Sev: Medium
Type: Finding
Cat: CONFIGURATION
Module: SSPM
Assets: MICROSOFT_OUTLOOK_TENANT
FID: 160001404
FType: Do not rewrite URLs, do checks via Safe Links API only is not configured
GenFinding: no
Tags: cortex-data-security; cortex-cloud-posture; cortex-cloud; cortex-xdr; cortex-xsiam
src: cloud-saas-active-directory-posture-rules/cortex-posture-query-based-rules/finding-rules-by-name/do-not-rewrite-urls-do-checks-via-safe-links-api-only

## Description

If this setting is selected (on), no URL wrapping takes place but the URLs are scanned prior to message delivery. In supported versions of Outlook (Windows, Mac, and Outlook on the web), Safe Links is called exclusively via APIs at the time of URL click. Recommended Value: Should be equal to [ true ]

## Remediation

Remediation Instructions: Log in to 'Microsoft Defender'. From the left panel, under 'Email & collaboration', select 'Policies & rules'. On the 'Policies & rules' page , select 'Threat policies'. On the 'Threat policies' page, under 'Policies' section select 'Safe Links' option. Click on the policy name from the list of policies. On the policy panel, scroll till the end of the 'Protection settings' section and click on 'Edit protection settings'. On the 'URL & click protection settings' panel, under the 'Email' section, under the 'On: Safe Links checks a list of known, malicious links when users click links in email. URLs are rewritten by default.' section, select suggested value for 'Do not rewrite URLs, do checks via Safe Links API only'. Click on 'Save'.
