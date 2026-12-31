# IDE workflow
> How IDE extensions apply Unified Application Security policies during local scans.
Applies to: APPSEC
Other versions: APPSEC `../../code-security/code-security-scanners/malicious-packages/ide-workflow.md`; APPSEC `../../software-supply-chain-security/risk-and-remediation/malicious-packages/ide-workflow.md`
src: application-security/application-security-posture-management-aspm/unified-application-security-policies/ide-workflow

The Cortex Cloud IDE Extensions (Visual Studio Code and JetBrains IDEs) apply Unified Application Security Policies during local scans within the developer environment. IDE extensions are scan-time policy consumers. IDE extensions do not support creating, editing, viewing, or deleting policies. All policy management operations are performed exclusively through the Console workflow or the API workflow.

**How IDE extensions interact with policies**

IDE extensions connect to the Cortex Cloud platform to retrieve the active detection rules and policy configurations. When a developer runs a scan in the IDE:

* The IDE extension executes the scan using the same scanning engine as the Cortex CLI
* Findings are evaluated against active Unified Application Security Policies that enable the **IDE Scan** trigger
* Policy-matched findings are displayed inline in the IDE editor with severity indicators and remediation guidance

A policy reaches the IDE through the **IDE Scan** trigger. Enable the IDE Scan trigger with the **Report** action in the policy wizard, or through the `` `ide` `` trigger object in the API.

**IDE extension policy capabilities and limitations**

| Operation | Supported |
|---|---|
| View policy-matched findings | ✓ Findings that match active policies are displayed inline with policy indicators |
| Create policies | ✗ Policy creation is available only through the Cortex Cloud console or the public API |
| Edit policies | ✗ Policy editing is available only through the Cortex Cloud console or the public API |
| Delete policies | ✗ Policy deletion is available only through the Cortex Cloud console or the public API |
| Block PR from IDE | ✗ PR blocking is enforced by the platform during PR scans, not by the IDE extension |

**Reference**

For more information about the Cortex Cloud IDE extensions, refer to [ide](../../code-security/ide.md).
