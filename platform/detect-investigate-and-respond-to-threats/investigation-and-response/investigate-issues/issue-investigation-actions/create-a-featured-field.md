# Create a featured field
> Create featured fields to highlight important issue attributes in Cortex.
Applies to: XSIAM XDR CLOUD-RT
src: cortex-xsiam/detect-investigate-and-respond-to-threats/investigation-and-response/investigate-issues/issue-investigation-actions/create-a-featured-field, cortex-xdr/detect-investigate-and-respond-to-threats/investigate-and-respond-to-cases/investigate-issues/issue-investigation-actions/create-a-featured-field, cortex-cloud-runtime-security/cases-and-issues/investigation-and-response/investigate-issues/issue-investigation-actions/create-a-featured-field

To help you to track issues involving specific hosts, users, and IP addresses, you can label specific issue attributes as featured fields. Issues that contain a matching featured field value are identified with a [icon: featured alert field flag] flag in the **Name** field of the **Issues** table. After setting up featured fields, you can use them filter the **Issues** table and to create case scoring rules.

**Note:**
Featured Active Directory values are displayed in the **User** and **Host** fields accordingly.

[only XSIAM]

### How to create a featured field in Cortex XSIAM

[/only]

[only XDR CLOUD-RT]

### How to create a featured field

[/only]

1. Go to **Cases & Issues → Case Configuration →** **Featured Fields** and select a type of featured field.
2. Click **Add featured \<field-type>** and select one of the following options:
   *   **Create New**

       To create a new featured field from scratch, enter one or more field-type values and click **Add**.
   *   **Upload from File**

       To upload field values from a CSV file, upload your file and click **Import**. Click **Download example file** to ensure you are using the correct format.
3.  Find issues containing featured fields.

    In the **Issues** table, use the **Contains Featured** filters.
4. (Optional) Create a case scoring rule using the **Contains Featured** fields to further highlight and prioritize issues containing the Host, User, and IP address attributes.
