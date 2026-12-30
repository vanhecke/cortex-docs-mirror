# Upload an offline triage package

Path: Cortex XSIAM Documentation > Detect, Investigate, and respond to threats > Investigation and response > Forensics > Data collection > Triage > Upload an offline triage package
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/detect-investigate-and-respond-to-threats/investigation-and-response/forensics/data-collection/triage/upload-an-offline-triage-package
Products: cortex-xsiam
Summary: Upload offline triage packages to Cortex XSIAM for forensic data ingestion and analysis.
The Forensics Triage feature enables you to create a custom, standalone executable package that collects all of the forensic artifacts in the configuration.

Use the **Upload Offline Triage** to upload archives containing forensic data collected by the offline collector. After the archive has been uploaded, the data is extracted and ingested into the forensics table on the tenant. **Upload Offline Triage** supports uploading packages created on both the Windows and macOS platforms.

### How to upload an offline package in Cortex XSIAM

1. In Cortex XSIAM, select **Investigation & Response** → **Forensics**.
2. Click the link of the relevant investigation.
3. When in the **Collections** page, search for or select the triage and click the menu options button ([image: menu_options_button.png]) to select **Upload Offline Package**.
4.  Drag and drop or use the **browse** link to search for the file. More than one offline triage package can be uploaded at a time.

    > **Note:**
> Do not upload memory images captured by the Offline Triage Collector. These images are collected for analysis using third-party tools and are not intended for upload.

5. Click **Done**.
