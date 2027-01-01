# Articulate Global
> Use Articulate Global data with Cortex XSIAM.
Applies to: XSIAM
Other versions: CLOUD-PM `../../../../cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/articulate-global.md`; CLOUD-PM `../../../../cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/articulate-global/articulate-global.md`; CLOUD-RT `../../../../cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/articulate-global~cloud-rt.md`; XSIAM `../articulate-global.md`
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/vendor-specific-data-sources-and-connectors/articulate-global/articulate-global

This connector requires either:

[shared B0041 B0027]

* **Security Posture:** Detect, monitor and alert on settings of your SaaS application.
  * **saas-posture-config-remediation:** Help remediate the misconfigured security settings of your SaaS application.

### How to configure the Articulate Global connector

Cortex XSIAM accesses your Articulate Global instance using the credentials of an Articulate Global administrator account.

To access Articulate Global, Cortex XSIAM requires the following information, which you will specify during the connection process.

* **Email Id:** The login email address of an Articulate Global administrator. Required permissions: The administrator must be assigned to the Account Admin role.
* **Password:** The password for the Articulate Global administrator account.

[shared B0040]

#### Task 1: Identify the Account for Accessing Articulate Global

1.  Identify the Articulate Global account that Cortex XSIAM will use to access your Articulate Global instance. Verify that the account is assigned to the Account Admin role.

    > Note the email address and password for this account. You will provide them to Cortex XSIAM during the onboarding process.

#### Task 2: Connect Articulate Global to Cortex XSIAM

1. In Cortex XSIAM, navigate to **Settings** → **Data Sources & Integrations**.
2. Click **+ Add new**.
3. In the **Add Data Source** page, search for Articulate Global.
4. Under **Recommended**, hover over the new Articulate Global integration and click **Add Instance** to launch the configuration wizard.
5. Under the **Capabilities** tab, enter a name for your application.
6. Select **Security Posture** under **Default Capabilities**. Click **Next**.
7. Under the **Connection** tab, enter the **Email Id** and **Password** details.
8. Under the **Configuration** tab, select a **Sync Interval**. Choose a meaningful **Tag** to distinguish between various applications in different environments.
9. A confirmation message shows that Articulate Global is successfully connected. Confirm the **Summary** details and click **Save instance**.
