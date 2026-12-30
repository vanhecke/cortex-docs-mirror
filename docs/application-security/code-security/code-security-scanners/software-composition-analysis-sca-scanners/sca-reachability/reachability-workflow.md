# Reachability workflow

Path: Cortex Cloud Application Security > Code Security > Code Security scanners > Software Composition Analysis (SCA ) scanners > SCA reachability > Reachability workflow
Source: https://cortex-docs.paloaltonetworks.com/application-security/code-security/code-security-scanners/software-composition-analysis-sca-scanners/sca-reachability/reachability-workflow
Products: cortex-cloud, appsec
Summary: Configure, filter by, and act on reachability verdicts.
```
flowchart TD
    A[1. Configure scan options] --> B[2. Verify verdicts after a periodic scan]
    B --> C[3. Filter the Issues table by Reachability]
    C --> D[4. Read the verdict and open Occurrences]
    D --> E[5. Remediate from the Resolution tab]
    E -->|Next periodic scan recomputes| C
    B --> G[6. Enforce with an AppSec policy]
```

#### Stage 1: Configure scan options

Configure Package reachability and Function reachability scan options - refer to scan-settings.

#### Stage 2: Verify that verdicts are being produced

1. Confirm that a periodic scan has completed for the repository since the scan options were enabled — check the scan history in Scan Management.
2. Open any SCA vulnerability issue from that repository and confirm a verdict of any value in Urgency Details, as described in [#stage-4-interpret-verdicts-and-call-chains](#stage-4-interpret-verdicts-and-call-chains "mention").

#### Stage 3: Filter issues

Narrow your backlog before opening individual issues.

1. Navigate to **Application Security > Issues**, then select a supported issue type.
2. **Filter by Reachability** filter to narrow your backlog before reviewing specific issues:
   1. Select **Add filters > Reachability - s**elect the **Reachable** value.
   2. On the **Vulnerabilities** tab, also select **Potentially Reachable**. That value appears only on CVE issues, because it is derived from function-level analysis.\
      **Note**: Malicious-package and operational-risk issues report only Reachable or No Usage Found.
   3. In the **Reachability column**, which the table shows by default, hover the information icon next to a Reachability value for a short explanation of that value.

**Note**: Selecting **Unknown** returns CVE issues whose analysis was inconclusive, and also issues that were never analyzed, because the table displays Unknown for any issue without a verdict.

#### Stage 4: Interpret verdicts and call chains

Evaluate issues based on type and call-chain depth:

1. Select an issue in the filtered table to open its **side panel**.
2. Scroll down to **Urgency Details** and read the verdict in the **Reachable** field.\
   The field appears only when the issue has a reachability verdict; issues from unsupported ecosystems, such as NuGet or Maven, or from repositories with the scan options off, do not show it.\
   **Note**: On an operational-risk issue, the verdict appears instead as a Reachability tag in the code evidence section.
3. If the Reachable field shows an **Occurrences** link, select it to open the evidence view.\
   The evidence view reports the total number of call chains found, in a count badge and in the subtitle.
   * For step tags and Dependency depth, see reference-b-call-chain-evidence
   * If no Occurrences link appears, no call chain was recorded. Remediate on the verdict alone
   * If the evidence view shows **No reachability evidence is available for this finding or fails to load**, the verdict is still valid
4. For **CVE issues**: remediate issues whose Reachable field reads Reachable or Potentially reachable first, deprioritize No usage found, and investigate Unknown. For malicious-package issues: act on every verdict. No usage found only means your code does not appear to import the package; it can still run when installed.

#### Stage 5: Remediate issues

1. In the same issue's side panel, open the **Resolution** tab.
2. Apply the fix the tab offers:
3. **Automatic Fix**: Select Open Fix Pull Request to have Cortex Cloud open a pull request with the fix. Available on issues from periodic scans when an automatic fix exists
4. **Manual Fix** — follow the instructions shown and apply the change yourself

**Note**:

* Use the call chain from Stage 4 to confirm the fix targets the right package
* If the call chain shows no Dependency depth, the vulnerable function is in the direct dependency; upgrade it in your own manifest
* A Dependency depth of `1` or more means it is transitive, fixed by upgrading the intermediate package that pulls it in or by a dependency override

**Result**: The verdict is recomputed on the next periodic scan.

**Note**: You can also filter **Inventory > All Assets > Software Packages** by **Reachability**. The package side panel does not show the verdict.

#### Stage 6: Write a reachability-aware policy

Encode reachability triage rules into standing policies. The wizard checks each trigger separately. It disables a pull request or CI trigger (shown, but not selectable) when every condition group that applies to that trigger uses the Reachability condition. It never disables the Periodic Scan trigger because of reachability.

1. Navigate to Application Security > AppSec Policies and create a policy.
2. On the Conditions step
3. Select the issue type/s the policy evaluates.
4. Select Add filter > Code > Reachability, then select a value. You can also type Reachability in the filter search box.
5. Decide where the policy should run:

* Periodic scans only: add Reachability to any condition group
* Periodic scans plus pull requests or CI:
* Put Reachability in a condition group of its own
* Add at least one more group that doesn't use Reachability
* In that group, choose an issue type that the pull request or CI trigger supports

4. Complete the remaining steps and save the policy.

WARNING: If every condition group uses Reachability, the wizard turns off the pull request and CI triggers and clears their actions, including Block PR.

The wizard also shows an Important message when Reachability is selected: on the triggers step, Reachability is supported for periodic scans only; on the Conditions step, Reachability is currently disabled in settings when Package reachability is OFF in Global Scan Configuration.

See unified-application-security-policies for information on creating policies.
