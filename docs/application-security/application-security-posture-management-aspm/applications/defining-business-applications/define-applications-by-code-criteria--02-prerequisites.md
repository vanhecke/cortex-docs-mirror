# Define applications by code criteria

Path: Cortex Cloud Application Security > Application Security Posture Management (ASPM) > Business applications > Define business applications by code or cloud criteria > Define applications by code criteria
Source: https://cortex-docs.paloaltonetworks.com/application-security/application-security-posture-management-aspm/applications/defining-business-applications/define-applications-by-code-criteria
Products: cortex-cloud, appsec
Summary: Create and maintain applications automatically from your VCS structure.
Part: 2 of 3
## Prerequisites

Review the [](<> "mention") before creating code Criteria.

## Create applications with code criteria

1. Go to **Modules** → **Application Security** → **Application Management** → **Business Applications**.
2. Click **Create** **Applications Criteria** → **New Criteria**.
3. In **General**, select **Code**. Enter a name (required) and an optional description, and click **Next**.
4.  In **Define Criteria**:

    1. Select one or more VCS providers (such as GitHub).
    2. Choose a **Group by** level for each provider (Organization, Project, or Repository).
    3. Optional: Configure your merge and unification preferences:
       1.  **Merge same-named applications within one provider**.

           **Recommended**: Enable this setting for your first Code Criteria. Disable it only when same-named repositories must remain separate. See [Code Criteria grouping and unification reference](define-applications-by-code-criteria/reference-a-code-criteria-grouping-and-unification.md) for naming behavior and application boundaries.

           Example: Two GitHub repositories named `payments-api` become one application. See [Reference B: Code Criteria references and examples](define-applications-by-code-criteria/reference-b-code-criteria-references-and-examples.md).
       2.  **Unify same-named applications across providers**.

           Example: GitHub and GitLab repositories named `payments-api` become one application. See [Reference B: Code Criteria references and examples](define-applications-by-code-criteria/reference-b-code-criteria-references-and-examples.md).
    4. Click **Next**.

    > **Note:** To understand cloud and self-managed provider behavior, see [Reference A: Code Criteria grouping and unification](define-applications-by-code-criteria/reference-a-code-criteria-grouping-and-unification.md).\
    > **Note:** You cannot create a duplicate Criteria. If the definition matches an existing Criteria, you cannot continue past this step.
5. In **Scope**, optionally filter each provider by organization, project, or repository.
6. In **Metadata**, configure the business owner and criticality. Optionally, select **Configure Business Unit** to set how each application receives a business unit, and click **Save**.
7. In **Review & Confirm**, review the applications that the Criteria will create:
   1. Wait for the preview to finish generating. If **Couldn't generate preview** appears, select **Retry**.
   2. Read **New applications will be created** together with **Tenant usage (including new)**. If the projected total exceeds the tenant application limit, you cannot create the Criteria. Select **Back** and narrow the scope.
   3. In the preview table, confirm that each row under **Application Name** groups the **Organizations** and **Repositories** you expect. Use the filter to find a specific application.
   4. To adjust the Criteria, select **Back**. Your settings are kept, and the preview updates when you return.
   5.  Select **Create **_**N**_** applications**.

       Application creation runs in the background and can take several minutes.

## Verification

Verify the generated applications in the [Business Applications](../business-application-assets.md) list. The created applications should match the preview by name and grouping. Each one can contain more assets than the preview showed, because connected Code-to-Cloud assets are added during creation.

Use [Code Criteria grouping and unification reference](define-applications-by-code-criteria/reference-a-code-criteria-grouping-and-unification.md) before submitting when you need to confirm scope or application boundaries.

