# Create a new investigation

Path: Cortex XSIAM Documentation > Detect, Investigate, and respond to threats > Investigation and response > Forensics > Manage an investigation > Create a new investigation
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/detect-investigate-and-respond-to-threats/investigation-and-response/forensics/manage-an-investigation/create-a-new-investigation
Products: cortex-xsiam
Summary: Create forensic investigations to organize collections, evidence, alerts, and user access with Cortex XSIAM.
Create a forensics investigation that includes all the relevant forensics data. This includes adding collections (hunts and triages), exporting the data collections, managing alerts and evaluating key assets & artifacts.

1. Select **Investigation & Response** → **Forensics**.
2. Click **New Investigation**.
3. In the **Create New Investigation** wizard, enter a name and description (optional) for the investigation.
4.  In the **Permissions** table, select the users to whom you want to grant access to the investigation data.

    > **Note:**
> To set up user permissions, you must have Scope-Based Access Control (SBAC) enabled.

    Refer to [User permissions](user-permissions.md) for detailed information on permissions.
5. Click **Save** to save the investigation in the **Forensic Investigations** table or click **Save & Start A Collection** to start the process of adding collections.
6. In the **New Collection** widget, select [**Triage**](../data-collection/triage.md) or [**Hunt**](../data-collection/hunting.md).
7. The investigation is saved to the **Forensic Investigations** table.
8. Click **UTC Timezone** to configure the timezone and timestamp format. Refer to [Configure server settings](../../../../onboard-cortex-xsiam/post-deployment/configure-server-settings.md) for information on setting up your timezone.
