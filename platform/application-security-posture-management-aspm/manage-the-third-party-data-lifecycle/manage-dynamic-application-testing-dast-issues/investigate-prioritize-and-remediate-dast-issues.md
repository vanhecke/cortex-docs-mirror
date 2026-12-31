# Investigate, prioritize, and remediate DAST issues
> Assess, prioritize, investigate, and remediate DAST issues, then prevent recurrence.
Applies to: APPSEC
src: application-security/application-security-posture-management-aspm/manage-the-third-party-data-lifecycle/manage-dynamic-application-testing-dast-issues/investigate-prioritize-and-remediate-dast-issues

```mermaid
flowchart LR
    A[Assess the backlog] --> B[Prioritize] --> C[Review per application] --> D[Investigate the issue and its endpoint] --> E[Remediate] --> F[Prevent recurrence]
```

### Assess

**Use case**: You need the size and SLA state of the open DAST backlog, for example for a weekly review.

1. Navigate to **Modules > Application Security > Dynamic Application Testing** page with the tab on Issues.
2. Read **Severity Breakdown** for the number of open issues at each severity.
3. Read **SLA Status** for the number of issues past, or close to, their SLA target. Only issues with a defined SLA are counted.

**Result**: You have the issue count by severity and the count of issues past SLA, which you can report to the owning teams.

### Prioritize

**Use case**: Decide which DAST issues to work first.

* **Sort or filter by Urgency**: Click the Urgency column header to rank issues by their calculated risk. DAST issues share the same scoring model as Code Weaknesses. For details on how the system calculates this score refer to [urgency-metrics](../../urgency/urgency-metrics.md)
* **Filter by CWE or OWASP category**: Apply filters if you plan to group work by weakness class, such as isolating all CWE-89 (SQL injection) issues in a specific application to assign to a single team

**Notes on Urgency context**:

* **Application Environment** and **# Affected Assets** are displayed for context only and do not alter the Urgency score themselves
* **Override Issue Severity** in a policy does not change Urgency either; Urgency uses the severity that Bright reported

**Result**: An ordered list of DAST issues to investigate. (**Note**: DAST issues are not counted in the standard Code Weaknesses issue counts).

### Review DAST per business application

**Use case**: You own a business application and need its DAST risk at a glance.

1. Open a business application: Select **Inventory > All Assets > Application Management > Business Applications** (or to **Modules > Application Security > Application Management > Business Applications**) and click a business application in the table to display its side panel.
2.  Select the **Dynamic Application Testing** tab.

    The tab has two cards:

    * **Dynamic Application Testing issues**: The application's DAST issues, with three counts, All, Critical & High, and Labels (OWASP Top 10, CWE Top 25). The card header shows when it was last updated (Updated on)
    * **Riskiest API Endpoints**: The application's API endpoints, ranked by the number and severity of their DAST issues. Each row shows the endpoint path, the HTTP method, and the issue count at each severity. Click the arrow on a row to list the endpoint's issues in **Cases & Issues > Issues**, filtered by Issue Id. For the endpoint itself, see [reference-d-api-endpoint-inventory-built-from-bright-data](references/reference-d-api-endpoint-inventory-built-from-bright-data.md)

**Result**: You know how many DAST issues the application has, how many of them are Critical or High or labeled OWASP Top 10 or CWE Top 25, and which of its API endpoints are affected.

### Investigate

**Use case**: Before you assign a DAST issue, you need to confirm that Bright proved the weakness, and know which endpoint and which team the fix belongs to.

1. Navigate to **Application Security > Dynamic Application Testing**.
2. Select an issue row to open the **Overview** tab of the issue side panel. The panel header shows the **issue ID**, **CODE**, **DAST Scanner**, and how long the issue has been open.
3. Read the **Description** section for the endpoint, the weakness, and its OWASP category, and **Impact** for the consequence. Assets links to the API endpoint, and Linked Cases lists the Cases that contain the issue.
4.  Under **Assets**, click the API endpoint to open its side panel, and check the endpoint context:

    * **Issues and Findings:** Other weaknesses on the same endpoint, which may share the fix
    * **Applications:** The business application that owns the endpoint
    * **Endpoint Data:** The Request Body Schema, which shows the parameters the endpoint accepts

    For the full endpoint panel, see [reference-d-api-endpoint-inventory-built-from-bright-data](references/reference-d-api-endpoint-inventory-built-from-bright-data.md). If Assets shows no endpoint, see [troubleshooting](troubleshooting.md).
5. Expand **Evidence**. **Urgency Details** shows the Urgency level.
6. Under **Request**, expand **Full Request** **details**, and find the attack that Bright sent, for example a SQL fragment in a parameter or a script tag in a form field. The method and URL at the top of the request identify the endpoint to fix.
7. Under **Response**, expand **Full Response** details, and find the proof that the attack worked, for example the script tag returned unescaped, a database error, or data the request should not have returned.
8. If the response shows the proof, the weakness is real. Go to #remediate. If it doesn't, review the issue in Bright before you assign it.
9. Open the application named under **Applications**, and read **Business Owner**.

**Note**: The Authorization, Cookie, and Set-Cookie headers always appear as \[**REDACTED**].

**Note**: The **Details** pane of the side panel shows Severity, Status, Assignee, Created at, Updated at, Detection Logic, Scanner, OWASP Category, and Backlog Status. For DAST issues, Detection Logic reads 3rd party security weakness found in runtime with the number of matching policies, and Scanner reads Bright.

**Result**: You know whether the weakness is real, which endpoint to fix, and who owns it.

### Remediate

**Use case**: You need to hand the issue to the team that fixes it, track it against its SLA, and confirm the fix.

1. Act on the issue from the Dynamic Application Testing table: **Right-click** on a row in the DAST Issues table:

* **Assign** the issue to the developer or team that owns the endpoint. When an **SLA** is defined, the SLA clock is visible to the assignee
* **Change the resolution status**, for example to In Progress when work starts, for one issue or several selected issues
* **Escalate to a Case** when the fix spans more than one team, or when several DAST issues on one application share a root cause
* To remove every DAST weakness of one kind across many applications by a target date, create an **AppSec initiative**. See [manage-appsec-initiatives](../../aspm-command-center/appsec-initiatives/manage-appsec-initiatives.md)

2. Fix the weakness in the application code or configuration, using the guidance on the **Resolution** tab of the issue side panel and the CWE.
3. To confirm the fix in Cortex Cloud, run a new Bright scan that covers the same target and the same tests. The finding is removed at the next ingestion.\
   \
   IMPORTANT: Absence from a scan does not prove a fix. A Bright scan with a narrower target, a different test profile, or a partial run also omits results.

**Result**: The issue is assigned and tracked against its SLA, and the fix is confirmed by a Bright rescan.

### Prevent

**Use case**: The same weakness class keeps appearing in DAST issues for an application.

DAST tests a deployed application, so a DAST policy cannot block a pull request or build. To catch the weakness before deployment, check whether the application's repositories have SAST coverage and a SAST policy for the same CWE. If not, add them; see [unified-application-security-policies](../../unified-application-security-policies.md).
