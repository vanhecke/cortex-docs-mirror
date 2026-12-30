# Troubleshooting resources for Windows

Path: Cortex XDR Agent Administrator Guide > Cortex XDR agent for Windows > Troubleshooting resources for Windows
Source: https://cortex-docs.paloaltonetworks.com/cortex-xdr-agent/9.4-cortex-xdr-agent-admin-guide/cortex-xdr-agent-for-windows/troubleshooting-resources-for-windows
Products: cortex-xdr-agent, cortex-xdr-agent-9.4
Summary: Refer to the following troubleshooting resources for the Cortex XDR agent for Windows.
- Resource: Description
- Services, Drivers, and Processes: `C:\Program Files\Palo Alto Networks\Traps\cyserver.exe`
- Services, Drivers, and Processes: `C:\Program Files\Palo Alto Networks\Cortex XDR Health Helper\xdrhealth.exe`
- Services, Drivers, and Processes: `C:\Program Files\Palo Alto Networks\Traps\cyverak.sys`
- Services, Drivers, and Processes: `C:\Program Files\Palo Alto Networks\Traps\cyvrmtgn.sys`
- Services, Drivers, and Processes: `C:\Program Files\Palo Alto Networks\Traps\cyvrfsfd.sys`
- Services, Drivers, and Processes: `C:\Program Files\Palo Alto Networks\Traps\tedrdrv.sys`
- Services, Drivers, and Processes: `C:\Program Files\Palo Alto Networks\Traps\tdevflt.sys`
- Services, Drivers, and Processes: `C:\Program Files\Palo Alto Networks\Traps\tedrpers-.sys`
- Services, Drivers, and Processes: `C:\Windows\System32\drivers\telam.sys`
- Services, Drivers, and Processes: `C:\Program Files\Palo Alto Networks\Traps\CyveraConsole.exe`
- Services, Drivers, and Processes: `C:\Program Files\Palo Alto Networks\Traps\tlaworker.exe` (background process that is always running)
- Services, Drivers, and Processes: `C:\Program Files\Palo Alto Networks\Traps\cytray.exe` (background process that is always running)
- Services, Drivers, and Processes: `C:\Program Files\Palo Alto Networks\Traps\cytool.exe`
- Services, Drivers, and Processes: `C:\Program Files\Palo Alto Networks\Traps\cydump.exe`
- Services, Drivers, and Processes: `C:\Program Files\Palo Alto Networks\Traps\cyreport.exe`
- Services, Drivers, and Processes: `C:\Program Files\Palo Alto Networks\Traps\cyrprtui.exe`
- Services, Drivers, and Processes: `C:\Program Files\Palo Alto Networks\Traps\cysandbox.exe`
- Services, Drivers, and Processes: `C:\Program Files\Palo Alto Networks\Traps\cyuserserver.exe`
- Services, Drivers, and Processes: `C:\Program Files\Palo Alto Networks\Traps\cywscsvc.exe`
- Services, Drivers, and Processes: `C:\Program Files (x86)\Palo Alto Networks\Traps\cyreport.exe`
- Services, Drivers, and Processes: `C:\Program Files (x86)\Palo Alto Networks\Traps\cyrprtui.exe`
- Services, Drivers, and Processes: `C:\ProgramData\Cyvera\LocalSystem\Python\payload\cortex-xdr-payload.exe`
- Cortex XDR installation log: Specifies any errors encountered during installation of agent components. Use this log file when you need to troubleshoot installation issues. On Windows endpoints, the installer stores the log files in the `temp` or `C:\Users\\AppData\Local\Temp` folder.
- Cortex XDR agent service log: **Windows Vista or a later Windows OS**—`ProgramData\Cyvera\Logs`
- Cortex XDR agent service log: **Windows XP**—`C:\Document and Settings\All Users\Application Data\Cyvera\Logs`
- Cortex XDR agent console log: **Windows Vista or a later Windows OS**—`C:\Users\\AppData\Roaming\Cyvera`
- Cortex XDR agent console log: **Windows XP**—`C:\Document and Settings\\Application Data\Cyvera\Logs`
- Supervisor Command Line Tool (cytool.exe): Allows you to manage agent features and perform advanced troubleshooting on the local endpoint from a command line interface. For more information, see Cytool for Windows.
- Unknown files for analysis: The agent stores unknown files to send to Cortex XDR in the `C:\ProgramData\Cyvera\Temp` folder. After Cortex XDR submits a file to WildFire, the agent deletes the file from the Temp folder. In some cases, third-party Antivirus (AV) applications raise an alert for this folder. If this occurs, we recommend that you add this folder to the allow list in the third-party AV application.
- Cortex XDR Health Helper: Improves the upgrade process of the Cortex XDR agent, which monitors the machine at startup and initiates an upgrade rollback in case of a failed upgrade. As upgrades have multiple re-tries, the next try works on the agent of its original version with no interference. The service only runs at startup and remains in pause mode during other times. To ensure this service is not removed, a periodic task would re-instate the process in case it was removed.
