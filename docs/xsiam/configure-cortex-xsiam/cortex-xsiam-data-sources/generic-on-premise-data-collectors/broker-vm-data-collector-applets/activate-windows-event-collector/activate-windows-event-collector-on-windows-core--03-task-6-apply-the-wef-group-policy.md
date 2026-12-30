# Activate Windows Event Collector on Windows Core

Path: Cortex XSIAM Documentation > Configure Cortex XSIAM > Cortex XSIAM Data Sources and Connectors > Generic on-premise data collectors > Broker VM data collector applets > Activate Windows Event Collector > Activate Windows Event Collector on Windows Core
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/generic-on-premise-data-collectors/broker-vm-data-collector-applets/activate-windows-event-collector/activate-windows-event-collector-on-windows-core
Products: cortex-xsiam
Summary: Configure Windows Core event collection for Cortex XSIAM.
Part: 3 of 3
### Task 6. Apply the WEF Group Policy

Link the policy to the OU or the group of Windows servers you would like to configure as event forwarders. In the following flow, the domain controllers are configured as an event forwarder.

1. Select Group Policy Management → \<your domain name> → Domain Controllers, right-click and select Link an existing GPO....
2. In the Select GPO window, click Windows Event Forwarding followed by OK.
3. In an administrative PowerShell console, execute the following commands:
   1.  ```powershell
       PS C:\Users\Administrator> gpupdate /force
       ```

       Verify that the `Computer Policy update has completed successfully. User Policy update has completed successfully.` confirmation message is displayed.
   2. ```powershell
      PS C:\Users\Administrator> Restart-Service WinRM
      ```

### Task 7. Verify Windows Event Forwarding

1. Select Group Policy Management → \<your domain name> → Domain Controllers, right-click and select Link an existing GPO....
2. In the Select GPO window, click Windows Event Forwarding, followed by OK.
3. In an administrative PowerShell console, execute the following commands:
   1.  ```powershell
       PS C:\Users\Administrator> gpupdate /force
       ```

       Verify that the `Computer Policy update has completed successfully. User Policy update has completed successfully.` confirmation message is displayed.
   2. ```powershell
      PS C:\Users\Administrator> Restart-Service WinRM
      ```

### Task 8. Manage the Windows Event Collector (Optional)

After the Windows Event Collector has been activated in the Cortex XSIAM Management Console, left-click the WEC connection in the APPS column to display the Windows Event Collector settings, and select:

* Configure to define the event configuration information.
* Collection Configuration to view or edit existing events or add new events to collect.
* Deactivate to disable the Windows Event Collector.

### Task 9. View Windows Event Collector metrics (Optional)

To view metrics about the Windows Event Collector, left-click the WEC connection in the APPS field for your Broker VM, and you'll see the following metrics:

* Connectivity Status: Whether the applet is connected to Cortex XSIAM.
* Logs Received and Logs Sent: Number of logs received and sent by the applet per second over the last 24 hours. If the number of incoming logs received is larger than the number of logs sent, it could indicate a connectivity issue.
* Resources: Displays the amount of CPU, Memory, and Disk space the applet is using..
