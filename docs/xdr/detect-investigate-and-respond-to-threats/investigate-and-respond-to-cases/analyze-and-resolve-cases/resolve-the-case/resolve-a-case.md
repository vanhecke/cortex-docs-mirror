# How to resolve a case

Path: Cortex XDR Documentation > Detect, investigate, and respond to threats > Investigate and respond to cases > Analyze and resolve cases > Resolve the case > How to resolve a case
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr/detect-investigate-and-respond-to-threats/investigate-and-respond-to-cases/analyze-and-resolve-cases/resolve-the-case/resolve-a-case
Products: cortex-xdr
Summary: Resolve a case and document its outcome.
You can resolve a case in the following ways:

* Manually on the **Cases** page:
  * Click the case status and select **Resolved**.
  * In the **Resolve case** dialog, select the resolution reason and leave a comment.
  * Select whether to resolve all of the issues in the case, and whether to create an exclusion.
  * Click **Resolve**.
* In the API, run the `Update Case` command .

> **Note:** ### Note
>
> **Note:** If a case is resolved with the status `Resolved - Auto Resolved`, Cortex XDR can reopen the case for up-to six hours if a new issue is triggered that matches the case. The six-hour period is defined by the timestamp of the last issue that was grouped into the case. After the six-hour period, any new issues are linked to a new case for a new investigation.
