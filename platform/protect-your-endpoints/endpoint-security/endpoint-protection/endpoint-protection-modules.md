# Endpoint protection modules
> Learn how Cortex XSIAM protection modules detect and prevent endpoint attacks across Windows, macOS, Linux, and Android.
Applies to: XSIAM
Other versions: CLOUD-RT `../../../endpoint-security/endpoint-protection/endpoint-protection-modules.md`
src: cortex-xsiam/protect-your-endpoints/endpoint-security/endpoint-protection/endpoint-protection-modules

Security profiles use protection modules to detect and prevent endpoint attacks. Module settings are not configurable.

The Cortex XDR agent selects a module based on the attack technique, security policy, and endpoint operating system. Alerts identify the module that detected or prevented the activity.

### Platform support

This table shows the operating systems that each module supports.

| Module | Windows | macOS | Linux | Android |
|---|---|---|---|---|
| Anti-Ransomware | Supported | Supported | | |
| APC protection | Supported | | | |
| Behavioral threat | Supported | Supported | Supported | |
| Brute force protection | | | Supported | |
| Child process protection | Supported | Supported | Supported | |
| Container escaping protection | | | Supported | |
| CPL protection | Supported | | | |
| Data Execution Prevention (DEP) | Supported | | | |
| DLL hijacking | Supported | | | |
| DLL security | Supported | | | |
| Dylib hijacking | | Supported | | |
| Exploit kit fingerprint | Supported | | | |
| Font protection | Supported | | | |
| Gatekeeper enhancement | | Supported | | |
| Hash exception | Supported | Supported | Supported | Supported |
| Hot patch protection | Supported | | | |
| Java deserialization | Supported | | Supported | |
| JIT | Supported | Supported | | |
| Kernel Integrity Monitor (KIM) | | | Supported | |
| LDAP query protection | Supported | | | |
| Local analysis | Supported | Supported | Supported | |
| Local Threat Evaluation Engine (LTEE) | | | Supported | |
| Local privilege escalation protection | Supported | Supported | Supported | |
| Malicious device protection | | Supported | | |
| Master Boot Record (MBR) Model | Supported | | | |
| Network packet inspection engine | Supported | Supported | | |
| Null dereference | Supported | | | |
| Restricted execution - local path | Supported | | | |
| Restricted execution - network location | Supported | | | |
| Restricted execution - removable media | Supported | | | |
| Reverse shell protection | | | Supported | |
| Return-oriented programming (ROP) | Supported | Supported | Supported | |
| Structured exception handler (SEH) | Supported | | | |
| Shellcode protection | | | Supported | |
| ShellLink | Supported | | | |
| SO hijacking protection | | | Supported | |
| SysExit | Supported | | | |
| UASLR | Supported | | | |
| UEFI BTP | Supported | | | |
| Vulnerable drivers protection | Supported | | | |
| WildFire | Supported | Supported | Supported | Supported |
| WildFire post-detection (malware and grayware) | Supported | Supported | Supported | Supported |

The following sections describe each protection module.

### Anti-Ransomware

| Description | Windows | macOS |
|---|---|---|
| Targets encryption-based activity associated with ransomware and can analyze and halt the activity before data loss occurs. | Supported | Supported |

### APC protection

| Description | Windows |
|---|---|
| Prevents attacks that change the execution order of a process by redirecting an asynchronous procedure call (APC) to point to the malicious shellcode. | Supported |

### Behavioral threat

| Description | Windows | macOS | Linux |
|---|---|---|---|
| Prevents sophisticated attacks that leverage built-in OS executables and common administration utilities by continuously monitoring endpoint activity for malicious causality chains. | Supported | Supported | Supported |

### Brute force protection

| Description | Linux |
|---|---|
| Prevents attackers from hijacking the process control flow by monitoring memory layout enumeration attempts. | Supported |

### Child process protection

| Description | Windows | macOS | Linux |
|---|---|---|---|
| Prevents script-based attacks that are used to deliver malware, such as ransomware, by blocking known targeted processes from launching child processes that are commonly used to bypass traditional security approaches. | Supported | Supported | Supported |

### Container escaping protection

| Description | Linux |
|---|---|
| Prevents container-escaping attempts. | Supported |

### CPL protection

| Description | Windows |
|---|---|
| Protects against vulnerabilities related to the display routine for Windows Control Panel Library (CPL) shortcut images, which can be used as a malware infection vector. | Supported |

### Data Execution Prevention (DEP)

| Description | Windows |
|---|---|
| Prevents areas of memory defined to contain only data from running executable code. | Supported |

### DLL hijacking

| Description | Windows |
|---|---|
| Prevents DLL-hijacking attacks where the attacker attempts to load dynamic-link libraries on Windows operating systems from unsecured locations to gain control of a process. | Supported |

### DLL security

| Description | Windows |
|---|---|
| Prevents access to crucial DLL metadata from untrusted code locations. | Supported |

### Dylib hijacking

| Description | macOS |
|---|---|
| Prevents Dylib-hijacking attacks where the attacker attempts to load dynamic libraries on macOS from unsecured locations to gain control of a process. | Supported |

### Exploit kit fingerprint

| Description | Windows |
|---|---|
| Protects against the fingerprinting technique used by browser exploit kits to identify information: such as the OS or applications which run on an endpoint—that attackers can leverage when launching an attack to evade protection capabilities. | Supported |

### Font protection

| Description | Windows |
|---|---|
| Prevents improper font handling, a common target of exploits. | Supported |

### Gatekeeper enhancement

| Description | macOS |
|---|---|
| Enhances the macOS gatekeeper functionality that allows apps to run based on their digital signature. This module provides an additional layer of protection by extending gatekeeper functionality to bundles and child processes so you can enforce the signature level of your choice. | Supported |

### Hash exception

| Description | Windows | macOS | Linux | Android |
|---|---|---|---|---|
| Halts execution of files that an administrator identified as malware regardless of the WildFire verdict. | Supported | Supported | Supported | Supported |

### Hot patch protection

| Description | Windows |
|---|---|
| Prevents the use of system functions to bypass DEP and address space layout randomization (ASLR). | Supported |

### Java deserialization

| Description | Windows | Linux |
|---|---|---|
| Blocks attempts to execute malicious code during the Java objects deserialization process on Java-based servers. | Supported | Supported |

### JIT

| Description | Windows | macOS |
|---|---|---|
| Prevents an attacker from bypassing the operating system's memory mitigations using just-in-time (JIT) compilation engines. | Supported | Supported |

### Kernel Integrity Monitor (KIM)

| Description | Linux |
|---|---|
| Prevents rootkit and vulnerability exploitation on Linux endpoints. On the first detection of suspicious rootkit behavior, the behavioral threat protection (BTP) module generates a Cortex XDR Agent alert. Cortex XSIAM stitches logs about the process that loaded the kernel module with other logs relating to the kernel module to aid in the alert investigation. When the Cortex XDR agent detects subsequent rootkit behavior, it blocks the activity. | Supported |

### LDAP query protection

| Description | Windows |
|---|---|
| Analyzes and acts upon suspicious LDAP queries received by the Domain Controller, to detect and block Active Directory reconnaissance attacks. | Supported |

### Local analysis

| Description | Windows | macOS | Linux |
|---|---|---|---|
| Examines hundreds of characteristics of an unknown executable file, DLL, or macro to determine if it is likely to be malware. The local analysis module uses a static set of pattern-matching rules that inspect multiple file features and attributes, and a statistical model that was developed using machine learning on WildFire threat intelligence. | Supported | Supported | Supported |

### Local Threat Evaluation Engine (LTEE)

| Description | Linux |
|---|---|
| Protects against malicious PHP files arriving from the web server. | Supported |

### Local privilege escalation protection

| Description | Windows | macOS | Linux |
|---|---|---|---|
| Prevents attackers from performing malicious activities that require privileges that are higher than those assigned to the attacked or malicious process. | Supported | Supported | Supported |

### Malicious device protection

| Description | macOS |
|---|---|
| Protects your systems from unauthorized hardware attacks and malicious Human Interface Devices (HIDs) such as malicious USB devices. | Supported |

### Master Boot Record (MBR) Model

| Description | Windows |
|---|---|
| Protects against malicious Master Boot Record (MBR) manipulations. | Supported |

### Network packet inspection engine

| Description | Windows | macOS |
|---|---|---|
| Analyzes network packet data to detect malicious behavior at the network level. The engine uses Palo Alto Networks NGFW content rules and Cortex XDR content rules from the Research Team. Security content updates these rules. | Supported | Supported |

### Null dereference

| Description | Windows |
|---|---|
| Prevents malicious code from mapping to address zero in the memory space, making null dereference vulnerabilities unexploitable. | Supported |

### Restricted execution - local path

| Description | Windows |
|---|---|
| Prevents unauthorized execution from a local path. | Supported |

### Restricted execution - network location

| Description | Windows |
|---|---|
| Prevents unauthorized execution from a network path. | Supported |

### Restricted execution - removable media

| Description | Windows |
|---|---|
| Prevents unauthorized execution from removable media. | Supported |

### Reverse shell protection

| Description | Linux |
|---|---|
| Blocks malicious activity where an attacker redirects standard input and output streams to network sockets. | Supported |

### Return-oriented programming (ROP)

| Description | Windows | macOS | Linux |
|---|---|---|---|
| Protects against the use of ROP by protecting APIs used in ROP chains. | Supported | Supported | Supported |

### Structured exception handler (SEH)

| Description | Windows |
|---|---|
| Prevents hijacking of SEH, a commonly exploited control structure that can contain multiple SEH blocks that form a linked list chain, which contains a sequence of function records. | Supported |

### Shellcode protection

| Description | Linux |
|---|---|
| Reserves and protects certain areas of memory commonly used to house payloads using heap spray techniques. | Supported |

### ShellLink

| Description | Windows |
|---|---|
| Prevents shell-link logical vulnerabilities. | Supported |

### SO hijacking protection

| Description | Linux |
|---|---|
| Prevents dynamic loading of libraries from unsecured locations to gain control of a process. | Supported |

### SysExit

| Description | Windows |
|---|---|
| Prevents using system calls to bypass other protection capabilities. | Supported |

### UASLR

| Description | Windows |
|---|---|
| Improves or altogether implements ASLR (address space layout randomization) with greater entropy, robustness, and strict enforcement. | Supported |

### UEFI BTP

| Description | Windows |
|---|---|
| Reinforces the malware protection from pre-boot attacks. | Supported |

### Vulnerable drivers protection

| Description | Windows |
|---|---|
| Detects attempts to load vulnerable drivers. | Supported |

### WildFire

| Description | Windows | macOS | Linux | Android |
|---|---|---|---|---|
| Leverages WildFire for threat intelligence to determine whether a file is malware. In the case of unknown files, Cortex XDR can forward samples to WildFire for in-depth analysis. | Supported | Supported | Supported | Supported |

### WildFire post-detection (malware and grayware)

| Description | Windows | macOS | Linux | Android |
|---|---|---|---|---|
| Identifies a file that was previously allowed to run on an endpoint that is now determined to be malware. Post-detection events provide notifications for each endpoint on which the file is executed. | Supported | Supported | Supported | Supported |
