---
description: Renew Windows Event Collector certificates for Cortex XSIAM.
tags:
  - cortex-xsiam
---

# Renew WEC certificates

Renewing your WEC certificates in Cortex XSIAM includes renewing your Windows Event Forwarding (WEF) client certificate and your WEC server certificate. You must install the WEF certificate on every Windows server, whether a Domain Controller (DC) or not, for the WEFs that are supposed to forward logs to the Windows Event Collector applet on the Broker VM.

{% hint style="warning" %}
After you receive a notification for renewing your WEC CA certificate, we recommend that you do not add any new WEF clients until the WEC certificate renewal process is complete. Events from these WEF clients that are added afterwards will not be collected by the server until the WEC certificates are renewed.
{% endhint %}

In addition, Cortex XSIAM manages the renewal of your WEC certificates by implementing the following time limits:

* The WEC CA certificate is increased for an extended period of time for a maximum of 20 years.
* The Broker VM applet includes an automatic renewal mechanism for a WEC server certificate, which has a lifespan of 12 months.
* The WEC client certificate, after renewal, is issued with a lifespan of 5 years.

Perform the following procedures in the order listed below.

### Task 1. Renew your WEF client certificate in Cortex XSIAM

{% stepper %}
{% step %}
### Configure the Windows Event Collector settings

1. Select **Settings** → **Configurations** → **Data Broker** → **Broker VMs**.
2. Do one of the following:
   * On the **Brokers** tab, find the Broker VM, and in the **APPS** column, left-click the WEC connection to display the Windows Event Collector settings, and select **Configure**.
   * On the **Clusters** tab, find the Broker VM, and in the **APPS** column, left-click the WEC connection to display the Windows Event Collector settings, and select **Configure**.
3. In the **Subscription Manager URL** field, click <img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACoAAAAqCAYAAADFw8lbAAAACXBIWXMAABYlAAAWJQFJUiTwAAAAB3RJTUUH4wYZBCUdcqk62wAAAAd0RVh0QXV0aG9yAKmuzEgAAAAMdEVYdERlc2NyaXB0aW9uABMJISMAAAAKdEVYdENvcHlyaWdodACsD8w6AAAADnRFWHRDcmVhdGlvbiB0aW1lADX3DwkAAAAJdEVYdFNvZnR3YXJlAF1w/zoAAAALdEVYdERpc2NsYWltZXIAt8C0jwAAAAh0RVh0V2FybmluZwDAG+aHAAAAB3RFWHRTb3VyY2UA9f+D6wAAAAh0RVh0Q29tbWVudAD2zJa/AAAABnRFWHRUaXRsZQCo7tInAAACQklEQVRYhe2ZsU/bQBTGv8RJA4kSBQawlEpkoaq7sGVFAgRjBDvpHwAjAsFQiQHoWrVLR2BjCGKMxMKKWDwZtnawZIZKxiFtXDibpYmcENt3zjlpJH+jfc/3S+7d997ZsXf7v2yMgOLDBqBVgjXgczmD1bkUU4yiEVRODBjN4IvHDFrIC7i9Jzio/aYa/0EUsL2Uxkkl1xcsMygAGE0b1z+eqMcLceDtRLwvWOYcPaw1cFhrME+0fmy0YXNjMeZ4ZlBFI1A0wjyRopEOWEkUmOIHuuv7gfXM0VIxCdj0+XT989l3TAv29GOunbM0K+QKerMzgWyKLZeqsondC//8DQLrCppNxXAum6jKf30nlkQBe8tprP3zVyesqhPUTRtH5UzHdVZYz6VXdYvJhnYvGjgqZzpgVd1qA3X/CEUjWPiiU8EG8lE3VWUTAF7BOv+9NZeqVjdt7K1ksH5shA/aDStNJ9oGr2gE5e8PKOR77/StxbTnc7mDAp2wzmqk6hZU3eoZYz57u0toPtpyAEkUAlcjp0I1fJ6woVcmXrADKaFV2cTG2WNfTQnXzXRayXre1x4sSKKA92KCyZ8BTqCqTvDt6o/vuEJewOwUW9fUEidQC18pQEvFJFbn3gSaY2QOdxEob0WgvBWB8lYEyltDBy0Vk7j7NInSTAL1Zu+mGgipw2eRs0+4vHM/8f4HoHR9wtCXnlYRKG+NDKjnZtqcH8fm/PigWDzlCrpx9ghpOtixwUtG08at5v96slux6DsTZ70AOJoTb8LtORgAAAAASUVORK5CYII=" alt="copy-icon.png" data-size="line"> (**Copy**).\
   Used when you configure the Subscription Manager in the GPO (Group Policy Object) on your domain controller.
4. Enter a password in the **Define Client Certificate Export Password** field to be used to secure the downloaded WEF certificate that establishes the connection between your DC/WEF and the WEC. You will need this password when the certificate is imported to the events forwarder.
5. Download the WEF certificate in a PFX format to your local machine.
{% endstep %}

{% step %}
### Install your WEF Certificate on the WEF to establish a connection

Install the WEF certificate on every Windows Server, whether DC or not, for the WEFs that are supposed to forward logs to the Windows Event Collector applet on the Broker VM.

1. Locate the PFX file you downloaded from the Cortex XSIAM console and double-click to open the **Certificate Import Wizard**.
2. In the **Certificate Import Wizard**:
   1. Select **Local Machine**, and then click **Next**.
   2. Verify the **File name** field displays the PFX certificate file you downloaded and click **Next**.
   3. In the **Passwords** field, enter the **Client Certificate Export Password** you defined in the Cortex XSIAM console, followed by **Next**.
   4. Select **Automatically select the certificate store based on the type of certificate**, and then click **Next** and **Finish**.
3. From a command prompt, run `certlm.msc`.
4. In **File Explorer**, navigate to **Certificates** and verify the following for each of the folders:
   * In the **Personal** → **Certificates** folder, ensure the certificate `forwarder.wec.paloaltonetworks.com` is displayed.
   * In the **Trusted Root Certification Authorities** → **Certificates** folder, ensure the CA `ca.wec.paloaltonetworks.com` is displayed.\
     NOTE: You can see more than one `ca.wec.paloaltonetworks.com` and `forwarder.wec.paloaltonetworks.com` file from a previous installation in the directory, so select the file with the most extended Expiration Date. You can verify that you are using the correct certificate:
     * To verify the client certificate in the **Personal** → **Certificates** folder is related to the CA, you can select your `forwarder.wec.paloaltonetworks.com` file and from the **Certification Path** tab, double-click `ca.wec.paloaltonetworks.com`. In the **Details** tab, set **Show** to **Properties only**, and verify the **Thumbprint** matches the `ca.wec.paloaltonetworks.com` file thumbprint.
     * For the **Trusted Root Certificate** (CA certificate), you can verify the thumbprint of your `ca.wec.paloaltonetworks.com` file matches the **Subscription Manager URL** by double-clicking the file and from the **Details** tab verifying the thumbprint.
5. Navigate to **Certificates** → **Personal** → **Certificates**.
6. Right-click the certificate and navigate to **All tasks** → **Manage Private Keys**.
7.  In the **Permissions** window, select **Add** and in the **Enter the object name** section, enter **`NETWORK SERVICE`**, and then click **Check Names** to verify the object name. The object name is displayed with an underline when valid and then click **OK**.

    ![certificate-permission.png](https://2786854933-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FAEIjuYE3RXcIfmuQnBbm%2Fuploads%2Fgit-blob-9fe157689f616cb9e97bb1907489e4b6ed7a95fe%2F3a138fd67dbfc3d7550fcc4433e914142f2a9f5ac9120357eed3f9fb1653d30e.png?alt=media)
8.  Click **OK**, verify the **Group or user names** that are displayed, and then click **Apply Permissions for private keys**.

    ![verify-permissions.png](https://2786854933-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FAEIjuYE3RXcIfmuQnBbm%2Fuploads%2Fgit-blob-3f49f0bb5d3de934ea1b90952268c9e4f014c7fb%2F45e23f2c247728fea6e0c3520a1062beff1646539b11195a910e2cda573e872f.png?alt=media)
{% endstep %}

{% step %}
### Configure the subscription manager

1. Navigate to **Computer Configuration** → **Policies** → **Administrative Templates: Policy definitions** → **Windows Components** → **Event Forwarding**, right-click **Configure target Subscription Manager** and select **Edit**.\
   ![target-subscription-manager.png](https://2786854933-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FAEIjuYE3RXcIfmuQnBbm%2Fuploads%2Fgit-blob-c8f2ab069af7f47e3dbd583200cd2abc375355f8%2Fe8b315f4aca50dfbc5589eeae0f62978df6f8239e3920d67882dd40f07123ec7.png?alt=media)
2. In the **Configure target Subscription Manager** window, perform the following:
   1. Mark **Configure target Subscription Manager** as **Enabled**.
   2. In the **Options** section, select **Show** and in the **Show Contents** window, paste the **Subscription Manager URL** you copied from the Cortex XSIAM console, and then click **OK**.
   3. Click **Apply** and **OK** to save your changes.
{% endstep %}

{% step %}
### Complete the WEF Client certificate renewal

On every WEF DC, perform the following from a command prompt:

1. Run `gpupdate /force` to update the group policy.
2. To apply the configurations, `Restart-Service WinRM`.
{% endstep %}
{% endstepper %}

### Task 2. Renew your WEC server certificate in Cortex XSIAM

{% hint style="info" %}
Only perform this step under the following conditions:

* You have completed the WEF certification renewal process for ALL clients in your environment. Otherwise, events from the WEFs that you did not install the new client certificate will not be collected by the WEC.
* You are approaching the WEC server CA certificate expiration date, which is 2 years after the Windows Event Collector applet activation, and receive a notification in the Cortex XSIAM console.
{% endhint %}

1. Select **Settings** → **Configurations** → **Data Broker** → **Broker VMs**.
2. Do one of the following:
   * On the **Brokers** tab, find the Broker VM, and in the **APPS** column, left-click the WEC connection to display the Windows Event Collector settings, and select **Renew WEC Server Certificate**.
   * On the **Clusters** tab, find the Broker VM, and in the **APPS** column, left-click the WEC connection to display the Windows Event Collector settings, and select **Renew WEC Server Certificate**.
3.  Click **Renew**.

    Once Cortex XSIAM renews the WEC server certificate, the status of the WEC in the **APPS** field on the **Broker VMs** machine is **Connected** indicating the applet is running. In addition, the health status of the Windows Event Collector applet is now green instead of yellow and the warning message that appeared when you hovered over the health status no longer appears. Your WEC server certificate is issued with a lifespan of 12 months.

    We also suggest that you run the following XQL query to verify that your event logs are being captured:

    ```sql

    dataset = xdr_data 
    | filter _product = "Windows" 
    | fields _vendor,_product,action_evtlog_level,action_evtlog_event_id 
    | sort desc _time 
    | limit 20
    ```

{% hint style="info" %}
If this query does not display results with a timestamp from after the renewal process, it could indicate that the renewal process is not complete, so wait a few minutes before running another query. If you are still having a problem, contact Technical Support.
{% endhint %}
