# Configuring iOS Network Filter Profile in Workspace ONE UEM

Path: Cortex XDR Agent iOS Guide > Administrator Tasks > Configuration for Installation by MDM (Administrator Task) > Configuring iOS Network Filter Profile in Workspace ONE UEM
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr-agent-ios-guide/9.4/administrator-tasks/configuration-for-installation-by-mdm-administrator-task/configuring-ios-network-filter-profile-in-workspace-one-uem
Products: cortex-xdr-agent-ios-9-4, cortex-xdr-agent
This guide references third-party software and user interfaces (including Workspace ONE UEM) that are subject to change without notice. This section is provided for informational and instructional assistance only, there is no guarantee or commitment to it to reflecting future UI or workflow modifications on the part of the third party.

1. Navigate to Profiles
   1. Log in to your Workspace ONE UEM admin console.
   2. In the navigation menu, go to **Resources > Profiles & Baselines > Profiles**.
   3. From the **Add** dropdown menu, select the option to add a profile.
2. Select Platform and Payload
   1. Select iOS/Apple iOS as the target platform.
   2. From the list of available payloads, select **Content Filter**.
3. Add Content Filter Payload
   1. Provide a profile name and optional description.
   2. Locate the Content Filter payload section and click **Add** to enable it.
4. Choose the Filter Type
   1. Under Filter Type, select **Plug-in**.
   2. Enable any general filtering behaviors required for your setup (such as WebKit or Socket traffic filtering.)
5. Configure Plugin Details and Save
   1. In Filter Name, type a recognizable name for your profile.
   2. In Identifier, type the app bundle ID: com.paloaltonetworks.cortex.ios.
   3. Under Custom Data, add the required Key-Value pairs:
      * Key: distributionId | Value (Your distribution ID)
      * Key: username | Value: {FirstName} {LastName} (or your user variable)
6. Click **Next** or **Save and Publish** to complete the setup and deploy the profile.
