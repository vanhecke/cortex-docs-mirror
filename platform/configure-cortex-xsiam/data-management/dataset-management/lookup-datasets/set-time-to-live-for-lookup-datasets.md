# Set time to live for lookup datasets
> Set retention periods for Cortex lookup datasets.
Applies to: XSIAM XDR CLOUD-PM CLOUD-RT DSPM AGENTIX
Topics: data-retention
src: cortex-xsiam/configure-cortex-xsiam/data-management/dataset-management/lookup-datasets/set-time-to-live-for-lookup-datasets, cortex-xdr/configure-cortex-xdr/data-management/dataset-management/lookup-datasets/set-time-to-live-for-lookup-datasets, cortex-cloud-posture-management/data-management/dataset-management/lookup-datasets/set-time-to-live-for-lookup-datasets, cortex-cloud-runtime-security/data-management/dataset-management/lookup-datasets/set-time-to-live-for-lookup-datasets, data-security-documentation/data-management/dataset-management/lookup-datasets/set-time-to-live-for-lookup-datasets, cortex-agentix/configure-cortex-agentix/data-management/dataset-management/lookup-datasets/set-time-to-live-for-lookup-datasets

[only XDR]

**Set time to live for lookup datasets**

[/only]

**Warning:**
### Prerequisite

Dataset Management requires the RBAC permissions for **Dataset Management** to be **Enabled** (under **Configurations** → **Data Management**).

* Users must have the **Create Datasets** capability to create new user, lookup, dataset views, or correlation datasets.
* Users must have the **Edit Public Datasets** capability to modify datasets marked as **Public** that they do not own.

You can specify when lookup entries expire and are removed automatically from the lookup dataset by configuring the time to live (TTL). Configuring the TTL requires **Editor** or **Owner** access to the specific lookup dataset.

The time period of the TTL interval is based on when the data was last updated. The default is forever and the entries never expire. You can also configure a specific time according to the days, hours, and minutes. Expired elements are removed from the lookup dataset by a scheduled job that runs every five minutes.

1. Open the **Settings** → **Configurations** → **Data Management** → **Dataset Management** page.
2.  In the **Datasets** table, right-click the lookup dataset, and select **Set TTL**.

#### Note
You must have **Editor** or **Owner** access to the dataset. Otherwise, **Set TTL** is unavailable.

3. Select one of the following to configure when lookup dataset entries expire and are removed:
   * **Forever**: Lookup entries never expire (default).
   * **Custom**: Lookup entries expire according to a set number of days, hours, and minutes. The maximum number of days is 99999.
4.  Click **Save**.

    The **TTL** column in the **Datasets** table is updated with the changes and these changes are applied immediately on all existing lookup entries.
