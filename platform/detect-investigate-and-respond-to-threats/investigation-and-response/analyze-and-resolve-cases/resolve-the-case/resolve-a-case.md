# How to resolve a case
> Resolve Cortex cases manually, through playbooks, or with the API.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT AGENTIX
src: cortex-xsiam/detect-investigate-and-respond-to-threats/investigation-and-response/analyze-and-resolve-cases/resolve-the-case/resolve-a-case, cortex-xdr/detect-investigate-and-respond-to-threats/investigate-and-respond-to-cases/analyze-and-resolve-cases/resolve-the-case/resolve-a-case, cortex-cloud-posture-management/cases-and-issues/analyze-and-resolve-cases/resolve-the-case/resolve-a-case, cortex-cloud-runtime-security/cases-and-issues/analyze-and-resolve-cases/resolve-the-case/resolve-a-case, cortex-agentix/detect-investigate-and-respond-to-threats/investigation-and-response/analyze-and-resolve-cases/resolve-the-case/resolve-a-case

[only XSIAM]

In Cortex XSIAM you can resolve a case in the following ways:

* Manually on the **Cases** page:
  * Click the case status and select **Resolved**.
  * In the **Resolve case** dialog, select the resolution reason and leave a comment.
  * Select whether to resolve all of the issues in the case, and whether to create an exclusion.
  * Click **Resolve**.
* In the **War Room** or as a playbook task. Run the `!setParentIncidentFields` command.
* In the API, run the `Update Case` command .

[/only]

[only XDR CLOUD-PM CLOUD-RT AGENTIX]

You can resolve a case in the following ways:

[/only]

[only XDR CLOUD-PM CLOUD-RT]

* Manually on the **Cases** page:
  * Click the case status and select **Resolved**.
  * In the **Resolve case** dialog, select the resolution reason and leave a comment.
  * Select whether to resolve all of the issues in the case, and whether to create an exclusion.
  * Click **Resolve**.
* In the API, run the `Update Case` command .

[/only]

[only AGENTIX]

* Manually on the **Cases** page:
  * Click the case status and select **Resolved**.
  * In the **Resolve case** dialog, select the resolution reason and leave a comment.
  * Select whether to resolve all of the issues in the case, and whether to create an exclusion.
  * Click **Resolve**.
* In the **War Room** or as a playbook task. Run the `!setParentIncidentFields` command.
* In the API, run the `Update Case` command .

[/only]

**Note:**
If a case is resolved with the status `Resolved - Auto Resolved`, Cortex can reopen the case for up-to six hours if a new issue is triggered that matches the case. The six-hour period is defined by the timestamp of the last issue that was grouped into the case. After the six-hour period, any new issues are linked to a new case for a new investigation.
