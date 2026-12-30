# XDR Collectors 1.6.0 (Major)

Path: Cortex Cloud Runtime Security Release Information > Maintenance releases > XDR Collectors 1.6.0 (Major)
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security-rn/readme/maintenance-releases/xdr-collectors-160-major
Products: cortex-cloud, cortex-cloud-runtime
The XDR Collectors major release for Windows 1.6.0.XXXX and Linux 1.6.0.XXXX will be released as part of the Cortex Cloud Runtime Security 2.3 release. This version replaces the previous version released on October 18, 2026 as the major version for the release. The release is divided into two deployments: January 4, 2027 and January 18, 2027.

The following table describes the changes integrated for this release:

- XDR Collectors 1.6.0 upgrade: Before you upgrade, change each **log** input to **filestream** and add a unique **id**.
- XDR Collectors 1.6.0 upgrade: After you upgrade, if your profile uses **take_over: true**, update it to **take_over: enabled: true**.
- XDR Collectors 1.6.0 upgrade: Before you upgrade, if you use Windows Event Forwarding (WEF) or Windows Event Collector (WEC), add **forwarded: true** to every channel that receives forwarded events.
- CPATR-29593: Fixed an issue where the XDR Collector service on Windows could fail to start in time for the Windows Service Control Manager, which did not retry a service that fails to start.
- CPATR-36340: Fixed an issue where the XDR Collector service on Windows could fail to respond within the default 30-second service start timeout because of the number of tasks performed during startup.
- CPATR-39877: Fixed an issue where the XDR Collector service on Windows could fail to load Service Control Manager (SCM) objects on startup after a machine restart.
- CPATR-40148: Fixed an issue where an XDR Collector on Windows that could not read its hardware ID at startup registered again with a new ID, which created duplicate collectors in the Cortex console.
- CPATR-40289: Fixed an issue where the XDR Collector service on Windows stopped without reporting the failure to Windows when an error occurred during service initialization, such as a disk I/O error.
- CPATR-40415: Fixed an issue where the XDR Collector service on Windows could hang during startup on some machines while identifying the CPU type.
- CPATR-40750: Fixed an issue in XDR Collector 1.5.3 where Winlogbeat could stop collecting events while the XDR Collector continued to report it as running. This occurred when the XDR Collector read Winlogbeat's rotated log files at startup while Winlogbeat was trying to delete them.
- CPATR-40770: Fixed an issue where upgrading the XDR Collector on Windows could fail and repeatedly roll back on endpoints that already had a newer version of the Microsoft Visual C++ runtime installed, because the installation package included an older version of the runtime.
