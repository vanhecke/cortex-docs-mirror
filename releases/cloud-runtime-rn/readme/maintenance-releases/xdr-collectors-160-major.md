# XDR Collectors 1.6.0 (Major)
Applies to: CLOUD CLOUD-RT
src: cortex-cloud-runtime-security-rn/readme/maintenance-releases/xdr-collectors-160-major

The XDR Collectors major release for Windows 1.6.0.5545 and Linux 1.6.0.5548 will be released as part of the Cortex Cloud Runtime Security 2.3 release. This version replaces the previous version released on October 18, 2026 as the major version for the release. The release is divided into two deployments: January 6, 2027 and January 18, 2027.

[shared B0237]

| FEATURE/ISSUE | DESCRIPTION |
|---|---|
| XDR Collectors 1.6.0 upgrade | Newly supported XDR Collector 1.6.0, which upgrades Filebeat and Winlogbeat from 8.15.1 to 9.5.0.
**Filebeat profiles**:

- Before you upgrade, change each **log** input to **filestream** and add a unique **id**.

- After you upgrade, if your profile uses **take_over: true**, update it to **take_over: enabled: true**.

**Winlogbeat profiles**:

- Before you upgrade, if you use Windows Event Forwarding (WEF) or Windows Event Collector (WEC), add **forwarded: true** to every channel that receives forwarded events.

|
| CPATR-29593 | Fixed an issue where the XDR Collector service on Windows could fail to start in time for the Windows Service Control Manager, which did not retry a service that fails to start. |
| CPATR-36340 | Fixed an issue where the XDR Collector service on Windows could fail to respond within the default 30-second service start timeout because of the number of tasks performed during startup. |
| CPATR-39877 | Fixed an issue where the XDR Collector service on Windows could fail to load Service Control Manager (SCM) objects on startup after a machine restart. |
| CPATR-40148 | Fixed an issue where an XDR Collector on Windows that could not read its hardware ID at startup registered again with a new ID, which created duplicate collectors in the Cortex console. |
| CPATR-40289 | Fixed an issue where the XDR Collector service on Windows stopped without reporting the failure to Windows when an error occurred during service initialization, such as a disk I/O error. |
| CPATR-40415 | Fixed an issue where the XDR Collector service on Windows could hang during startup on some machines while identifying the CPU type. |
| CPATR-40750 | Fixed an issue in XDR Collector 1.5.3 where Winlogbeat could stop collecting events while the XDR Collector continued to report it as running. This occurred when the XDR Collector read Winlogbeat's rotated log files at startup while Winlogbeat was trying to delete them. |
| CPATR-40770 | Fixed an issue where upgrading the XDR Collector on Windows could fail and repeatedly roll back on endpoints that already had a newer version of the Microsoft Visual C++ runtime installed, because the installation package included an older version of the runtime. |
