# Create a sync profile
> Create Cortex sync profiles to map issue fields and synchronize data with Jira, ServiceNow, and other external applications.
Applies to: XSIAM CLOUD-PM CLOUD-RT
src: cortex-xsiam/configure-cortex-xsiam/customize-cases-and-issues/create-a-sync-profile, cortex-cloud-posture-management/cases-and-issues/customize-cases-and-issues/create-a-sync-profile, cortex-cloud-runtime-security/cases-and-issues/customize-cases-and-issues/create-a-sync-profile

[only XSIAM]

Create Cortex XSIAM sync profiles to map issue fields and synchronize issue data with external applications. Field mapping transfers values such as **Status** and **Description** accurately, even when systems use different terminology.

When you link an issue to an external application, such as Jira or ServiceNow, or configure an automation, select the required sync profile. Cortex XSIAM provides default inbound and outbound sync profiles. You can also create custom profiles.

### Create a Cortex XSIAM issue sync profile

1. Go to **Settings** → **Configurations** → **Object Setup** → **Issues** → **Sync Profiles**.
2. Click **New Profile**.
3. Type a profile name and description.
4. Under **Integration**, select the external application for field mapping, such as Jira V3 or ServiceNow V2.
5.  Under **Sync Direction**, select **Inbound** or **Outbound**.

    **Inbound** maps fields from the external application to Cortex XSIAM. **Outbound** maps fields from Cortex XSIAM to the external application.

    If you use bi-directional syncing, you need to provide both an Inbound and an Outbound sync profile.

[/only]

[only CLOUD-PM CLOUD-RT]

Sync profiles provide a blueprint for how information is exchanged between Cortex issues and external applications, by defining field mapping. This ensures that relevant data, such as **Status** or **Description**, is accurately transferred and maintains consistency, even if the systems use different terminology.

When you link an issue with an external application (such as Jira), or set up an automation, you can select the sync profile you want to use. Cortex provides default outbound and inbound sync profiles, or you can create custom sync profiles as described in the following procedure.

### How to create a sync profile

1. Go to **Settings** → **Configurations** → **Object Setup** → **Sync Profiles**.
2. Click **New Profile**.
3. Type a profile name and description.
4. Under **Integration**, select the external application with which you want to map fields, such as Jira V3 or ServiceNow V2.
5.  Under **Sync Direction**, select **Inbound** or **Outbound**.

    If you select **Inbound**, you will define field mapping from the external application to Cortex. If you select **Outbound**, you will define field mapping from Cortex to the external application.

    If an issue is using bi-directional syncing, you need to provide both an Inbound and an outbound sync profile.

[/only]

6. Under **Field Mapping**, select a field to map and select the corresponding field. For example, Jira: Priority, Cortex: Severity.
7.  Define one or more values for each field that you want to map.

- Blank fields are skipped.

- You must define exact values.

- Custom status values are not currently supported.

- Support is currently limited to a specific set of fields.

8.  Click **Save**.

    In this example, the sync profile specifies Inbound mapping from Jira v3 fields to Cortex fields.

    [icon: Sync profile example]
