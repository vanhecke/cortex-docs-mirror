# Reference E: Existing issues

Path: Cortex Cloud Application Security > Application Security Posture Management (ASPM) > Application Security policies > AppSec policy exceptions > AppSec policy exception references > Reference E: Existing issues
Source: https://cortex-docs.paloaltonetworks.com/application-security/application-security-posture-management-aspm/unified-application-security-policies/appsec-policy-exceptions/appsec-policy-exception-references/reference-e-existing-issues
Products: cortex-cloud, appsec
Summary: What happens to open issues when a policy exception takes effect.
A policy exception stops new actions from the next scan. What happens to issues that are already open depends on the policy exception's shape:

| Policy exception shape | Effect on existing open issues |
| --- | --- |
| Global binding with no end date | Open issues for matching findings may be resolved at the next periodic scan. The approval dialog warns about this before you confirm. The same warning appears when an approver creates such a policy exception |
| Selected policies only, or any policy exception with an end date | No warning is shown. Open issues for findings the policy exception covers on every matching policy may also be resolved at the next periodic scan |

* Before you approve a global policy exception with no end date, export the matching open issues so you have a record
* After a policy exception expires, is rejected, or is deleted, matching findings are evaluated normally from the next scan. New issues can be created, and pull request and CI blocking resumes
