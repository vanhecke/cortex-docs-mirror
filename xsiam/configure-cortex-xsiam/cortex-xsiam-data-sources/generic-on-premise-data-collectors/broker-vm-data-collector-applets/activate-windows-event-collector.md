---
description: Configure Windows Event Collector for Cortex XSIAM.
tags:
  - cortex-xsiam
---

# Activate Windows Event Collector

After you have configured and registered your Broker VM, activate your Windows Event Collector application.

The Windows Event Collector (WEC) runs on the Broker VM and collects event logs from Windows Servers, including Domain Controllers (DCs). Windows Servers can connect directly to the WEC or through Windows Event Forwarding (WEF). Each WEC can collect events from multiple sources.

When you use WEF, the collection path is Windows event forwarder → WEC on the Broker VM → Cortex XSIAM. To collect event logs, configure and establish trust between the WEFs and the WEC. Mutual authentication over Transport Layer Security (TLS) using server and client certificates establishes this trust. The WEF, a Windows Remote Management (WinRM) plugin, runs under the Network Service account. Therefore, you need to provide the WEFs with the relevant certificates and grant the account access permissions to the private key used for client authentication, for example, to authenticate with WEC.

{% hint style="info" %}
You can also activate the Windows Event Collector on Windows Core. For more information, see [Activate Windows Event Collector on Windows Core](activate-windows-event-collector/activate-windows-event-collector-on-windows-core).
{% endhint %}

{% hint style="warning" %}
Prerequisites

* [Set up and configure Broker VM](../../../data-management/broker-vm/set-up-and-configure-broker-vm)
* Broker VM version 8.0 and later
* You know Windows Active Directory and Domain Controllers.
* You must configure different settings related to the fully qualified domain name (FQDN) where the instructions differ depending on whether you are configuring a standalone Broker VM or High Availability (HA) cluster.\
  \
  **Standalone broker**: A FQDN must be configured for the standalone broker as configured in your local Domain Name System (DNS) server. Therefore, the Broker VM is registered in DNS, its FQDN is resolvable from the events forwarder (Windows server), and the Broker VM FQDN is configured. For more information, see [Configure High Availability Cluster](../../../data-management/broker-vm/broker-vm-high-availability-cluster/configure-high-availability-cluster).\
  \
  **HA cluster:** A FQDN must be configured in the cluster settings as configured in your local DNS server, which points to a Load Balancer. For more information, see [Configure High Availability Cluster](../../../data-management/broker-vm/broker-vm-high-availability-cluster/configure-high-availability-cluster).
* Windows Server 2012 R2 or later.
{% endhint %}

After ingestion, Cortex XSIAM normalizes and saves the Windows event logs in the dataset `xdr_data`. The normalized logs are also saved in a unified format in `microsoft_windows_raw`. This enables you to search the data using Cortex Query Language (XQL) queries, build correlation rules, and generate dashboards based on the data.

Perform the following procedures in the followingorder

### Task 1. Add, configure, and activate a Windows Event Collector

1. Select **Settings** → **Configurations** → **Data Broker** → **Broker VMs**.
2. Do one of the following:
   * On the **Brokers** tab, find the Broker VM, and in the **APPS** column, left-click **Add** → **Windows Event Collector**.
   * On the **Clusters** tab, find the Broker VM, and in the **APPS** column, left-click **Add** → **Windows Event Collector**.
3.  In the **Activate Windows Event Collector** window, define the **Collected Events** to configure the events collected by the applet. This lists event sources from which you want to collect events.

    | Field                   | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
    | ----------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
    | **Source**              | <p>Select from the pre-populated list with the most common event sources on Windows Servers. The event source is the name of the software that logs the events.</p><p>A source provider can only appear once in your list. When selecting event sources, depending on the type event you want to forward, ensure the event source is enabled, for example <a href="https://docs.microsoft.com/en-us/defender-for-identity/configure-windows-event-collection">auditing security events</a>. If the source is not enabled, the source configuration in the given row will fail.</p> |
    | **Min. Event Level**    | Minimum severity level of events that are collected.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
    | **Event IDs Group**     | Whether to Include, Exclude, or collect All event ID groups.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
    | **Minimal TLS Version** | Select either 1.0 or 1.2 (default) as the minimum TLS version allowed. Ensure that you verify that all Windows event forwarders are supporting the minimal defined TLS version.                                                                                                                                                                                                                                                                                                                                                                                                    |

    For example, to forward all the Windows Event Collector events to the Broker VM, define as follows:

    * Source: `ForwardedEvents`
    * Min. Event Level: `Verbose`
    * Event IDs Group: `All`

    By default, Cortex XSIAM collects Palo Alto Networks' predefined **Security** events that are used by Cortex XSIAM detectors. Removing the Security collector interferes with the Cortex XSIAM detection functionality. **Restore to Default** to reinstate the Security event collection.
4. Click **Activate**.\
   After a successful activation, the **APPS** field displays WEC with a green dot indicating a successful connection.

### Task 2. Configure the Windows Event Collector settings

1. In the **APPS** column, left-click the **WEC** connection to display the Windows Event Collector settings, and select **Configure**.
2. In the **Windows Event Forwarder Configuration** window, perform the following tasks:
   1. In the **Subscription Manager URL** field, click the copy icon to configure the subscription manager in the Group Policy Object (GPO) on your domain controller.
   2. Enter a password in the **Define Client Certificate Export Password** field to be used to secure the downloaded WEF certificate that establishes the connection between your DC/WEF and the WEC. You will need this password when the certificate is imported to the events forwarder.
   3. Download the WEF certificate in a Personal Information Exchange (PFX) format to your local machine.\
      To view your Windows Event Forwarding configuration details at any time, select your Broker VM, right-click, and navigate to **Windows Event Collector** → **Configure**.

Cortex XSIAM monitors the certificate and triggers a Certificate Expiration notification 30 days prior to the expiration date. The notification is sent daily, specifying the number of days left on the certificate, or if the certificate has already expired.

Install the certificate and apply the group policy to each Windows Server configured as a WEF. Perform Task 4 only on domain controllers that forward events.

### Task 3. Install your WEF Certificate on the WEF to establish a connection

{% hint style="info" %}
You must install the WEF certificate on every Windows Server, whether DC or not, for the WEFs that are supposed to forward logs to the Windows Event Collector applet on the Broker VM.
{% endhint %}

1. Locate the PFX file you downloaded from the Cortex XSIAM console and double-click to open the **Certificate Import Wizard**.
2. In the **Certificate Import Wizard**:
   1. Select **Local Machine**, and then click **Next**.
   2. Verify the **File name** field displays the PFX certificate file you downloaded, and click **Next**.
   3. In the **Passwords** field, specify the **Client Certificate Export Password** you defined in the Cortex XSIAM, followed by **Next**.
   4. Select **Automatically select the certificate store based on the type of certificate**, and then click **Next** and **Finish**.
3. From a command prompt, run `certlm.msc`.
4. In **File Explorer**, navigate to **Certificates** and verify the following for each of the folders:
   * In the **Personal** → **Certificates** folder, ensure the certificate `forwarder.wec.paloaltonetworks.com` is displayed.
   * In the **Trusted Root Certification Authorities** → **Certificates** folder, ensure the certificate authority (CA) `ca.wec.paloaltonetworks.com` is displayed.
5. Navigate to **Certificates** → **Personal** → **Certificates**.
6. Right-click the certificate and navigate to **All tasks** → **Manage Private Keys**.
7. In the **Permissions** window, select **Add** and in the **Enter the object name** section, enter **`NETWORK SERVICE`**, and then click **Check Names** to verify the object name. The object name is displayed with an underline when valid. and then click **OK**.

<figure><img src="https://2786854933-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FAEIjuYE3RXcIfmuQnBbm%2Fuploads%2Fgit-blob-9fe157689f616cb9e97bb1907489e4b6ed7a95fe%2F3a138fd67dbfc3d7550fcc4433e914142f2a9f5ac9120357eed3f9fb1653d30e.png?alt=media" alt=""><figcaption></figcaption></figure>

8. Click **OK**, verify the **Group or user names** that are displayed, and then click **Apply Permissions for private keys**.

![verify-permissions.png](https://2786854933-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FAEIjuYE3RXcIfmuQnBbm%2Fuploads%2Fgit-blob-3f49f0bb5d3de934ea1b90952268c9e4f014c7fb%2F45e23f2c247728fea6e0c3520a1062beff1646539b11195a910e2cda573e872f.png?alt=media)

### Task 4. Add the Network Service account to the domain controller Event Log Readers group

{% hint style="info" %}
You must install the WEF certificate on every Windows Server, whether DC or not, for the WEFs that are supposed to forward logs to the Windows Event Collector applet on the Broker VM.
{% endhint %}

1.  To enable event forwarders to forward events, the Network Service account must be a member of the Active Directory Event Log Readers group. In PowerShell, execute the following command on the domain controller that is acting as the event forwarder:

    ```powershell
    PS C:\> net localgroup "Event Log Readers" "NT Authority\Network Service" /add
    ```

    Make sure you see `The command completed successfully` message.
2.  Grant access to view the security event logs.

    The security event logs are provided by default, and the instructions below explain how to grant access to view these logs. You'll need to apply these instructions to any other event logs that you configure the WEC to access.

    1.  Run `wevtutil gl security` and take note of your `channelAccess` value.

        ```powershell
        PS C:\Users\Administrator> wevtutil gl security
        name: security
        enabled: true
        type: Admin
        owningPublisher:
        isolation: Custom
        channelAccess: O:BAG:SYD:(A;;0xf0005;;;SY)(A;;0x5;;;BA)(A;;0x1;;;S-1-5-32-573)
        logging:
          logFileName: %SystemRoot%\System32\Winevt\Logs\security.evtx
          retention: false
          autoBackup: false
          maxSize: 134217728
        publishing:
          fileMax: 1
        ```

        Take note of the value: `channelAccess: O:BAG:SYD:(A;;0xf0005;;;SY)(A;;0x5;;;BA)(A;;0x1;;;S-1-5-32-573)`

        <br>
    2.  Run `wevtutil sl security "/ca:<channelAccess value>(A;;0x1;;;S-1-5-20)"`

        ```powershell
        PS C:\Users\Administrator> wevtutil sl security "/ca:O:BAG:SYD:(A;;0xf0005;;;SY)(A;;0x5;;;BA)(A;;0x1;;;S-1-5-32-573)(A;;0x1;;;S-1-5-20)"
        ```

    Make sure you grant access on each of your domain controller hosts.

### Task 5. Create a WEF Group Policy that applies to every Windows server you want to configure as a WEF

1. In a command prompt, open `gpmc.msc`.
2. In the **Group Policy Management** window, navigate to **Domains** → your domain name → **Group Policy Objects**, right-click and select **New**.
3. In the **New GPO** window, enter your group policy **Name**: as **Windows Event Forwarding**, and click **OK**.
4.  Navigate to **Domains** → your domain name → **Group Policy Objects** → **Windows Event Forwarding**, right-click and select **Edit**.

    ![group-policy-management.png](https://2786854933-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FAEIjuYE3RXcIfmuQnBbm%2Fuploads%2Fgit-blob-446b1f4953d674bccd54ff7248e4677befe9b933%2F0ad5ba5cf96364c6c3fb15ee2af61702956d459921e1f1fd7e1025311bebc557.png?alt=media)
5. In the **Group Policy Management Editor**:
   * Set the Windows Remote Management Service for automatic startup.
     1. Select **Computer Configuration** → **Policies** → **Windows Settings** → **Security Settings** → **System Services**, and in the view panel locate and double-click **Windows Remote Management (WS-Management)**.
     2. Mark the **Define this policy setting** checkbox, select **Automatic**, and then click **Apply** and **OK**.
   *   At a minimum for your WEC configuration, you must enable logging of the same events that you have configured to be collected in your WEC configuration on your domain controller. Otherwise, you will not be able to view these events as WEC only controls querying, not logging. For example, if you have configured authentication events to be collected by your WEC using an authentication protocol, such as Kerberos, you should ensure all relevant audit events for authentication are configured on your domain controller. In addition, you should ensure that all relevant audit events that you want collected, such as the success and failure of account logins for Windows Event ID 4625, are properly configured, particularly for those that you want Cortex XSIAM to apply grouping and analytics inspection.

       \
       NOTE: This step overrides any local policy settings.

       \
       Here is an example of how to configure the WEC to collect authentication events using Kerberos as the authentication protocol to enable the collection of Broker VM-supported Kerberos events, Kerberos pre-authentication, authentication, request, and renewal tickets.

       1. Select **Computer Configuration** → **Policies** → **Windows Settings** → **Security Settings** → **Advanced Audit Policy Configuration** → **Audit Policies** → **Account Logon**.
       2.  In the view pane, right-click **Audit Kerberos Authentication Service** and select **Properties**. In the **Audit Kerberos Authentication Service** window, mark **Configure the following audit events:**, and click **Success** and **Failure**, followed by **Apply** and **OK**.

           Repeat for Audit Kerberos Service Ticket Operations.
6.  Configure the subscription manager.

    Navigate to **Computer Configuration** → **Policies** → **Administrative Templates: Policy definitions** → **Windows Components** → **Event Forwarding**, right-click **Configure target Subscription Manager** and select **Edit**.

    ![target-subscription-manager.png](https://2786854933-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FAEIjuYE3RXcIfmuQnBbm%2Fuploads%2Fgit-blob-c8f2ab069af7f47e3dbd583200cd2abc375355f8%2Fe8b315f4aca50dfbc5589eeae0f62978df6f8239e3920d67882dd40f07123ec7.png?alt=media)<br>

    In the **Configure target Subscription Manager** window, perform the following:

    1. Mark **Configure target Subscription Manager** as **Enabled**.
    2. In the **Options** section, select **Show** and in the **Show Contents** window, paste the **Subscription Manager URL** you copied from Cortex XSIAM, and then click **OK**.
    3. Click **Apply** and **OK** to save your changes.
7.  Add Network Service to the Event Log Readers group.

    Select **Computer Configuration** → **Preferences** → **Control Panel Settings** → **Local Users and Groups**, right-click and select **New** → **Local Group**.

    ![event-log-readers.png](https://2786854933-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FAEIjuYE3RXcIfmuQnBbm%2Fuploads%2Fgit-blob-a0b1bdefe9b85ed177441f351ed5cc4e57624954%2F1e80ada580aeca2c437911a5c8a9948cc13553e94cb48cc40d24b84ec7c9d096.png?alt=media)\
    \
    In the **New Local Group Properties** window:

    1. In the **Group name** field, select **Event Log Readers (built-in)**.
    2.  In the **Members** section, click **Add** and enter in the **Name** filed **`Network Service`** followed by **OK**.

        You must type out the name, do not select the name from the browse button.
    3. Click **Apply** and **OK** to save your changes, and close the **Group Policy Management Editor** window.
8.  Configure the Windows Firewall.

    If Windows Firewall is enabled on your event forwarders, you must define an outbound rule to allow the WEF to reach port 5986 on the WEC.

    In the **Group Policy Management** window, select **Computer Configuration** → **Policies** → **Windows Settings** → **Security Settings** → **Windows Firewall with Advanced Security** → **Outbound Rules**, right-click and select **New Rule**.

    In the **New Outbound Rule Wizard,** define the following Steps:

    1. **Rule Type**: Select **Port,** followed by **Next**.
    2. **Protocols and Ports**: Select **TCP** and in the **Specific Remote Ports** field enter **`5986`** followed by **Next**.
    3. **Action**: Select **Allow the connection** followed by **Next**.
    4. **Profile**: Select **Domain** and disable **Private** and **Public,** followed by **Next**.
    5. **Name**: Specify `Windows Event Forwarding`.
    6. To save your changes, click **Finish**.<br>

### Task 6. Apply the WEF Group Policy

Link the policy to the organizational unit (OU) or the group of Windows servers you would like to configure as event forwarders. In the following flow, the domain controllers are configured as an event forwarder.

1. Select **Group Policy Management** → \<your domain name> → **Domain Controllers**, right-click and select **Link an existing GPO...**.
2. In the **Select GPO** window, click **Windows Event Forwarding** followed by **OK**.
3. In an administrative PowerShell console, execute the following commands:
   1.  ```powershell
       PS C:\Users\Administrator> gpupdate /force
       ```

       Verify that the `Computer Policy update has completed successfully. User Policy update has completed successfully.` confirmation message is displayed.
   2. ```powershell
      PS C:\Users\Administrator> Restart-Service WinRM
      ```

### Task 7. Verify Windows Event Forwarding

1.  In an administrative PowerShell console, run the following command:

    ```powershell
    PS C:\Users\Administrator> Get-WinEvent Microsoft-windows-WinRM/operational -MaxEvents 10
    ```
2. Look for `WSMan operation EventDelivery completed successfully` confirmation messages. These indicate events forwarded successfully.

### Task 8. Manage the Windows Event Collector (Optional)

After the Windows Event Collector has been activated in the Cortex XSIAM Management Console, left-click the WEC connection in the **APPS** column to display the Windows Event Collector settings, and select:

* **Configure** to define the event configuration information.
* **Collection Configuration** to view or edit existing or add new events to collect.
* **Deactivate** to disable the Windows Event Collector.

### Task 9. View Windows Event Collector metrics (Optional)

To view metrics about the Windows Event Collector, left-click the WEC connection in the **APPS** field for your Broker VM, and you'll see the following metrics:

* **Connectivity Status**: Whether the applet is connected to Cortex XSIAM.
* **Logs Received and Logs Sent**: Number of logs received and sent by the applet per second over the last 24 hours. If the number of incoming logs received is larger than the number of logs sent, it could indicate a connectivity issue.
* **Resources**: Displays the amount of CPU, Memory, and Disk space the applet is using.
