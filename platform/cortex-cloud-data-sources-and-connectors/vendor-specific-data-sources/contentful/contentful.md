# Contentful
> Use Contentful data for Cortex Cloud.
Applies to: CLOUD-PM
Other versions: CLOUD-PM `../contentful.md`; CLOUD-RT `../contentful~cloud-rt.md`; XSIAM `../../../configure-cortex-xsiam/cortex-xsiam-data-sources/vendor-specific-data-sources-and-connectors/contentful.md`; XSIAM `../../../configure-cortex-xsiam/cortex-xsiam-data-sources/vendor-specific-data-sources-and-connectors/contentful/contentful.md`
src: cortex-cloud-posture-management/cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/contentful/contentful

The capabilities and sub-capabilities listed for this connector are available with any active Cortex Cloud or Cortex Cloud Posture Security license.

[shared B0027 B0050]

### How to configure the Contentful connector

To access Asana, Cortex Cloud requires the following information, which you will specify during the connection process.

* **Contentful personal access token**

[shared B0044]

#### **Task 1:** Create a Personal Access Token in Contentful

In Contentful, create a personal access token for an administrator account. The access token enables Cortex Cloud to carry out actions that require administrator permissions.

1. Open a web browser and go to the Contentful login page at [be.contentful.com/login](https://be.contentful.com/login).
2. Log in as an administrator.
3. Locate your profile icon and select \<profile-icon> > Account settings.
4. On the Account Settings page, navigate to the CMA Tokens tab and click Create personal access token.
5. In the **Create personal access token** dialog, specify a name and expiration date for the access token. You can also specify that the token should never expire.

**Note:**
Cortex Cloud uses the access token to establish the initial connection to your Contentful instance and to perform scans at regular intervals. These scans will fail after the token expires, and you will need to onboard your Contentful instance again.

6. Click Generate. Contentful generates and displays your personal access token.
7. Copy the generated token and paste it into a text file.

**Note:**
Do not continue to the next step unless you have copied the access token. You must provide this token to SaaS Security during the onboarding process.

#### **Task 2: Connect** Contentful **to Cortex** Cloud

1. In Cortex Cloud, navigate to **Settings** → **Data Sources & Integrations**.
2. Click **+ Add new**.
3. In the **Add Data Source** page, search for Asana.
4. Under **Recommended**, hover over the new Asana integration and click **Add Instance** to launch the configuration wizard.
5. Under the **Capabilities** tab, Enter a Name for your application.
6. Select Security Posture under **Default Capabilities**.
7. Click **Next**.
8. Under the **Connection** tab, enter your personal access key.
9. Under the **Configuration** tab, select a **Sync Interval**. Choose a meaningful **Tag** to distinguish between various applications in different environments.
10. A confirmation message shows that your Asana instance is successfully connected. Confirm the **Summary** details and click **Save instance**.
