# Aptible
> Use Aptible data with Cortex.
Applies to: XSIAM CLOUD-PM CLOUD-RT
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/vendor-specific-data-sources-and-connectors/aptible, cortex-cloud-posture-management/cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/aptible, cortex-cloud-runtime-security/cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/aptible

This connector requires either:

[shared B0046 B0027]

* **SaaS Posture** Detect, monitor and alert on settings of your SaaS application.
  * **saas-posture-config-remediation:** Help remediate the misconfigured security settings of your SaaS application.

### How to configure the Aptible connector

Cortex accesses your Aptible instance using the credentials of a Aptible account.

To access Aptible, Cortex requires the following information, which you will specify during the connection process.

* **Email:** The email address of the Aptible account that Cortex uses to sign in to your instance. Required Permissions: The user must be assigned to the Rooms Collaborator role, or a role with greater permissions.
* **Password:** The password for the Aptible account.

[shared B0044]

#### Task 1: Collect Information for Accessing Your Aptible Instance

1.  Identify the Aptible account that Cortex will use to access your Aptible instance. Verify that the account has the required permissions for the Rooms Collaborator role.

    > Note the email and password for this account. You will provide them to Cortex during the onboarding process.

#### Task 2: Connect Aptible to Cortex

1. In Cortex, navigate to **Settings** → **Data Sources & Integrations**.
2. Click **+ Add new**.
3. In the **Add Data Source** page, search for Aptible.
4. Under **Recommended**, hover over the new Aptible integration and click **Add Instance** to launch the configuration wizard.
5. Under the **Capabilities** tab, enter a name for your application.
6. Select **Security Posture** under **Default Capabilities**. Click **Next**.
7. Under the **Connection** tab, enter the **Email** and **Password** details.
8. Under the **Configuration** tab, select a **Sync Interval**. Choose a meaningful **Tag** to distinguish between various applications in different environments.
9. A confirmation message shows that Aptible is successfully connected. Confirm the **Summary** details and click **Save instance**.
