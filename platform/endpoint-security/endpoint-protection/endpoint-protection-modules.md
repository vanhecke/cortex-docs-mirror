# Endpoint protection modules
> Security modules are activated for your endpoints depending on the chosen security profile and the operating system on the endpoint.
Applies to: CLOUD-RT
Other versions: XSIAM `../../protect-your-endpoints/endpoint-security/endpoint-protection/endpoint-protection-modules.md`
src: cortex-cloud-runtime-security/endpoint-security/endpoint-protection/endpoint-protection-modules

Each security profile applies multiple security modules to protect your endpoints from a wide range of attack techniques. While the settings for each security module are not configurable, the Cortex XDR agent activates a specific protection module depending on the type of attack, the configuration of your security policy, and the operating system of the endpoint.

When a security event occurs, the Cortex XDR agent logs details about the event including the security module employed by the Cortex XDR agent to detect and prevent the attack based on the technique. To help you understand the nature of the attack, the alert identifies the protection module the Cortex XDR agent employed.

The following table lists the modules and the platforms on which they are supported. A dash (—) indicates that the module is not supported.

| Module | Windows | Mac | Linux |
|---|---|---|---|
| **Anti-Ransomware**
Targets encryption-based activity associated with ransomware and have the ability to analyze and halt ransomware activity before any data loss occurs.
| [icon: check mark] | [icon: check mark] | — |
| **APC protection**
Prevents attacks that change the execution order of a process by redirecting an asynchronous procedure call (APC) to point to the malicious shellcode.
| [icon: check mark] | — | — |
| **Behavioral threat**
Prevents sophisticated attacks that leverage built-in OS executables and common administration utilities by continuously monitoring endpoint activity for malicious causality chains.
| [icon: check mark] | [icon: check mark] | [icon: check mark] |
| **Brute force protection**
Prevents attackers from hijacking the process control flow by monitoring memory layout enumeration attempts.
| — | — | [icon: check mark] |
| **Child process protection**
Prevents script-based attacks that are used to deliver malware, such as ransomware, by blocking known targeted processes from launching child processes that are commonly used to bypass traditional security approaches.
| [icon: check mark] | [icon: check mark] | [icon: check mark] |
| **Container escaping protection**
Prevents container-escaping attempts
| — | — | [icon: check mark] |
| **CPL protection**
Protects against vulnerabilities related to the display routine for Windows Control Panel Library (CPL) shortcut images, which can be used as a malware infection vector.
| [icon: check mark] | — | — |
| **Data Execution Prevention (DEP)**
Prevents areas of memory defined to contain only data from running executable code.
| [icon: check mark] | — | — |
| **DLL hijacking**
Prevents DLL-hijacking attacks where the attacker attempts to load dynamic-link libraries on Windows operating systems from unsecured locations to gain control of a process.
| [icon: check mark] | — | — |
| **DLL security**
Prevents access to crucial DLL metadata from untrusted code locations.
| [icon: check mark] | — | — |
| **Dylib hijacking**
Prevents Dylib-hijacking attacks where the attacker attempts to load dynamic libraries on Mac operating systems from unsecured locations to gain control of a process.
| — | [icon: check mark] | — |
| **Exploit kit fingerprint**
Protects against the fingerprinting technique used by browser exploit kits to identify information: such as the OS or applications which run on an endpoint—that attackers can leverage when launching an attack to evade protection capabilities.
| [icon: check mark] | — | — |
| **Font protection**
Prevents improper font handling, a common target of exploits.
| [icon: check mark] | — | — |
| **Gatekeeper enhancement**
Enhances the macOS gatekeeper functionality that allows apps to run based on their digital signature. This module provides an additional layer of protection by extending gatekeeper functionality to bundles and child processes so you can enforce the signature level of your choice.
| — | [icon: check mark] | — |
| **Hash exception**
Halts execution of files that an administrator identified as malware regardless of the WildFire verdict.
| [icon: check mark] | [icon: check mark] | [icon: check mark] |
| **Hot patch protection**
Prevents the use of system functions to bypass DEP and address space layout randomization (ASLR).
| [icon: check mark] | — | — |
| **Java deserialization**
Blocks attempts to execute malicious code during the Java objects deserialization process on Java-based servers.
| [icon: check mark] | — | [icon: check mark] |
| **JIT**
Prevents an attacker from bypassing the operating system's memory mitigations using just-in-time (JIT) compilation engines.
| [icon: check mark] | [icon: check mark] | — |
| **Kernel Integrity Monitor (KIM)**
Prevents rootkit and vulnerability exploitation on Linux endpoints. On the first detection of suspicious rootkit behavior, the behavioral threat protection (BTP) module generates a Cortex XDR Agent alert. Cortex Cloud stitches logs about the process that loaded the kernel module with other logs relating to the kernel module to aid in the alert investigation. When the Cortex XDR agent detects subsequent rootkit behavior, it blocks the activity.
| — | — | [icon: check mark] |
| **LDAP query protection**
Analyzes and acts upon suspicious LDAP queries received by the Domain Controller, to detect and block Active Directory reconnaissance attacks.
| [icon: check mark] | — | — |
| **Local analysis**
Examines hundreds of characteristics of an unknown executable file, DLL, or macro to determine if it is likely to be malware. The local analysis module uses a static set of pattern-matching rules that inspect multiple file features and attributes, and a statistical model that was developed using machine learning on WildFire threat intelligence.
| [icon: check mark] | [icon: check mark] | [icon: check mark] |
| **Local Threat Evaluation Engine (LTEE)**
Protects against malicious PHP files arriving from the web server.
| — | — | [icon: check mark] |
| **Local privilege escalation protection**
Prevents attackers from performing malicious activities that require privileges that are higher than those assigned to the attacked or malicious process.
| [icon: check mark] | [icon: check mark] | [icon: check mark] |
| **Malicious device protection**
Protects your systems from unauthorized hardware attacks and malicious Human Interface Devices (HIDs) such as malicious USB devices.
| — | [icon: check mark] | — |
| **Master Boot Record (MBR) Model**
Protects against malicious Master Boot Record (MBR) manipulations.
| [icon: check mark] | — | — |
| **Network packet inspection engine**
Analyze network packet data to detect malicious behavior already at the network level. The engine leverages both Palo Alto Networks NGFW content rules, and new Cortex XDR content rules created by the Research Team which are updated through the security content.
| [icon: check mark] | [icon: check mark] | — |
| **Null dereference**
Prevents malicious code from mapping to address zero in the memory space, making null dereference vulnerabilities unexploitable.
| [icon: check mark] | — | — |
| **Restricted execution - local path**
Prevents unauthorized execution from a local path.
| [icon: check mark] | — | — |
| **Restricted execution - network location**
Prevents unauthorized execution from a network path.
| [icon: check mark] | — | — |
| **Restricted execution - removable media**
Prevents unauthorized execution from removable media.
| [icon: check mark] | — | — |
| **Reverse shell protection**
Blocks malicious activity where an attacker redirects standard input and output streams to network sockets.
| — | — | [icon: check mark] |
| **ROP**
Protects against the use of return-oriented programming (ROP) by protecting APIs used in ROP chains.
| [icon: check mark] | [icon: check mark] | [icon: check mark] |
| **SEH**
Prevents hijacking of the structured exception handler (SEH), a commonly exploited control structure that can contain multiple SEH blocks that form a linked list chain, which contains a sequence of function records.
| [icon: check mark] | — | — |
| **Shellcode protection**
Reserves and protects certain areas of memory commonly used to house payloads using heap spray techniques.
| — | — | [icon: check mark] |
| **ShellLink**
Prevents shell-link logical vulnerabilities.
| [icon: check mark] | — | — |
| **SO hijacking protection**
Prevents dynamic loading of libraries from unsecured locations to gain control of a process.
| — | — | [icon: check mark] |
| **SysExit**
Prevents using system calls to bypass other protection capabilities.
| [icon: check mark] | — | — |
| **UASLR**
Improves or altogether implements ASLR (address space layout randomization) with greater entropy, robustness, and strict enforcement.
| [icon: check mark] | — | — |
| **UEFI BTP**
Reinforces the malware protection from pre-boot attacks.
| [icon: check mark] | — | — |
| **Vulnerable drivers protection**
Detect attempts to load vulnerable drivers.
| [icon: check mark] | — | — |
| **WildFire**
Leverages WildFire for threat intelligence to determine whether a file is malware. In the case of unknown files, Cortex XDR can forward samples to WildFire for in-depth analysis.
| [icon: check mark] | [icon: check mark] | [icon: check mark] |
| **WildFire post-detection (malware and grayware)**
Identifies a file that was previously allowed to run on an endpoint that is now determined to be malware. Post-detection events provide notifications for each endpoint on which the file is executed.
| [icon: check mark] | [icon: check mark] | [icon: check mark] |
