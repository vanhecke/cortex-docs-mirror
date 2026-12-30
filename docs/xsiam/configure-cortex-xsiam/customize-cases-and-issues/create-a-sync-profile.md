# Create a sync profile

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Customize cases and issues > Create a sync profile
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/customize-cases-and-issues/create-a-sync-profile
Products: cortex-xsiam
Summary: Create Cortex XSIAM sync profiles to map issue fields and synchronize data with Jira, ServiceNow, and other external applications.
Create Cortex XSIAM sync profiles to map issue fields and synchronize issue data with external applications. Field mapping transfers values such as **Status** and **Description** accurately, even when systems use different terminology.

When you link an issue to an external application, such as Jira or ServiceNow, or configure an automation, select the required sync profile. Cortex XSIAM provides default inbound and outbound sync profiles. You can also create custom profiles.

### Create a Cortex XSIAM issue sync profile

1. Go to **Settings** → **Configurations** → **Object Setup** → **Issues** → **Sync Profiles**.
2. Click **New Profile**.
3. Type a profile name and description.
4. Under **Integration**, select the external application for field mapping, such as Jira V3 or ServiceNow V2.
5.  Under **Sync Direction**, select **Inbound** or **Outbound**.

    **Inbound** maps fields from the external application to Cortex XSIAM. **Outbound** maps fields from Cortex XSIAM to the external application.

    > **Note:**
> If you use bi-directional syncing, you need to provide both an Inbound and an Outbound sync profile.

6. Under **Field Mapping**, select a field to map and select the corresponding field. For example, Jira: Priority, Cortex: Severity.
7.  Define one or more values for each field that you want to map.

    > **Note:**
> - Blank fields are skipped.
> - You must define exact values.
> - Custom status values are not currently supported.
> - Support is currently limited to a specific set of fields.

8.  Click **Save**.

    In this example, the sync profile specifies Inbound mapping from Jira v3 fields to Cortex fields.

    [image: Sync_profile_example.png]
