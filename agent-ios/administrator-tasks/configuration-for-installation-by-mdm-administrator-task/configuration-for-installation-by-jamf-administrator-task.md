---
tags:
  - cortex-xdr-agent-ios-9-4
  - cortex-xdr-agent
---

# Configuration for Installation by JAMF (Administrator Task)

This section is provided for informational and instructional assistance only, there is no guarantee or commitment to it to reflecting future UI or workflow modifications on the part of the third party.

1. [Create the iOS App installation package](../prepare-for-installation-administrator-task) using the Cortex XDR or Cortex XSIAM tenant, and then extract the app link and Distribution ID.
2. In the iOS JAMF MDM, create a mobile device app for Cortex XDR.
   1. From Device Mobile Device Apps select **New**, then click Next
   2. Choose App Type **App Store app or apps purchased in volume**
   3. For Search and Upload, select **Enter Manually**
   4. Set a display name, such as Cortex XDR 8.4.0
   5. Set the short version that you see in the app store.
   6. Set the bundle identifier "com.paloaltonetworks.cortex.ios"
   7. Set the app as Free.
   8. If available, set the distribution method to **Install Automatically**.
   9. If available, set **Automatically Force App Updates** if you intend to always keep the app up to date.
   10. If available, set **Convert Unmanaged App to Managed**.
   11. If available, set **Allow Users to Remove The App** to False.
   12. Set the App URL to the App link that was received in the installation package, in Step 1.
3. Create the managed app configuration:
   1. Download our app configuration spec file [Download](#app-configuration-file):
      * App Config Spec File Name: iOSCortexXDR\_AppConfigSpec\_V1.xml
      * SHA-256: 8f0001398937f0b0ad6eeb72cfd022641557c112bb87e4c466fbffdc2b96c612
   2.  Use the AppConfig Generator to generate a mobile device app. The AppConfig Generator is a third party tool that assists in the generation of configuration Plist for a mobile app on a device enrolled in an MDM solution.

       |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
       | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
       | <p>1. Go to https://appconfig.jamfresearch.com/generator.</p><p>2. Select <strong>Browse</strong> and upload the App Config Spec File.</p><p>3. Select <strong>Configure</strong>, and follow the instructions to fill in the required fields. <strong>Submit</strong>.</p><p>4. Select <strong>Copy Dictionary</strong> and paste the generated dictionary in the app configuration tab of newly created mobile app.</p><p>5. Paste the dictionary in the <strong>App Configuration</strong> tab of the newly created mobile device app.</p> |
4. Select the scope of app:
   * Add the devices that will receive the app.
   * Save the app settings and wait for the app to be delivered to the managed devices.

These images are given for example only, and they may differ from the application you are using.

![MobileDeviceApps01.png](https://3855079784-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FarAwnigzOwSqPp6rLUql%2Fuploads%2Fgit-blob-6f7a595906a4e99e278d9a221c6842cf8bb66e13%2F987151c14bf3e5dd71b4ffdf42f8a68761c6d61dde0e136e7f48342b2929e4b1.png?alt=media)

![MobileDeviceApps02.png](https://3855079784-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FarAwnigzOwSqPp6rLUql%2Fuploads%2Fgit-blob-4f38a7004b74a6e802fcd67ef59784b1a96d5ed8%2F553f92bd01e38fd626f72441447b84c1da6acdd15b1d82bfe471d8a46fe77d5d.png?alt=media)

![MobileDeviceApps03.png](https://3855079784-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FarAwnigzOwSqPp6rLUql%2Fuploads%2Fgit-blob-17ace4a5ed377b3980b9415c10c6667560481952%2Fa2d08165f5479a2b3edcce670dbe964c47acf193901a7b1fd4319473e8408f52.png?alt=media)

![MobileDeviceApps04.png](https://3855079784-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FarAwnigzOwSqPp6rLUql%2Fuploads%2Fgit-blob-d29680033746b33a2f447ed82b8998b93fa580a6%2Fe7b094deb6f8ca62855a5d09d227b85c18355997b8823d1833054b00bc58c302.png?alt=media)

![MobileDeviceApps05.png](https://3855079784-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FarAwnigzOwSqPp6rLUql%2Fuploads%2Fgit-blob-80fc62c82f7c238970dbcef510bfcb3b52831469%2F3063bb5102abe66fead0c17da3ec5fccd6ea38c374d20a1baa2af5742addd932.png?alt=media)

#### App configuration file

{% file src="https://3855079784-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FarAwnigzOwSqPp6rLUql%2Fuploads%2Fgit-blob-f33ff60fe385aa36ade37d4cf77471a730a18e3b%2FiOSCortexXDR_AppConfigSpec_V1.zip?alt=media" %}
