---
description: Instructions to configure the Cortex XDR iOS app by MDM.
tags:
  - cortex-xdr-agent-ios-9-4
  - cortex-xdr-agent
---

# Configuration for Installation by MDM (Administrator Task)

Using an MDM solution you can manage and control the installation of the iOS Cortex XDR App across all managed corporate or personally-owned iOS devices.

These instructions are supplied by Palo Alto Networks to assist our customers. Support with third party vendor tools (with the exception of JAMF) is out of the scope of Palo Alto Networks.

1. [Create the iOS App installation package](prepare-for-installation-administrator-task) using the Cortex XDR or Cortex XSIAM tenant, and then extract the app link and Distribution ID.
2. In the iOS MDM, create a mobile device app for Cortex XDR. The app is not publicly visible in the App Store. You must enter the app link that you got from the installation package manually. Searching the App Store won't return any results.
   1. Set a display name, such as Cortex XDR.
   2. Set the short version that you see in the app store.
   3. Set the bundle identifier "com.paloaltonetworks.cortex.ios"
   4. Set the app as Free.
   5. If available, set the distribution method to **Install Automatically**.
   6. If available, set **Automatically Force App Updates** if you intend to always keep the app up to date.
   7. If available, set **Convert Unmanaged App to Managed**.
   8. If available, set **Allow Users to Remove The App** to False.
3. Create the managed app configuration:
   1. Download our app configuration spec file [Download](#app-configuration-file):
      * App Config Spec File Name: iOSCortexXDR\_AppConfigSpec\_V1.xml
      * SHA-256: 8f0001398937f0b0ad6eeb72cfd022641557c112bb87e4c466fbffdc2b96c612
   2.  There are three options, depending on the MDM provider:

       | MDM Provided Solution                                                                                                 | Actions                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
       | --------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
       | The provider allows the app configuration spec file to be uploaded and has a built-in editor for the required fields. | Upload the App Config Spec File to your MDM solution and follow the instructions to fill in the required fields.                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
       | The provider allows the generated app configuration Plist file to be uploaded.                                        | <p>The AppConfig Generator is a third party tool which assists in the generation of configuration plist for a mobile app on a device enrolled in an MDM solution.</p><p>1. Go to https://appconfig.jamfresearch.com/generator.</p><p>2. Select <strong>Browse</strong> and upload the App Config Spec File.</p><p>3. Select <strong>Configure</strong>, and follow the instructions to fill in the required fields. <strong>Submit</strong>.</p><p>4. Select <strong>Download Plist</strong> and pass the generated Plist file in the app configuration tab of newly created mobile app.</p>   |
       | The provider allows the generated app to be entered or pasted into the configuration dictionary.                      | <p>The AppConfig Generator is a third party tool which assists in the generation of configuration plist for a mobile app on a device enrolled in an MDM solution.</p><p>1. Go to https://appconfig.jamfresearch.com/generator.</p><p>2. Select <strong>Browse</strong> and upload the App Config Spec File.</p><p>3. Select <strong>Configure</strong>, and follow the instructions to fill in the required fields. <strong>Submit</strong>.</p><p>4. Select <strong>Copy Dictionary</strong> and paste the generated dictionary in the app configuration tab of newly created mobile app.</p> |

These images are given for example only, they may differ from the application you are using.

![AppConfigGenerator01.png](https://3855079784-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FarAwnigzOwSqPp6rLUql%2Fuploads%2Fgit-blob-ad2505b16cffe02779a41d43e668ee20ad16411c%2F2588e5c9ecbc65b9e9b7ab040cc422c366f6ead392b2dff084649295c7abc8ae.png?alt=media)

![AppConfigGenerator02.png](https://3855079784-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FarAwnigzOwSqPp6rLUql%2Fuploads%2Fgit-blob-1866b0687b89e578195ef3595ad470afca58e852%2F65eb2dba55dae875a6c4507a0381bb8c0129438594adf2ea7aef8466a3ccb672.png?alt=media)

![AppConfigGenerator03.png](https://3855079784-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FarAwnigzOwSqPp6rLUql%2Fuploads%2Fgit-blob-6754091ebe782242a7e27915d4f880728623d030%2Fe7183ed303ec4c426a83b92be0ef848a2cbce353640f55c1a8c267efccd8fdd7.png?alt=media)

#### App configuration file

{% file src="https://3855079784-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FarAwnigzOwSqPp6rLUql%2Fuploads%2Fgit-blob-f33ff60fe385aa36ade37d4cf77471a730a18e3b%2FiOSCortexXDR_AppConfigSpec_V1.zip?alt=media" %}
