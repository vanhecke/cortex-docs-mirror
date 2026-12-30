# Host Inventory

Path: Cortex XSIAM Documentation > Protect your endpoints > Endpoint security > Install and manage endpoints > Harden endpoint security > Host Inventory
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam/protect-your-endpoints/endpoint-security/install-and-manage-endpoints/harden-endpoint-security/host-inventory
Products: cortex-xsiam
Summary: Use Cortex XSIAM Host Inventory to review endpoint hardware, software, services, and security details.
Cortex XSIAM Host Inventory, also called Host Insights, provides endpoint asset inventory and operational visibility. Review hardware, software, services, and autoruns across endpoints to identify IT and security issues, such as suspicious services or new autoruns.

### Host Inventory data collection

The Cortex XDR agent scans the endpoint every 24 hours for any updates and displays the data found over the last 30 days. Alternatively, you can rescan the endpoint to retrieve the most updated data. It can take Cortex XSIAM up to 6 hours to collect initial data from all endpoints in your network.

### Host Inventory prerequisites

The following requirements apply when enabling Host Inventory:

| Requirement | Description |
| --- | --- |
| Supported Platforms | Windows, Mac, and Linux. |
| Setup and Permissions | Ensure [Host Inventory Data Collection](../set-up-endpoint-protection/set-up-endpoint-profiles-and-exception-rules/set-up-agent-settings-profiles.md) is enabled for your Cortex XDR agent. |

### Host Inventory entities

Cortex XSIAM Host Inventory includes the following endpoint entities by operating system:

| Entity | Windows | Mac | Linux |
| --- | --- | --- | --- |
| Accessibility | – | ✓ | – |
| Applications | ✓ | ✓ | ✓ |
| Autoruns | ✓ | ✓ | ✓ |
| Daemons | – | ✓ | ✓ |
| Disks | ✓ | ✓ | ✓ |
| Drivers | ✓ | – | ✓ |
| Extensions | – | ✓ | – |
| Groups | ✓ | ✓ | ✓ |
| Mounts | – | ✓ | ✓ |
| Services | ✓ | – | – |
| Shares | ✓ | ✓ | ✓ |
| System Information | ✓ | ✓ | ✓ |
| Users | ✓ | ✓ | – |
| Users to Groups | ✓ | ✓ | ✓ |

For each entity, Cortex XSIAM lists all the details about the entity, and the details about the endpoint it applies to. For example, the default Services view lists a separate row for every service on every endpoint:

Alternatively, to better understand the overall presence of each entity on the total number of endpoints, you can switch to an aggregated view (click [[image: aggregate-icon.png]](https://docs-cortex.paloaltonetworks.com/viewer/attachment/GD6sG6FlxDWxAn13_eZuUQ/TjEGU11aaCZ~ijV80JrVYQ-GD6sG6FlxDWxAn13_eZuUQ)) and group the data by the main entity. You can also sort and filter according to the number of affected endpoints. For example, in the Services aggregated view, you can sort by the number of affected endpoints to identify the least commonly deployed service in your network. To get a closer view of all endpoints, right-click and select View affected endpoints.

### View Host Inventory

To view the Host inventory, go to Inventory → Endpoints → Host Inventory. You can export the tables and respective asset views to a tab-separated values (TSV) file.

If you have Cloud Posture Security, Cloud Runtime Security, or Cortex XSIAM Premium licenses, go to Inventory → Host Insights → Host Inventory.

- Accessibility: Details about installed applications that require and were allowed special permissions to enable a camera, microphone, accessibility features, full disk access, or screen captures.
- Applications: Details about all applications installed on your endpoints.
For each application, Cortex XSIAM lists the existing CVEs and the vulnerability severity score that reflects the highest NIST vulnerability score detected for the application.
To further examine these vulnerabilities, see [Application Analysis](../../../../detect-investigate-and-respond-to-threats/asset-management/vulnerability-assessment.md).
- Autoruns: Details about executables that start automatically when the user logs in or boots the endpoint.
Cortex XSIAM displays information about autoruns that are configured in the endpoint Registry, startup folders, scheduled tasks, services, drivers, daemons, extensions, Crond tasks, login items, login, and logout hooks.
For each autorun, Cortex XSIAM lists the autorun type and configuration, such as startup method, CMD, user details, and image path.
- Daemons: Information about the daemon, such as the name, type, and path
- Daemons: Daemon state, indicating whether it is loaded, running, or not running
- Disks: Details about the disk volumes that exist on an endpoint.
For each disk that exists on an endpoint, Cortex XSIAM lists details such as the drive type, name, file system, free space, and total size.
- Drivers: Information about the driver, such as the driver name, type, and path.
- Drivers: Listing details about the driver runtime configuration:
- Driver type
- Whether the driver is currently running, in which mode, and the runtime state
- Drivers: Driver type
- Drivers: Whether the driver is currently running, in which mode, and the runtime state
- Extensions: Extension type, name, path, and version
- Extensions: Extension state, indicating whether it is running, requires enabling, or unloaded
- Groups: Details about all user groups defined on an endpoint.
For each group, Cortex XSIAM lists identifying details, such as name, SID/GID name, and type.
- Mounts: Details about all the drives, volumes, and disks that were mounted on endpoints.
For each mount, Cortex XSIAM lists the mount point directory, file system type, mount spec, and GUID.
- Services: Information about the service, such as the service name, type, and path
- Services: Listing details about the service runtime configuration and status:
- Whether the service is currently running and what is the runtime state
- Whether you can stop, pause, or delay the service start time
- Whether the service requires interaction with the endpoint desktop
- The name of the user who started the service and the start mode
- Services: Whether the service is currently running and what is the runtime state
- Services: Whether you can stop, pause, or delay the service start time
- Services: Whether the service requires interaction with the endpoint desktop
- Services: The name of the user who started the service and the start mode
- Shares: Shared network folder type: Disk Drive, Print Queue, Device, IPC, Disk Drive Admin, Print Queue Admin, Device Admin, IPC Admin
- Shares: Identifying details such as folder name, description, and path
- Shares: Whether the folder is limited to a maximum number of shares, and the maximum number of allowed shares
- System Information: Information about the endpoint hardware, such as manufacturer, model, physical memory, processor architecture, and CPU
- System Information: The operating system name and release running on the endpoint
- Users: Identifying details about the user, such as name and SID/UID
- Users: Details about the account, such as whether the account is active and the account type
- Users: Information about the password set for this user account, such as whether it is required to login, has an expiration date or can be changed
- Users to Groups: Cortex XSIAM includes only the first 10,000 results per endpoint.
- Users to Groups: Cortex XSIAM lists only users that belong to each group directly, and does not include users who belong to a group within the main group.
- Users to Groups: If a local users group includes a domain user (whose credentials are stored on the Domain Controller server and not on the endpoint), Cortex XSIAM includes this user in the user-to-group mapping, but does not include it in the user's insights view.
