# Create a policy for DAST findings

Path: Cortex Cloud Application Security > Application Security Posture Management (ASPM) > Manage the third-party data lifecycle > Manage dynamic application testing (DAST) issues > Create a policy for DAST findings
Source: https://cortex-docs.paloaltonetworks.com/application-security/application-security-posture-management-aspm/manage-the-third-party-data-lifecycle/manage-dynamic-application-testing-dast-issues/create-a-policy-for-dast-findings
Products: cortex-cloud, appsec
Summary: Create a policy so DAST findings become issues.
DAST findings do not become issues until a policy matches them.

1. Navigate to **Modules > Application Security > AppSec Policies**, and click **+ New Policy**.
2. Create the policy as described in create-a-policy, with **Code Scanners** as the **Policy Type**.
3. Complete every wizard step as for any other policy, with the following DAST-specific settings:
   1. **Conditions**: Select the Dynamic application testing finding type. To narrow the policy, add any of its condition filters:
      * **Finding Category**
      * CWE ID, for example CWE-79 for cross-site scripting or CWE-89 for SQL injection
      * **DAST Severity**
      * **DAST Domain**: the domain that the HTTP request targeted
      * **DAST Path**: the URL path of the HTTP request
      * **DAST Method**: the HTTP method of the request
   2. **Triggers & Actions**: Enable Periodic Scan, the only trigger offered for DAST, and select Create an issue. DAST findings can create issues but cannot block. Optionally, set Override Issue Severity, for example to raise DAST issues on a payment service to Critical.

Verify the policy. After the next periodic scan, navigate to **Modules > Application Security > Issues > Dynamic Application Testing**, and select the **Issues** tab. Issues created by the policy appear in the table.
