# How to onboard Microsoft 365
> Learn more about adding Microsoft 365 as a third-party data source in Cortex.
Applies to: XSIAM CLOUD-PM CLOUD-RT
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/vendor-specific-data-sources-and-connectors/microsoft/microsoft-365-posture/how-to-onboard-microsoft-365, cortex-cloud-posture-management/cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/microsoft/microsoft-365-posture/how-to-onboard-microsoft-365, cortex-cloud-runtime-security/cortex-cloud-data-sources-and-connectors/vendor-specific-data-sources/microsoft/microsoft-365-posture/how-to-onboard-microsoft-365

[only XSIAM CLOUD-PM]

**Note:**
This feature is included with a Cortex Premium license. It is also included with any other Cortex license that has the Cloud Posture Security or Cloud Runtime Security add-on.

[/only]

[only XSIAM CLOUD-RT]

You can add Microsoft 365 as a third-party data source in Cortex.

[/only]

[only CLOUD-PM]

You can add Microsoft 365 as a third-party data source in Cortex Cloud Data Security.

[/only]

* You have generated a Globally Unique Identifier (GUID), also known as a Universally Unique Identifier (UUID). You will need this ID for the tenant you want to use for the Microsoft 365 instance.
* In order to use Microsoft 365, you must be registered with Microsoft Azure.

#### **Configuration**

1. Navigate to Settings → Data Sources & Integrations.
2. Click **+ Add New**.
3. On the **Add Data Sources or Integrations** page, search for Microsoft 365, then hover over it and click **Add**.
4. On the Microsoft 365 integration instance settings page, do the following:
   1. In the Display Name field, enter a name for your Microsoft 365 integration instance.
   2. In the Tenant ID field, enter a tenant ID.
   3. In the Region list, select a region.
5. Click Next.

#### **Authorization**

1. On the Microsoft 365 Instance screen, if you are an administrator, click the click to authorize link.
2. If you do not have administrator permissions, follow the instructions on screen and click Close.

The Microsoft 365 instance should now appear on the Data Sources screen under 3rd Party Data Sources.
