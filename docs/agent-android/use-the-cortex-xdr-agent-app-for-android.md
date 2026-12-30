# Use the Cortex XDR Agent App for Android

Path: Cortex XDR Agent Android Guide > Use the Cortex XDR Agent App for Android
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr-agent-android-guide/9.4/use-the-cortex-xdr-agent-app-for-android
Products: cortex-xdr-agent
Learn about using Cortex XDR agent app for Android after you have installed it.

The Cortex XDR agent app for Android offers these features:

* Scan apps, view scan history and scan results
* View app protection status
* Take action on malware, blocked apps, and unknown files
* Request an administrator to allow a blocked app
* Analyze URLs
* Scan QR codes before opening links

The following table explains how to use these features:

**View latest events**
- How to use it: **Menu icon+Home**
- More details: The Cortex XDR home page displays the latest events. To view more details about an event, tap it.The list displays up to 30 of the most recent security events from the last 30 days. Older events are removed from the device after they are sent to an administrator.

****
- How to use it: 
- More details: 

**Scan installed apps**
- How to use it: **Menu icon+Scan**, and then tap **Scan Now**
- More details: Cortex XDR scans all apps and requests verdicts for the apps. After you install Cortex XDR for Android, scan all apps installed on the Android device.For each app Cortex XDR detects, it generates a hash for the file and requests the file verdict from Cortex XDR. If necessary, Cortex XDR queries WildFire for the verdict.After the initial scan, Cortex XDR inspects apps immediately as they are installed, and as automated or manual scans occur. At regular intervals, Cortex XDR also rechecks all verdicts with WildFire.For unknown apps, Cortex XDR sends the unknown file to Cortex XDR for in-depth analysis.

****
- How to use it: 
- More details: 

**View scan history**
- How to use it: **Menu icon+Scan**, and then tap **Scan history**
- More details: Cortex XDR displays a history of scans, which includes the date and time the scan ran, and the number of apps identified as malware (red) or as benign (green).Optionally, to see more details about a scan, tap the desired row in the scan history.

****
- How to use it: 
- More details: 

**View scan results and protection status**
- How to use it: **Menu icon+Scan Results**• View a complete list of installed apps and their statuses:• In the **Related Apps** area, tap **All**.• By default, the Cortex XDR page orders the apps by the most recent installation date.• Filter apps:• In the **Related Apps** area, tap the desired category (**Malware**, **Allowed**, or **Pending**).• View more details about an app:• In the **Related Apps** area, scroll to the desired app and tap it.
- More details: 

**The scan results page displays the status of anti-malware protection, a numerical summary, and a list of the apps installed on the Android endpoint. Cortex XDR automatically refreshes the summary when it discovers new apps and receives updated or changed verdicts.The following categories are used to classify apps:• **Malware:** Cortex XDR blocks an app if the app has a Malware verdict as determined by WildFire, is blocked by a hash exception policy, or is unknown. To block unknown apps, the administrator must enable Cortex XDR to Block files with unknown verdict in the Malware Security Profile for Android endpoints. When Cortex XDR blocks an app due to a hash exception policy, Cortex XDR shows the app with a Block status.• **Allowed:** Cortex XDR allows an app to run if the app has a Benign verdict as determined by WildFire, or is signed by a trusted signer. The administrator can add signers to the allow list as part of the Malware Security Profile for Android endpoints.• **Pending:** A pending app is an app that has not yet received an official WildFire verdict. Unknown apps are allowed to run only when this feature is enabled in the Cortex XDR policy.**
- How to use it: 
- More details: 

****
- How to use it: 
- More details: 

**Take action on malware, blocked apps, and unknown files**
- How to use it: If Cortex XDR identifies a malicious or suspicious (unknown) app, Cortex XDR prompts you with the following actions:• **Stop:** Opens the corresponding settings page of that app, where you can stop the app.• **Uninstall:** Remove the malware from the Android device. From the scan results page, go to Related Apps+Malware, and then tap the trash can icon for the app that you want to remove.
- More details: 

**When you attempt to run a malicious app, a blocked app (as defined by a hash exception policy), or an unknown app, Cortex XDR automatically blocks the app from running according to your organization's policy. If your device is managed by a mobile device management (MDM) solution that grants Cortex XDR package access, Cortex XDR closes the app and removes its icon from the launcher, or on some devices grays out the icon. On other devices, Cortex XDR moves the app to the background. The administrator can configure Cortex XDR to treat grayware in the same way as it treats malware.**
- How to use it: 
- More details: 

**Request an administrator to allow a blocked app**
- How to use it: **Menu icon+Scan Results**, tap the blocked app in the **Related Apps** area, and then tap **Request admin to allow this app**.
- More details: If you believe that Cortex XDR blocked a safe app, you can ask an administrator to allow it. This option is available for apps that are blocked with a Malware verdict.Cortex XDR opens your email app with a prefilled message that includes your device details and the blocked app's details. Enter the administrator's email address and your reason, and then send the message. An email app must be installed on the device.To allow the app, an administrator adds its signer to the allow list in the Malware Security Profile for Android endpoints. On the next scan, Cortex XDR allows the app. On MDM-managed devices, Cortex XDR also restores the app automatically. You don't need to reinstall the app, and the app data is kept.

****
- How to use it: 
- More details: 

**Analyze URLs**
- How to use it: For text that includes links to URLs, select the text and share it using Android's Share option, and then share it with Cortex XDR.
- More details: Use the Cortex XDR app to check URLs for safety before you use or share them.Cortex XDR will analyze the URL that you shared with it, and will then display the verdict, along with additional related information, depending on the verdict, such as Risk Level and Category.

****
- How to use it: 
- More details: 

**Scan QR codes before opening links**
- How to use it: **Menu icon+Home**, and then tap **Scan QR**. You can also add the **Secure QR Scan** tile to Quick Settings and start a scan from there.Scan the QR code with the camera, or tap **Upload from gallery** and select an image of the QR code.
- More details: 

**Check the link in a QR code before you open it. Cortex XDR checks the link with the same Palo Alto Advanced URL Filtering engine that the **Analyze URLs** option uses. If the link redirects to other URLs, Cortex XDR follows up to five redirects and checks the URLs in the redirection chain. If a URL is malicious, Cortex XDR stops and doesn't check any further redirects. To view each URL in the redirection chain, tap the URL.The **Scan Result** displays one of the following results, along with the **Verdict**, **Risk Level**, and **Categories**:• **Benign URL:** No URL in the redirection chain is malicious, and the link is benign.• **Malicious URL:** At least one URL in the redirection chain is malicious.• **Suspicious URL:** The verdict is neither benign nor malicious, such as grayware or unknown. The app recommends that you don't open the link.To open a benign link in your default browser, tap **Open URL**. Otherwise, tap **Done**.To scan with the camera, the Cortex XDR app must have access to the camera. If access is denied, tap **Open Settings** to grant it. You can scan a QR code from an image in your gallery without camera access. The Cortex XDR app must be registered and connected to the network to check a link.**
- How to use it: 
- More details: 

****
- How to use it: 
- More details: 
