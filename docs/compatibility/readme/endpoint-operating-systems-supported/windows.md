# Windows

Path: Cortex XDR Compatibility Matrix > Where can I install the Cortex XDR agent? > Endpoint operating systems supported > Windows
Source: https://cortex-docs.paloaltonetworks.com/compatibility-matrix/readme/endpoint-operating-systems-supported/windows
Products: cortex-xdr-agent, cortex-xdr
### Supported Windows operating systems

The following Windows operating systems support the Cortex XDR agent.

> **Note:** ### Note
>
> **Note:** Due to a limitation on Windows Servers, Cortex XDR agent will not register with the Microsoft Security Center.

**Install the Cortex XDR agent on unsupported-ACS OS versions**

Microsoft Trusted Signing (Azure Code Signing) Directive

Since March 2023, Microsoft request security vendors to sign binaries using [Trusted Signing (formerly Azure Code Signing)](https://techcommunity.microsoft.com/t5/security-compliance-and-identity/azure-code-signing-democratizing-trust-for-developers-and/ba-p/3604669). As a result, Cortex XDR agent versions require a specific Microsoft Windows patch. Note that any machines without this Windows patch are not able to install or upgrade to newer versions of Cortex XDR agent. This mainly impacted Windows machines running Windows 10 or below; Windows 11 machines have this patch pre-installed. Windows 7 machines must have an extended support license in order to install the patch. Additional information about the security patch and the specific patch numbers required per operating system build, KB5022661/KB4474419 . In cases where the Microsoft security patch has since expired, ACS support is achieved by installing cumulative updates after the release of the initial KB patch.

Cortex XDR agent versions later than 8.3-CE will automatically detect an ACS-unsupported OS and allow the installation to complete successfully.

In agent versions 7.9-CE and 8.3-CE, to override the default behavior, admin must provide an MSI flag, `NO_ACS_SUPPORT=1`, as a parameter to the installer. This flag indicates that the installation is to be made on an ACS-unsupported operating system. A fresh installation is needed for using this flag.

&gt; **Note:** ### Note
&gt;
&gt; **Note:** The NO_ACS_SUPPORT flag cannot be provided as part of an existing Cortex XDR agent upgrade.

If upgrading from a 7.5-CE release line, even without explicitly providing the installer flag, the installer will detect that ACS is unsupported and will treat the installation as if the flag was given.

### Windows 7

> **Note:** ### Note
>
> **Note:** Cortex XDR agent 7.9 was the last version to support Windows 7. Release 7.9.104-CE gives extended support until December 31, 2027. No new capabilities will be developed for these OS versions.

| Windows 7 Operating System | 8.0 and later versions | 7.9.104‑CE |
| --- | --- | --- |
| RTM | — | — |
| Windows 7 SP1 (All editions except Home) | — | ✓ |
| Embedded Standard 7 SP1 | — | ✓ |
| Embedded POSReady 7 (Based on Windows 7 SP1) | — | ✓ |

### Windows 8

All Windows 8 variants were supported until January 2023 (Microsoft EOL + 3 years). Release 7.9-CE, up to release 7.9.104-CE, supports Windows 8.1

No new capabilities will be developed for this OS versions.

### Windows 10

The Enterprise edition is tested for compatibility. Unless specifically stated otherwise, assume that all sub-editions are also compatible.

****
- Cortex XDR agent: 9.4
- : 9.3
- : 9.2
- : 9.1-CE
- : 9.1
- : 8.7-CE

**19H2, 20H1, 20H2, 21H1**
- Cortex XDR agent: —
- : —
- : —
- : —
- : —
- : ✓

**Threshold LTSB, Redstone LTSB, Redstone 5 LTSB, 21H2, 22H2**
- Cortex XDR agent: ✓
- : ✓
- : ✓
- : ✓
- : ✓
- : ✓

**Windows 10 IoT CoreWindows 10 IoT Enterprise**
- Cortex XDR agent: 
- : 
- : 
- : 
- : 
- : 

**✓**
- Cortex XDR agent: ✓
- : ✓
- : ✓
- : ✓
- : ✓
- : 

### Windows 11

The Enterprise edition is tested for compatibility. Unless specifically stated otherwise, assume that all sub-editions are also compatible.

****
- Cortex XDR agent: 9.4
- : 9.3
- : 9.2
- : 9.1-CE
- : 9.1
- : 8.7-CE

**26H2x86_64 and aarch64**
- Cortex XDR agent: 
- : 
- : 
- : 
- : 
- : 

**✓**
- Cortex XDR agent: ✓
- : —
- : ✓
- : —
- : —
- : 

**25H2x86_64 and aarch64**
- Cortex XDR agent: 
- : 
- : 
- : 
- : 
- : 

**✓**
- Cortex XDR agent: ✓
- : ✓
- : ✓
- : ✓
- : —
- : 

**24H2x86_64 and aarch64**
- Cortex XDR agent: 
- : 
- : 
- : 
- : 
- : 

**✓**
- Cortex XDR agent: ✓
- : ✓
- : ✓
- : ✓
- : ✓
- : 

**23H2x86_64 and aarch64**
- Cortex XDR agent: 
- : 
- : 
- : 
- : 
- : 

**✓**
- Cortex XDR agent: ✓
- : ✓
- : ✓
- : ✓
- : ✓
- : 

**22H2x86_64**
- Cortex XDR agent: 
- : 
- : 
- : 
- : 
- : 

**✓**
- Cortex XDR agent: ✓
- : ✓
- : ✓
- : ✓
- : ✓
- : 

> **Note:** ### Note
>
> **Note:** Windows running on ARM is subject to certain limitations, see Known limitations in the latest Cortex XDR agent [release notes](https://cortex-docs.paloaltonetworks.com/agent-release-notes).

### Windows Server

The Datacenter edition is tested for compatibility. Unless specifically stated otherwise, assume that all sub-editions are also compatible.

> **Note:** ### Note
>
> **Note:** Release 7.9-CE, up to release 7.9.102-CE, was supported Windows Server until March 19, 2025.
>
> **Note:** The extended-life agent 7.9.104-CE supports Windows Server 2008 R2 SP1 until December 31, 2027.

****
- Cortex XDR agent: 9.4
- : 9.3
- : 9.2
- : 9.1-CE
- : 9.1
- : 8.7-CE
- : 7.9.104-CE

**2025**
- Cortex XDR agent: ✓
- : ✓
- : ✓
- : ✓
- : ✓
- : ✓
- : —

**2022**
- Cortex XDR agent: ✓
- : ✓
- : ✓
- : ✓
- : ✓
- : ✓
- : —

**2019 LTSC 2019 Core**
- Cortex XDR agent: ✓
- : ✓
- : ✓
- : ✓
- : ✓
- : ✓
- : —

**2016**
- Cortex XDR agent: ✓
- : ✓
- : ✓
- : ✓
- : ✓
- : ✓
- : —

**2012 (Support until Oct 2027) 2012 R2 (Support until Oct 2027)**
- Cortex XDR agent: ✓
- : ✓
- : ✓
- : ✓
- : ✓
- : ✓
- : —

**2012 Core**
- Cortex XDR agent: ✓
- : ✓
- : ✓
- : ✓
- : ✓
- : ✓
- : —

**2008 R2 SP1**
- Cortex XDR agent: —
- : —
- : —
- : —
- : —
- : —
- : ✓
