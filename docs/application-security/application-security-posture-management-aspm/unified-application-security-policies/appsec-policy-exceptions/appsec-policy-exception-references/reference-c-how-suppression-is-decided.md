# Reference C: How suppression is decided

Path: Cortex Cloud Application Security > Application Security Posture Management (ASPM) > Application Security policies > AppSec policy exceptions > AppSec policy exception references > Reference C: How suppression is decided
Source: https://cortex-docs.paloaltonetworks.com/application-security/application-security-posture-management-aspm/unified-application-security-policies/appsec-policy-exceptions/appsec-policy-exception-references/reference-c-how-suppression-is-decided
Products: cortex-cloud, appsec
Summary: When an action is suppressed for a finding that matches more than one policy.
A finding often matches more than one policy. An action is suppressed for a finding only when every policy that would take that action has a matching, active policy exception.

For example, Policy 1 blocks pull requests with critical-severity findings, and Policy 2 blocks pull requests from a specific repository. A critical finding in that repository matches both. A policy exception bound only to Policy 1 does not unblock the pull request, because Policy 2 still blocks it.

If a policy exception seems not to work:

1. Find every policy that matches the finding.
2. Bind the policy exception to each of them, or use global binding if no policy should act on the findings.
