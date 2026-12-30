# Set time to live for lookup datasets

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Data management > Dataset management > Lookup datasets > Set time to live for lookup datasets
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/data-management/dataset-management/lookup-datasets/set-time-to-live-for-lookup-datasets
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/data-management/dataset-management/lookup-datasets/set-time-to-live-for-lookup-datasets
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-posture-management/data-management/dataset-management/lookup-datasets/set-time-to-live-for-lookup-datasets
Source: https://cortex-docs.paloaltonetworks.com/data-security-documentation/data-management/dataset-management/lookup-datasets/set-time-to-live-for-lookup-datasets
Source: https://cortex-docs.paloaltonetworks.com/cortex-agentix/configure-cortex-agentix/data-management/dataset-management/lookup-datasets/set-time-to-live-for-lookup-datasets
Applies to: Cortex XSIAM, Cortex Cloud, Cortex Data Security, Cortex AgentiX
Products: cortex-xsiam, data-retention
Summary: Set retention periods for Cortex XSIAM lookup datasets.

> **Warning:** ### Prerequisite
>
> **Warning:** Dataset Management requires the RBAC permissions for **Dataset Management** to be **Enabled** (under **Configurations** → **Data Management**).
>
> **Warning:** * Users must have the **Create Datasets** capability to create new user, lookup, dataset views, or correlation datasets.
> * Users must have the **Edit Public Datasets** capability to modify datasets marked as **Public** that they do not own.

You can specify when lookup entries expire and are removed automatically from the lookup dataset by configuring the time to live (TTL). Configuring the TTL requires **Editor** or **Owner** access to the specific lookup dataset.

The time period of the TTL interval is based on when the data was last updated. The default is forever and the entries never expire. You can also configure a specific time according to the days, hours, and minutes. Expired elements are removed from the lookup dataset by a scheduled job that runs every five minutes.

1. Open the **Settings** → **Configurations** → **Data Management** → **Dataset Management** page.
2.  In the **Datasets** table, right-click the lookup dataset, and select **Set TTL**.

    > **Note:**
> NoteYou must have **Editor** or **Owner** access to the dataset. Otherwise, **Set TTL** is unavailable.

3. Select one of the following to configure when lookup dataset entries expire and are removed:
   * **Forever**: Lookup entries never expire (default).
   * **Custom**: Lookup entries expire according to a set number of days, hours, and minutes. The maximum number of days is 99999.
4.  Click **Save**.

    The **TTL** column in the **Datasets** table is updated with the changes and these changes are applied immediately on all existing lookup entries.
