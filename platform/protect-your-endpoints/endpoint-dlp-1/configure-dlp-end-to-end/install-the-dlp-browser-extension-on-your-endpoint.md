# Install the DLP browser extension on your endpoint
> Install and configure the DLP browser extension on Windows and macOS endpoints.
Applies to: XSIAM XDR
src: cortex-xsiam/protect-your-endpoints/endpoint-dlp-1/configure-dlp-end-to-end/install-the-dlp-browser-extension-on-your-endpoint, cortex-xdr/protect-your-endpoints/endpoint-dlp-1/configure-dlp-end-to-end/install-the-dlp-browser-extension-on-your-endpoint

To activate DLP, you must install the CDSx browser extension on your endpoint. This extension works with the Cortex XDR agent to monitor and enforce security policies on web-based activities.

**Note:**
Extensions are not enabled in `Incognito` or `InPrivate` modes in Chrome and Edge. It is recommended to disable these modes in the organization.

#### Enabling the extension in Cortex

1. Navigate to **Modules** → **Data Security** → **Endpoint Data-in-Motion Rules** → **Endpoint DLP Settings**.
2. For **Cortex Extension (Web DLP Channel)**, select the browser extension activation mode. See Configure endpoint DLP settings for more information.

**Windows**

Use a managed deployment platform like UEM, MDM, or group policy to push the browser extension to the endpoints.

Refer to the steps below to download the registry file (reg file), install, and configure settings to activate the extension on the endpoints.

**Note:**
### Important

Endpoints should be linked to the domain.

Select one of the following managed installation options:

**1. Managed installation from group policy**

Extension ID & URL:

`aalncdhjokfcbldaemnehledpfpibopi;file:///C:\ProgramData\Cyvera\Everyone\CDSX\extension.xml`

**2. Managed installation from Intune**

Extension ID & URL:

`aalncdhjokfcbldaemnehledpfpibopi;file:///C:\ProgramData\Cyvera\Everyone\CDSX\extension.xml`

**3. Managed installation on Edge**

You must first deploy the CDSx extension from the Microsoft Edge policy.

a. From the Microsoft 365 admin center, navigate to Settings+Microsoft Edge.

b. Select the **Configuration policies** tab, and select **+Create Policy**.

c. Enter a name (example: CDSx Extension Deployment), add an optional description, select the **Policy type**, and then click **Next**.

d. In **Settings**, select **+Add Setting**. Search and select the **ExtensionInstallForcelist** policy.

e. In **Control which extensions are installed silently**, paste `aalncdhjokfcbldaemnehledpfpibopi;file:///C:\ProgramData\Cyvera\Everyone\CDSX\extension.xml`, and then click **Next**.

f. In **Assignments**, select the target users or security groups, and then click **Next**.

g. Review the settings, and then click **Review and create**.

**4. Managed installation from the registry in Windows**

a. Install/uninstall the extension using the following files:

b. Instead of step a, you can also add the following to the registry using `reg IMPORT <file.reg>`:

````
```programlisting
Windows Registry Editor Version 5.00

; ===== Start CDSX Policy
; Chrome
[HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Google\Chrome\ExtensionSettings]

[HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Google\Chrome\ExtensionSettings\aalncdhjokfcbldaemnehledpfpibopi]
"installation_mode"="force_installed"
"update_url"="file:///C:\\ProgramData\\Cyvera\\Everyone\\CDSX\\extension.xml"
"toolbar_pin"="force_pinned"

; Edge
[HKEY_LOCAL_MACHINE\Software\Policies\Microsoft\Edge\ExtensionSettings]

[HKEY_LOCAL_MACHINE\Software\Policies\Microsoft\Edge\ExtensionSettings\aalncdhjokfcbldaemnehledpfpibopi]
"installation_mode"="force_installed"
"update_url"="file:///C:\\ProgramData\\Cyvera\\Everyone\\CDSX\\extension.xml"
"toolbar_state"="force_shown"

; ===== End CDSX Policy
```
````

**macOS**

To enable the DLP browser extension on your endpoint, you must either create a configuration profile in JAMF or upload a predefined configuration profile in your MDM solution.

The predefined signed configuration profile includes settings that cannot be modified. An unsigned version is also available for self-signing.

**Note:**
For a comprehensive overview, refer to the Cortex XDR Agent iOS Guide.

The following steps describe how to create a new configuration profile in JAMF to enable the DLP browser extension on your endpoint:

1. From **Configuration Profiles**, click **New**.
2. In the **General** page, enter a name and description.
3. From the left pane, under the **Options** tab, select **Application & Custom Settings** and then click **Upload**.
4. Add the following configuration details for each web browser:
   * **Chrome**:
     * **Preference Domain**: com.google.Chrome
     *   **Property List**:

         ```programlisting
         <?xml version="1.0" encoding="UTF-8"?>
         <!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
         <plist version="1.0">
           <dict>
             <key>ExtensionSettings</key>
             <dict>
               <key>aalncdhjokfcbldaemnehledpfpibopi</key>
               <dict>
                 <key>installation_mode</key>
                 <string>force_installed</string>
                 <key>toolbar_pin</key>
                 <string>force_pinned</string>
                 <key>update_url</key>
                 <string>file:///Library/Application Support/PaloAltoNetworks/Traps/cdsx/extension.xml</string>
               </dict>
             </dict>
           </dict>
         </plist>
         ```
   * **Edge**:
     * **Preference Domain**: com.microsoft.Edge
     *   **Property List**:

         ```programlisting
         <?xml version="1.0" encoding="UTF-8"?>
         <!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
         <plist version="1.0">
           <dict>
             <key>ExtensionSettings</key>
             <dict>
               <key>aalncdhjokfcbldaemnehledpfpibopi</key>
               <dict>
                 <key>installation_mode</key>
                 <string>force_installed</string>
                 <key>toolbar_state</key>
                 <string>force_shown</string>
                 <key>update_url</key>
                 <string>file:///Library/Application Support/PaloAltoNetworks/Traps/cdsx/extension.xml</string>
               </dict>
             </dict>
           </dict>
         </plist>
         ```
5. Click **Save**.
