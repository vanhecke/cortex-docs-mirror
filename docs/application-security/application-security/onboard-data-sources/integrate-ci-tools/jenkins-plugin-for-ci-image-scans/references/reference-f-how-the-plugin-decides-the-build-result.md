# Reference F: How the plugin decides the build result

Path: Cortex Cloud Application Security > Application Security > Onboard data sources > Integrate CI tools > Jenkins plugin for CI image scans > References > Reference F: How the plugin decides the build result
Source: https://cortex-docs.paloaltonetworks.com/application-security/application-security/onboard-data-sources/integrate-ci-tools/jenkins-plugin-for-ci-image-scans/references/reference-f-how-the-plugin-decides-the-build-result
Products: cortex-cloud, appsec
Summary: The order in which the plugin evaluates its two gates.
The plugin evaluates two gates in a fixed order. Order matters: the severity gate is evaluated first and is not governed by the Fail build on policy violation checkbox.

```
flowchart TD
    A[Scan completes] --> B[Attach Cortex Cloud Scan result to the build]
    B --> C{Severity threshold set<br/>above None}
    C -->|No| E{CLI exit code}
    C -->|Yes| D{Any finding at or<br/>above the threshold}
    D -->|Yes| F[Fail the build]
    D -->|No findings parsed| G{Fail build if results<br/>cant be parsed}
    G -->|Selected| F
    G -->|Cleared| E
    D -->|No| E
    E -->|Exit code 0| H[Pass the build]
    E -->|Non-zero| I{Fail build on<br/>policy violation}
    I -->|Selected| F
    I -->|Cleared| H
```

#### Gate 1: Severity threshold

When Fail build on severity is set above None, the plugin parses the scan findings and compares each finding against the threshold. Severity ranks in the order LOW < MEDIUM < HIGH < CRITICAL. A finding breaches when the finding severity is at or above the threshold. A severity breach fails the build unconditionally — clearing Fail build on policy violation does not suppress the severity gate, because setting a threshold is an explicit instruction to gate on findings.

The severity gate evaluates both vulnerabilities and compliance issues. An image containing malware or a leaked credential at or above the threshold fails the build on the same comparison as a CVE.

**Note**: A finding whose severity value the plugin cannot recognize is treated as no severity and never breaches the threshold. The plugin recognizes CRITICAL, HIGH, MEDIUM, MODERATE (equivalent to MEDIUM), and LOW.

#### Gate 2: Cortex Unified CLI exit code

The plugin treats exit code 0 as a pass and every non-zero exit code as a failure. When the exit code is non-zero and Fail build on policy violation is selected, the plugin fails the build and names the exit code in the abort message. For exit code 1 the abort message reads failed the tenant policy; for any other non-zero exit code it reports a scan error.

IMPORTANT: The message the plugin writes for exit code 1 is narrower than the exit code itself. The Cortex Unified CLI returns exit code 1 for findings blocked by an AppSec policy or for a general operational failure, and the two conditions are indistinguishable at the exit code. A build that the plugin reports as a tenant policy rejection might instead record a scan that failed operationally. Read the scan output on the Cortex Cloud Scan page before treating an exit code 1 failure as a security verdict. For the full exit code contract, see [Exit codes](http://cortex-unified-cli-user-guide.md/#exit-codes) in the Cortex Unified CLI user guide.

**Note**: Exit code 1 does not fire on findings alone. The Cortex Unified CLI has been observed returning exit code 0 for images carrying Critical vulnerabilities when no tenant policy blocks those findings. Gate 2 therefore enforces the tenant policy decision, not a severity floor. Gate 1 is the control that blocks on severity.

When findings cannot be parsed. When a severity threshold is set but the scan produces no machine-readable findings, the plugin fails the build closed by default, so a vulnerable image cannot pass on a green build. Clear Fail build if results can't be parsed to fall back to exit-code-only gating; the plugin then logs a warning and continues.

The result is always attached. The plugin attaches the Cortex Cloud Scan result to the build before failing the build, so findings remain visible on the build page for failed builds.
