# Endpoint data collection

Path: Cortex XSIAM Documentation > Onboard Cortex XSIAM > Deployment steps > Install Cortex XDR agents > Endpoint data collection
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/onboard-cortex-xsiam/deployment-steps/install-cortex-xdr-agents/endpoint-data-collection
Products: cortex-xsiam, agent-management, admin
Summary: Review endpoint metadata, EDR events, Windows event logs, and performance metrics collected by Cortex XDR agents for Cortex XSIAM.
When the Cortex XDR agent generates an issue on endpoint activity, a minimum set of metadata about the endpoint is sent to the server.

When you enable behavioral threat protection or EDR data collection in your endpoint security policy, the Cortex XDR agent can also continuously monitor endpoint activity for malicious event chains identified by Palo Alto Networks. The endpoint data that the Cortex XDR agent collects when you enable these capabilities varies by platform type.

**Metadata collected for Cortex XDR agent issues**

When the Cortex XDR agent generates an issue on endpoint activity, the following metadata is sent to the server:

| Field | Description |
| --- | --- |
| Absolute timestamp | Kernel system time |
| Relative timestamp | Uptime since the computer started |
| Thread ID | ID of the originating thread |
| Process ID | ID of the originating process |
| Process creation time | Part of the process unique ID per boot session (PID + creation time) |
| Sequence ID | Unique integer per boot session |
| Primary user SID | Unique identifier of the user |
| Impersonating user SID | Unique identifier of the impersonating user, if applicable |

**EDR data collected for Windows endpoints**

- Mount a device (volume and hardware): Mount
- Unmount
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         | - Storage device name
- Storage device class GUID
- Storage device class name
- Storage device bus type
- Storage device volume GUID
- Storage device mount point
- Storage device drive type
- Storage device vendor ID
- Storage device product ID
- Storage device serial number
- Storage device virtual volume image
 |
| Executable metadata                  | Process start                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   | - File size
- File access time
                                                                                                                                                                                                                                                                                                                                                  |
| Files                                | - Create
- Write
- Delete
- Rename
- Move
- Modification
- Symbolic links
- Read
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      | - Full path of the modified file before and after modification
- SHA256 and MD5 hash for the file after modification
- SetInformationFile for timestamps
- File set security (DACL) information
- Resolve hostnames on local network
- Symbolic-link/hard-link and reparse point creation
- File device type (regular file or Named Pipe)
         |
| Image (DLL)                          | Load                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            | - Full path
- Base address
- Target process-id/thread-id
- Image size
- Signature
- SHA256 and MD5 hash for the DLL
- File size
- File access time
                                                                                                                                                                                          |
| Process                              | - Create
- Terminate
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      | - Process ID (PID) of the parent process
- PID of the process
- Full path
- Command line arguments
- Integrity level to determine if the process is running with elevated privileges
- Hash (SHA256 and MD5)
- Signature or signing certificate details
                                                                                           |
| Thread                               | Injection                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       | - Thread ID of the parent thread
- Thread ID of the new or terminating thread
- Process that initiated the thread if from another process
                                                                                                                                                                                                                                 |
| Network                              | - Accept
- Connect
- Create
- Listen
- Close
- Bind
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               | - Source IP address and port
- Destination IP address and port
- Failed connection
- Protocol (TCP/UDP)
- Resolve hostnames on local network
                                                                                                                                                                                                                  |
| Network protocols                    | - DNS request and UDP response
- HTTP connect
- HTTP disconnect
- HTTP proxy parsing
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          | - Origin country
- Remote IP address and port
- Local IP address and port
- Destination IP address and port if proxy connection
- Network connection ID
- IPv6 connection status (true/false)
- External hostname
                                                                                                                                 |
| Network statistics                   | - On-close statistics
- Periodic statistics
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               | - Upload volume on TCP link
- Download volume on TCP link
Traps sends statistics both when a connection is closed, and at periodic intervals while the connection remains open.
                                                                                                                                                                                           |
| Registry                             | - Registry value: - Deletion - Set
- Registry key: - Creation - Deletion - Rename - Addition - Modification (set information) - Restore - Save
Registry key is collected as a real key name, and not as a symbolic link.
Instead of `HKEY_LOCAL_MACHINE\System\CurrentControlSet`, which is a symbolic link`, KEY_LOCAL_MACHINE\System\ControlSet001` will be collected.

Instead of `HKEY_CURRENT_USER`, `HKEY_USERS` will be collected, where SID is a SID of the current user.

 | - Registry path of the modified value or key
- Name of the modified value or key
- Data of the modified value
                                                                                                                                                                                                                                                             |
| Session                              | - Log on
- Log off
- Connect
- Disconnect
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     | - Interactive log-on (log-on at a computer console using credentials such as a username and password)
- Session ID
- Session State (equivalent to the event type)
- Local (physically on the computer) or remote (connected using a terminal services session)
                                                                                                      |
| Host status                          | - Boot
- Suspend
- Resume
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           | - Host name
- OS Version
- Domain
- Previous and current state
                                                                                                                                                                                                                                                                                                      |
| Agent status                         | Agent start                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |                                                                                                                                                                                                                                                                                                                                                                                                       |
| User presence                        | User Detection                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  | Detection when a user is present or idle per active user session on the computer.                                                                                                                                                                                                                                                                                                                     |
| RPC calls                            | - RpcCall
- RpcPreCall
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    | - action_rpc_interface_uuid
- action_rpc_interface_version_major
- action_rpc_interface_version_minor
- action_rpc_func_opnum
- action_rpc_func_str_call_fields (optional)
- action_rpc_func_int_call_fields (optional)
- action_rpc_interface_name
- action_rpc_func_name
                                                                  |
| System calls                         | Syscall types change frequently, and can be observed in each event's data.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      | - action_syscall_string_params
- action_syscall_int_params
- action_syscall_target_instance_id
- action_syscall_target_image_path
- action_syscall_target_image_name
- action_syscall_target_os_pid
- action_syscall_target_thread_id
- address_mapping
                                                                                     |
| Event log                            | See the table below for the list of Windows Event Logs that can be sent to the server.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |                                                                                                                                                                                                                                                                                                                                                                                                       |
| .Net events                          | - .NET DLL Loaded
- .NET DLL Loaded From Buffer
- Amsi Bypass Attempt
- Suspicious .NET To Win32 Calls
- .NET To Native Shellcode Execution Attempt
- Malicious C# Compilation and Execution Attempt
- Powershell Script Execution
- Obfuscated Powershell Execution Attempt
- Deserialization Exploit Attempt
- Webshell Execution Attempt
- Suspicious ASPX execution
- Exchange Vulnerability Attempt
- SharePoint JWT Vulnerability Attempt
                                                                                                                                                         | - DotNetCommon_DotnetCallstack
- DotNetCommon_CLRVersion
- DotNetCommon_ContentVersion
- DotNetCommon_EdrAssemblyVersion
- DotNetCommon_AppDomainId
- Other attributes may be added, depending on the event type and context.
                                                                                                                           |

**Windows event logs collected for Windows endpoints**


## Parts

- [Part 2](endpoint-data-collection--02-part-2.md)
- [Part 3](endpoint-data-collection--03-part-3.md)
- [Part 4](endpoint-data-collection--04-part-4.md)
