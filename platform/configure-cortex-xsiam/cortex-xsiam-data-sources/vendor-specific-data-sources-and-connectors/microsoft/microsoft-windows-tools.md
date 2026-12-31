# Microsoft Windows Tools
> Use Microsoft Windows Tools data with Cortex.
Applies to: XSIAM AGENTIX
src: cortex-xsiam/configure-cortex-xsiam/cortex-xsiam-data-sources/vendor-specific-data-sources-and-connectors/microsoft/microsoft-windows-tools, cortex-agentix/configure-cortex-agentix/cortex-agentix-data-sources-and-connectors/vendor-specific-data-sources-and-connectors/microsoft/microsoft-windows-tools

**Warning:**
**Important**

[shared B0041]

This connector is available with any active Cortex license.

Connect to Windows hosts to run scripts and commands remotely for tasks such as acquiring forensic data, gathering information, and remediating hosts. Uses PowerShell Remoting (built on the Windows Management Framework and Windows Remote Management) and the pywinrm library to create remote sessions and execute processes or PowerShell scripts.

[shared B0024]

* [PowerShell Remoting](https://xsoar.pan.dev/docs/reference/integrations/power-shell-remoting): PowerShell Remoting is a comprehensive built-in remoting subsystem that is a part of Microsoft's native Windows management framework (WMF) and Windows remote management (WinRM).\
  This feature allows you to handle most remoting tasks in any configuration you might encounter by creating a remote PowerShell session to Windows hosts and executing commands in the created session.\
  The integration includes out-of-the-box commands which supports agentless forensics for remote hosts.
* [Windows Remote Management](https://xsoar.pan.dev/docs/reference/integrations/windows-remote-management): Uses the Python pywinrm library and commands to execute either a process or using Powershell scripts.

[shared B0025]
