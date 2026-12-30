# Endpoint data collection

Path: Cortex Cloud Runtime Security > Endpoint security > Endpoint protection > Endpoint data collection
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-runtime-security/endpoint-security/endpoint-protection/endpoint-data-collection
Products: cortex-cloud-runtime, cortex-cloud
Summary: To aid in endpoint detection and issue investigation, the Cortex XDR agent collects endpoint information when an issue is generated.
Part: 3 of 3


**EDR data collected for Mac endpoints**

- Files: Create
- Write
- Delete
- Rename
- Move
- Open
                        | - Full path of the modified file before and after modification
- SHA256 and MD5 hash for the file after modification
                                                                                                                                                                  |
| Process   | - Start
- Stop
                                                                                  | - Process ID (PID) of the parent process
- PID of the process
- Full path
- Command line arguments
- Integrity level to determine if the process is running with elevated privileges
- Hash (SHA256 and MD5)
- Signature or signing certificate details
 |
| Network   | - Accept
- Connect
- Connect Failure
- Disconnect
- Listen
- Statistics
 | - Source IP address and port
- Destination IP address and port
- Failed connection
- Protocol (TCP/UDP)
- Aggregated send/receive statistics for the connection
                                                                                                     |
| Event log | - Authentication
                                                                                      | - Provider Name
- Data fields
- Message
                                                                                                                                                                                                                                         |

**EDR data collected for Linux endpoints**

- Files: Create
- Open
- Write
- Delete
                                 | - Full path of the file
- Hash of the file
&gt; **Note:**
&gt; For specific files only and only if the file was written.
 |
| - Copy
- Move (rename)
                       | - Full paths of both the original and the modified files
                           |                                                                                                                                                                                                                                                       |
| - Change owner (chown)
- Change mode (chmod)
 | - Full path of the file
- Newly set owner/attributes
                         |                                                                                                                                                                                                                                                       |
| Network                                                            | - Listen
- Accept
- Connect
- Connect failure
- Disconnect
 | - Source IP address and port for explicit binds
- Destination IP address and port
- Failed TCP connections
- Protocol (TCP/UDP)
                                                                                     |
| Process                                                            | - Start
                                                                            | - PID of the child process
- PID of the parent process
- Full image path of the process
- Command line of the process
- Hash of the image (SHA256 &amp; MD5)
                                                 |
| - Stop
                                             | - PID of the stopped process
                                                       |                                                                                                                                                                                                                                                       |
| Event log                                                          | - Authentication
                                                                   | - Provider Name
- Data fields
- Message
                                                                                                                                                                                   |
