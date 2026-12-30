# Endpoint protection modules

Path: Cortex XSIAM Documentation > Protect your endpoints > Endpoint security > Endpoint protection > Endpoint protection modules
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/protect-your-endpoints/endpoint-security/endpoint-protection/endpoint-protection-modules
Products: cortex-xsiam
Summary: Learn how Cortex XSIAM protection modules detect and prevent endpoint attacks across Windows, macOS, Linux, and Android.
Security profiles use protection modules to detect and prevent endpoint attacks. Module settings are not configurable.

The Cortex XDR agent selects a module based on the attack technique, security policy, and endpoint operating system. Alerts identify the module that detected or prevented the activity.

### Platform support

This table shows the operating systems that each module supports.

**Anti-Ransomware**
- Windows: [image: Supported]
- macOS: [image: Supported]
- Linux: 
- Android: 

**APC protection**
- Windows: [image: Supported]
- macOS: 
- Linux: 
- Android: 

**Behavioral threat**
- Windows: [image: Supported]
- macOS: [image: Supported]
- Linux: [image: Supported]
- Android: 

**Brute force protection**
- Windows: 
- macOS: 
- Linux: [image: Supported]
- Android: 

**Child process protection**
- Windows: [image: Supported]
- macOS: [image: Supported]
- Linux: [image: Supported]
- Android: 

**Container escaping protection**
- Windows: 
- macOS: 
- Linux: [image: Supported]
- Android: 

**CPL protection**
- Windows: [image: Supported]
- macOS: 
- Linux: 
- Android: 

**Data Execution Prevention (DEP)**
- Windows: [image: Supported]
- macOS: 
- Linux: 
- Android: 

**DLL hijacking**
- Windows: [image: Supported]
- macOS: 
- Linux: 
- Android: 

**DLL security**
- Windows: [image: Supported]
- macOS: 
- Linux: 
- Android: 

**Dylib hijacking**
- Windows: 
- macOS: [image: Supported]
- Linux: 
- Android: 

**Exploit kit fingerprint**
- Windows: [image: Supported]
- macOS: 
- Linux: 
- Android: 

**Font protection**
- Windows: [image: Supported]
- macOS: 
- Linux: 
- Android: 

**Gatekeeper enhancement**
- Windows: 
- macOS: [image: Supported]
- Linux: 
- Android: 

**Hash exception**
- Windows: [image: Supported]
- macOS: [image: Supported]
- Linux: [image: Supported]
- Android: [image: Supported]

**Hot patch protection**
- Windows: [image: Supported]
- macOS: 
- Linux: 
- Android: 

**Java deserialization**
- Windows: [image: Supported]
- macOS: 
- Linux: [image: Supported]
- Android: 

**JIT**
- Windows: [image: Supported]
- macOS: [image: Supported]
- Linux: 
- Android: 

**Kernel Integrity Monitor (KIM)**
- Windows: 
- macOS: 
- Linux: [image: Supported]
- Android: 

**LDAP query protection**
- Windows: [image: Supported]
- macOS: 
- Linux: 
- Android: 

**Local analysis**
- Windows: [image: Supported]
- macOS: [image: Supported]
- Linux: [image: Supported]
- Android: 

**Local Threat Evaluation Engine (LTEE)**
- Windows: 
- macOS: 
- Linux: [image: Supported]
- Android: 

**Local privilege escalation protection**
- Windows: [image: Supported]
- macOS: [image: Supported]
- Linux: [image: Supported]
- Android: 

**Malicious device protection**
- Windows: 
- macOS: [image: Supported]
- Linux: 
- Android: 

**Master Boot Record (MBR) Model**
- Windows: [image: Supported]
- macOS: 
- Linux: 
- Android: 

**Network packet inspection engine**
- Windows: [image: Supported]
- macOS: [image: Supported]
- Linux: 
- Android: 

**Null dereference**
- Windows: [image: Supported]
- macOS: 
- Linux: 
- Android: 

**Restricted execution - local path**
- Windows: [image: Supported]
- macOS: 
- Linux: 
- Android: 

**Restricted execution - network location**
- Windows: [image: Supported]
- macOS: 
- Linux: 
- Android: 

**Restricted execution - removable media**
- Windows: [image: Supported]
- macOS: 
- Linux: 
- Android: 

**Reverse shell protection**
- Windows: 
- macOS: 
- Linux: [image: Supported]
- Android: 

**Return-oriented programming (ROP)**
- Windows: [image: Supported]
- macOS: [image: Supported]
- Linux: [image: Supported]
- Android: 

**Structured exception handler (SEH)**
- Windows: [image: Supported]
- macOS: 
- Linux: 
- Android: 

**Shellcode protection**
- Windows: 
- macOS: 
- Linux: [image: Supported]
- Android: 

**ShellLink**
- Windows: [image: Supported]
- macOS: 
- Linux: 
- Android: 

**SO hijacking protection**
- Windows: 
- macOS: 
- Linux: [image: Supported]
- Android: 

**SysExit**
- Windows: [image: Supported]
- macOS: 
- Linux: 
- Android: 

**UASLR**
- Windows: [image: Supported]
- macOS: 
- Linux: 
- Android: 

**UEFI BTP**
- Windows: [image: Supported]
- macOS: 
- Linux: 
- Android: 

**Vulnerable drivers protection**
- Windows: [image: Supported]
- macOS: 
- Linux: 
- Android: 

**WildFire**
- Windows: [image: Supported]
- macOS: [image: Supported]
- Linux: [image: Supported]
- Android: [image: Supported]

**WildFire post-detection (malware and grayware)**
- Windows: [image: Supported]
- macOS: [image: Supported]
- Linux: [image: Supported]
- Android: [image: Supported]

The following sections describe each protection module.

### Anti-Ransomware [](#anti-ransomware)

| Description | Windows | macOS |
| --- | --- | --- |
| Targets encryption-based activity associated with ransomware and can analyze and halt the activity before data loss occurs. | [image: Supported] | [image: Supported] |

### APC protection [](#apc-protection)

| Description | Windows |
| --- | --- |
| Prevents attacks that change the execution order of a process by redirecting an asynchronous procedure call (APC) to point to the malicious shellcode. | [image: Supported] |

### Behavioral threat [](#behavioral-threat)

**Prevents sophisticated attacks that leverage built-in OS executables and common administration utilities by continuously monitoring endpoint activity for malicious causality chains.**
- Windows: [image: Supported]
- macOS: [image: Supported]
- Linux: [image: Supported]

### Brute force protection [](#brute-force-protection)

| Description | Linux |
| --- | --- |
| Prevents attackers from hijacking the process control flow by monitoring memory layout enumeration attempts. | [image: Supported] |

### Child process protection [](#child-process-protection)

**Prevents script-based attacks that are used to deliver malware, such as ransomware, by blocking known targeted processes from launching child processes that are commonly used to bypass traditional security approaches.**
- Windows: [image: Supported]
- macOS: [image: Supported]
- Linux: [image: Supported]

### Container escaping protection [](#container-escaping-protection)

| Description | Linux |
| --- | --- |
| Prevents container-escaping attempts. | [image: Supported] |

### CPL protection [](#cpl-protection)

| Description | Windows |
| --- | --- |
| Protects against vulnerabilities related to the display routine for Windows Control Panel Library (CPL) shortcut images, which can be used as a malware infection vector. | [image: Supported] |

### Data Execution Prevention (DEP) [](#data-execution-prevention-dep)

| Description | Windows |
| --- | --- |
| Prevents areas of memory defined to contain only data from running executable code. | [image: Supported] |

### DLL hijacking [](#dll-hijacking)

| Description | Windows |
| --- | --- |
| Prevents DLL-hijacking attacks where the attacker attempts to load dynamic-link libraries on Windows operating systems from unsecured locations to gain control of a process. | [image: Supported] |

### DLL security [](#dll-security)

| Description | Windows |
| --- | --- |
| Prevents access to crucial DLL metadata from untrusted code locations. | [image: Supported] |

### Dylib hijacking [](#dylib-hijacking)

| Description | macOS |
| --- | --- |
| Prevents Dylib-hijacking attacks where the attacker attempts to load dynamic libraries on macOS from unsecured locations to gain control of a process. | [image: Supported] |

### Exploit kit fingerprint [](#exploit-kit-fingerprint)

| Description | Windows |
| --- | --- |
| Protects against the fingerprinting technique used by browser exploit kits to identify information: such as the OS or applications which run on an endpoint—that attackers can leverage when launching an attack to evade protection capabilities. | [image: Supported] |

### Font protection [](#font-protection)

| Description | Windows |
| --- | --- |
| Prevents improper font handling, a common target of exploits. | [image: Supported] |

### Gatekeeper enhancement [](#gatekeeper-enhancement)

| Description | macOS |
| --- | --- |
| Enhances the macOS gatekeeper functionality that allows apps to run based on their digital signature. This module provides an additional layer of protection by extending gatekeeper functionality to bundles and child processes so you can enforce the signature level of your choice. | [image: Supported] |

### Hash exception [](#hash-exception)

**Halts execution of files that an administrator identified as malware regardless of the WildFire verdict.**
- Windows: [image: Supported]
- macOS: [image: Supported]
- Linux: [image: Supported]
- Android: [image: Supported]

### Hot patch protection [](#hot-patch-protection)

| Description | Windows |
| --- | --- |
| Prevents the use of system functions to bypass DEP and address space layout randomization (ASLR). | [image: Supported] |

### Java deserialization [](#java-deserialization)

| Description | Windows | Linux |
| --- | --- | --- |
| Blocks attempts to execute malicious code during the Java objects deserialization process on Java-based servers. | [image: Supported] | [image: Supported] |

### JIT [](#jit)

| Description | Windows | macOS |
| --- | --- | --- |
| Prevents an attacker from bypassing the operating system's memory mitigations using just-in-time (JIT) compilation engines. | [image: Supported] | [image: Supported] |

### Kernel Integrity Monitor (KIM) [](#kernel-integrity-monitor-kim)

| Description | Linux |
| --- | --- |
| Prevents rootkit and vulnerability exploitation on Linux endpoints. On the first detection of suspicious rootkit behavior, the behavioral threat protection (BTP) module generates a Cortex XDR Agent alert. Cortex XSIAM stitches logs about the process that loaded the kernel module with other logs relating to the kernel module to aid in the alert investigation. When the Cortex XDR agent detects subsequent rootkit behavior, it blocks the activity. | [image: Supported] |

### LDAP query protection [](#ldap-query-protection)

| Description | Windows |
| --- | --- |
| Analyzes and acts upon suspicious LDAP queries received by the Domain Controller, to detect and block Active Directory reconnaissance attacks. | [image: Supported] |

### Local analysis [](#local-analysis)

**Examines hundreds of characteristics of an unknown executable file, DLL, or macro to determine if it is likely to be malware. The local analysis module uses a static set of pattern-matching rules that inspect multiple file features and attributes, and a statistical model that was developed using machine learning on WildFire threat intelligence.**
- Windows: [image: Supported]
- macOS: [image: Supported]
- Linux: [image: Supported]

### Local Threat Evaluation Engine (LTEE) [](#local-threat-evaluation-engine-ltee)

| Description | Linux |
| --- | --- |
| Protects against malicious PHP files arriving from the web server. | [image: Supported] |

### Local privilege escalation protection [](#local-privilege-escalation-protection)

**Prevents attackers from performing malicious activities that require privileges that are higher than those assigned to the attacked or malicious process.**
- Windows: [image: Supported]
- macOS: [image: Supported]
- Linux: [image: Supported]

### Malicious device protection [](#malicious-device-protection)

| Description | macOS |
| --- | --- |
| Protects your systems from unauthorized hardware attacks and malicious Human Interface Devices (HIDs) such as malicious USB devices. | [image: Supported] |

### Master Boot Record (MBR) Model [](#master-boot-record-mbr-model)

| Description | Windows |
| --- | --- |
| Protects against malicious Master Boot Record (MBR) manipulations. | [image: Supported] |

### Network packet inspection engine [](#network-packet-inspection-engine)

| Description | Windows | macOS |
| --- | --- | --- |
| Analyzes network packet data to detect malicious behavior at the network level. The engine uses Palo Alto Networks NGFW content rules and Cortex XDR content rules from the Research Team. Security content updates these rules. | [image: Supported] | [image: Supported] |

### Null dereference [](#null-dereference)

| Description | Windows |
| --- | --- |
| Prevents malicious code from mapping to address zero in the memory space, making null dereference vulnerabilities unexploitable. | [image: Supported] |

### Restricted execution - local path [](#restricted-execution---local-path)

| Description | Windows |
| --- | --- |
| Prevents unauthorized execution from a local path. | [image: Supported] |

### Restricted execution - network location [](#restricted-execution---network-location)

| Description | Windows |
| --- | --- |
| Prevents unauthorized execution from a network path. | [image: Supported] |

### Restricted execution - removable media [](#restricted-execution---removable-media)

| Description | Windows |
| --- | --- |
| Prevents unauthorized execution from removable media. | [image: Supported] |

### Reverse shell protection [](#reverse-shell-protection)

| Description | Linux |
| --- | --- |
| Blocks malicious activity where an attacker redirects standard input and output streams to network sockets. | [image: Supported] |

### Return-oriented programming (ROP) [](#rop)

**Protects against the use of ROP by protecting APIs used in ROP chains.**
- Windows: [image: Supported]
- macOS: [image: Supported]
- Linux: [image: Supported]

### Structured exception handler (SEH) [](#seh)

| Description | Windows |
| --- | --- |
| Prevents hijacking of SEH, a commonly exploited control structure that can contain multiple SEH blocks that form a linked list chain, which contains a sequence of function records. | [image: Supported] |

### Shellcode protection [](#shellcode-protection)

| Description | Linux |
| --- | --- |
| Reserves and protects certain areas of memory commonly used to house payloads using heap spray techniques. | [image: Supported] |

### ShellLink [](#shelllink)

| Description | Windows |
| --- | --- |
| Prevents shell-link logical vulnerabilities. | [image: Supported] |

### SO hijacking protection [](#so-hijacking-protection)

| Description | Linux |
| --- | --- |
| Prevents dynamic loading of libraries from unsecured locations to gain control of a process. | [image: Supported] |

### SysExit [](#sysexit)

| Description | Windows |
| --- | --- |
| Prevents using system calls to bypass other protection capabilities. | [image: Supported] |

### UASLR [](#uaslr)

| Description | Windows |
| --- | --- |
| Improves or altogether implements ASLR (address space layout randomization) with greater entropy, robustness, and strict enforcement. | [image: Supported] |

### UEFI BTP [](#uefi-btp)

| Description | Windows |
| --- | --- |
| Reinforces the malware protection from pre-boot attacks. | [image: Supported] |

### Vulnerable drivers protection [](#vulnerable-drivers-protection)

| Description | Windows |
| --- | --- |
| Detects attempts to load vulnerable drivers. | [image: Supported] |

### WildFire [](#wildfire)

**Leverages WildFire for threat intelligence to determine whether a file is malware. In the case of unknown files, Cortex XDR can forward samples to WildFire for in-depth analysis.**
- Windows: [image: Supported]
- macOS: [image: Supported]
- Linux: [image: Supported]
- Android: [image: Supported]

### WildFire post-detection (malware and grayware) [](#wildfire-post-detection-malware-and-grayware)

**Identifies a file that was previously allowed to run on an endpoint that is now determined to be malware. Post-detection events provide notifications for each endpoint on which the file is executed.**
- Windows: [image: Supported]
- macOS: [image: Supported]
- Linux: [image: Supported]
- Android: [image: Supported]
