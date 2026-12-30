# Endpoint data collection

Path: Cortex XSIAM Documentation > Onboard Cortex XSIAM > Deployment steps > Install Cortex XDR agents > Endpoint data collection
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/onboard-cortex-xsiam/deployment-steps/install-cortex-xdr-agents/endpoint-data-collection
Products: cortex-xsiam, agent-management, admin
Summary: Review endpoint metadata, EDR events, Windows event logs, and performance metrics collected by Cortex XDR agents for Cortex XSIAM.
Part: 4 of 4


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
For specific files only and only if the file was written.
                                                                      |
| Files     | - Copy
- Move (rename)
                                                       | - Full paths of both the original and the modified files
                                                                                                                              |
| Files     | - Change owner (chown)
- Change mode (chmod)
                                 | - Full path of the file
- Newly set owner/attributes
                                                                                                                            |
| Network   | - Listen
- Accept
- Connect
- Connect failure
- Disconnect
 | - Source IP address and port for explicit binds
- Destination IP address and port
- Failed TCP connections
- Protocol (TCP/UDP)
                                     |
| Process   | - Start
                                                                            | - PID of the child process
- PID of the parent process
- Full image path of the process
- Command line of the process
- Hash of the image (SHA256 &amp; MD5)
 |
| Process   | - Stop
                                                                             | - PID of the stopped process
                                                                                                                                                          |
| Event log | - Authentication
                                                                   | - Provider Name
- Data fields
- Message
                                                                                                                                   |

**IT performance metrics**

- Time: Generated time
- Timestamp
                                                                                                               |
| Agent information        | - Agent ID
- Agent hostname
- Agent OS type
- Agent host boot time
- Agent session start time
- Agent request time
 |
| Event information        | - Event ID
- Event type
- Event subtype
- Event version
- Event timestamp
                                                |
| Actor information        | Actor process instance ID                                                                                                                                        |
| OS actor information     | - OS actor process instance ID
- OS actor process OS PID
- OS actor process OS name
                                                  |
| Sample information       | - Sample start
- Sample end
                                                                                                                |
| CPU usage information    | - CPU max
- CPU average
- CPU 90th percentile
                                                                                        |
| Memory usage information | - Memory max
- Memory average
- Memory 90th percentile
                                                                               |
| Vendor                   | Vendor name                                                                                                                                                      |
| Product                  | Product name                                                                                                                                                     |
| ZIP                      | ZIP ID                                                                                                                                                           |
| Server information       | Server request time                                                                                                                                              |
