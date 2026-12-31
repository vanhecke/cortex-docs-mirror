# Create and track a remediation initiative
> Group, track, and report on every issue tied to a supply chain attack.
Applies to: APPSEC
src: application-security/software-supply-chain-security/supply-chain-attacks/create-and-track-a-remediation-initiative

A supply chain attack remediation initiative is a case in the Initiatives case domain. It groups every issue of a supply chain attack within your access scope, so you can audit, track, and remediate all occurrences and report on progress from one place. The initiative groups issues that already exist; it does not create new issues.

The initiative provides:

* **Attack-wide scope**: An issue filter selects the attack's CVE issues on software packages, container images, and VM images, and its malicious package issues on repositories, container images, and VM images
* **Burndown tracking**: Snapshots record how many of the initiative's issues are open and resolved, and how many were added and resolved since the previous snapshot

**Note**: To track a code security risk instead, see [manage-appsec-initiatives](../../application-security-posture-management-aspm/aspm-command-center/appsec-initiatives/manage-appsec-initiatives.md).

#### Supported issue types

Remediation initiatives exclusively track CVE vulnerabilities and malicious packages.

### Prerequisites

* A base Cortex Cloud license with the Application Security add-on
* **View/Edit** permission for **Application Security policies** and **View/Edit** permission for **Cases**. Without the Application Security policies permission, **Create Now** is disabled, although **View Initiative** remains available
* Permission to view the Supply Chain Attacks page, and permission to create cases
* The initiative groups only the issues within your access scope (SBAC)

### Create the initiative

1. Select **Modules > Supply Chain Security > Supply Chain Attacks**.
2. Select an attack whose row shows the **Compromised** badge and the **Attack Source** badge **Malicious Package** or **Vulnerable Package**. The attack side panel opens.
3.  Select **Create Now** in the **Create Remediation Initiative** row of the Immediate actions card of the attack side panel.

    **Result**: Creation can take a few moments; a notification shows progress, and you can keep working:

    * The initiative is created as a case named **Supply Chain Attack Remediation - \<attack name>**, with the attack's description as the case description. The case groups these existing issues related to the attack:
      * CVE issues detected on software packages, container images, and VM images
      *   Malicious package issues, detected in repositories, container images, and VM images.

          **Note**: No new issues are created.

          * A **Remediation initiative created notification** confirms the creation and offers View Initiative. In the Immediate actions card, the row changes to **Track Remediation Initiative** with a **View Initiative** link
          * If creation fails, a **Could not create the initiative** notification appears. Select Create Now to try again

### Track the initiative

1. Perform steps 1 and 2 of **Create the initiative** above.
2. Select **View Initiative** in the **Track Remediation Initiative** row of the Immediate actions card of the attack side panel.\
   The case page opens in a new browser tab.
3. Work the initiative as a case. See [appsec-initiatives](../../application-security-posture-management-aspm/aspm-command-center/appsec-initiatives.md).

On the case page:

* **Overall Progress** shows resolved issues as a percentage of all issues in the initiative, and **Total Open Issues** shows the open count. Both use values from the last snapshot
* The snapshot graph plots **Open Issues** and **Resolved Issues** over time, with **Last Added** and **Last Resolved** per snapshot
* An initiative tracks up to 10,000 issues. Above that, the snapshot shows **Snapshot Failed**; select **Edit Filter** to narrow the issue filter
* Snapshots can be taken every 2 hours
