---
description: >-
  Use Cortex XSIAM Host Inventory to review endpoint hardware, software,
  services, and security details.
tags:
  - cortex-xsiam
---

# Host Inventory

Cortex XSIAM Host Inventory, also called Host Insights, provides endpoint asset inventory and operational visibility. Review hardware, software, services, and autoruns across endpoints to identify IT and security issues, such as suspicious services or new autoruns.

### Host Inventory data collection

The Cortex XDR agent scans the endpoint every 24 hours for any updates and displays the data found over the last 30 days. Alternatively, you can rescan the endpoint to retrieve the most updated data. It can take Cortex XSIAM up to 6 hours to collect initial data from all endpoints in your network.

### Host Inventory prerequisites

The following requirements apply when enabling Host Inventory:

| Requirement           | Description                                                                                                                                                                              |
| --------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Supported Platforms   | Windows, Mac, and Linux.                                                                                                                                                                 |
| Setup and Permissions | Ensure [Host Inventory Data Collection](../set-up-endpoint-protection/set-up-endpoint-profiles-and-exception-rules/set-up-agent-settings-profiles) is enabled for your Cortex XDR agent. |

### Host Inventory entities

Cortex XSIAM Host Inventory includes the following endpoint entities by operating system:

| Entity             | Windows | Mac | Linux |
| ------------------ | ------- | --- | ----- |
| Accessibility      | –       | ✓   | –     |
| Applications       | ✓       | ✓   | ✓     |
| Autoruns           | ✓       | ✓   | ✓     |
| Daemons            | –       | ✓   | ✓     |
| Disks              | ✓       | ✓   | ✓     |
| Drivers            | ✓       | –   | ✓     |
| Extensions         | –       | ✓   | –     |
| Groups             | ✓       | ✓   | ✓     |
| Mounts             | –       | ✓   | ✓     |
| Services           | ✓       | –   | –     |
| Shares             | ✓       | ✓   | ✓     |
| System Information | ✓       | ✓   | ✓     |
| Users              | ✓       | ✓   | –     |
| Users to Groups    | ✓       | ✓   | ✓     |

For each entity, Cortex XSIAM lists all the details about the entity, and the details about the endpoint it applies to. For example, the default Services view lists a separate row for every service on every endpoint:

Alternatively, to better understand the overall presence of each entity on the total number of endpoints, you can switch to an aggregated view (click [![aggregate-icon.png](data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABYAAAAVCAYAAABCIB6VAAAACXBIWXMAAA7EAAAOxAGVKw4bAAAAB3RJTUUH5AgTCQcBBErdWgAAAAd0RVh0QXV0aG9yAKmuzEgAAAAMdEVYdERlc2NyaXB0aW9uABMJISMAAAAKdEVYdENvcHlyaWdodACsD8w6AAAADnRFWHRDcmVhdGlvbiB0aW1lADX3DwkAAAAJdEVYdFNvZnR3YXJlAF1w/zoAAAALdEVYdERpc2NsYWltZXIAt8C0jwAAAAh0RVh0V2FybmluZwDAG+aHAAAAB3RFWHRTb3VyY2UA9f+D6wAAAAh0RVh0Q29tbWVudAD2zJa/AAAABnRFWHRUaXRsZQCo7tInAAAA/klEQVQ4je3UMUvDQBjG8f8lhpoQ1FiK7SAUBx1cFDc/d1e/QQdBcRCqSGlV1LQJ5PTSu5yD4CLaq6YI4rPey4/juZcT1lrLEuItA/2HvwdLpeuHr+5zTs5GXI4zZ1jMW7fT6ydupxJtKgLfo51EHHSbc+EvbyyVJnsuOew28YTgeG8LqbRbLdYhuSxtr3/jMvoep46VNvieQM2Myzjg+HjTQhE2VpgUql54nEo6ScQolfXAlbWcD1M24wa7nXWMqRjc5U7wp+vWHzyQyZL2RsT+dgK8dX0xnJDLkjgMONppLQ4/5i/EYcBq4H84K5RGqhmttXBx+Kf5/U/o78OvBhLAkK/LDoAAAAAASUVORK5CYII=)](https://docs-cortex.paloaltonetworks.com/viewer/attachment/GD6sG6FlxDWxAn13_eZuUQ/TjEGU11aaCZ~ijV80JrVYQ-GD6sG6FlxDWxAn13_eZuUQ)) and group the data by the main entity. You can also sort and filter according to the number of affected endpoints. For example, in the Services aggregated view, you can sort by the number of affected endpoints to identify the least commonly deployed service in your network. To get a closer view of all endpoints, right-click and select View affected endpoints.

### View Host Inventory

To view the Host inventory, go to Inventory → Endpoints → Host Inventory. You can export the tables and respective asset views to a tab-separated values (TSV) file.

If you have Cloud Posture Security, Cloud Runtime Security, or Cortex XSIAM Premium licenses, go to Inventory → Host Insights → Host Inventory.

| Data               | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Accessibility      | Details about installed applications that require and were allowed special permissions to enable a camera, microphone, accessibility features, full disk access, or screen captures.                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| Applications       | <p>Details about all applications installed on your endpoints.</p><p>For each application, Cortex XSIAM lists the existing CVEs and the vulnerability severity score that reflects the highest NIST vulnerability score detected for the application.</p><p>To further examine these vulnerabilities, see <a href="../../../../detect-investigate-and-respond-to-threats/asset-management/vulnerability-assessment">Application Analysis</a>.</p>                                                                                                                                                                               |
| Autoruns           | <p>Details about executables that start automatically when the user logs in or boots the endpoint.</p><p>Cortex XSIAM displays information about autoruns that are configured in the endpoint Registry, startup folders, scheduled tasks, services, drivers, daemons, extensions, Crond tasks, login items, login, and logout hooks.</p><p>For each autorun, Cortex XSIAM lists the autorun type and configuration, such as startup method, CMD, user details, and image path.</p>                                                                                                                                              |
| Daemons            | <p>Details about all daemons that exist on the endpoint.</p><p>For each daemon, Cortex XSIAM lists the following details.</p><ul><li>Information about the daemon, such as the name, type, and path</li><li>Daemon state, indicating whether it is loaded, running, or not running</li></ul>                                                                                                                                                                                                                                                                                                                                    |
| Disks              | <p>Details about the disk volumes that exist on an endpoint.</p><p>For each disk that exists on an endpoint, Cortex XSIAM lists details such as the drive type, name, file system, free space, and total size.</p>                                                                                                                                                                                                                                                                                                                                                                                                              |
| Drivers            | <p>Details about all the drivers installed on an endpoint.</p><p>For each driver, Cortex XSIAM lists all the following details:</p><ul><li>Information about the driver, such as the driver name, type, and path.</li><li><p>Listing details about the driver runtime configuration:</p><ul><li>Driver type</li><li>Whether the driver is currently running, in which mode, and the runtime state</li></ul></li></ul>                                                                                                                                                                                                           |
| Extensions         | <p>Details about the system and kernel extensions currently running on your Mac endpoints.</p><p>For each extension, Cortex XSIAM lists the following details:</p><ul><li>Extension type, name, path, and version</li><li>Extension state, indicating whether it is running, requires enabling, or unloaded</li></ul>                                                                                                                                                                                                                                                                                                           |
| Groups             | <p>Details about all user groups defined on an endpoint.</p><p>For each group, Cortex XSIAM lists identifying details, such as name, SID/GID name, and type.</p>                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| Mounts             | <p>Details about all the drives, volumes, and disks that were mounted on endpoints.</p><p>For each mount, Cortex XSIAM lists the mount point directory, file system type, mount spec, and GUID.</p>                                                                                                                                                                                                                                                                                                                                                                                                                             |
| Services           | <p>Details about all the services running on an endpoint.</p><p>For each service, Cortex XSIAM lists all the following details:</p><ul><li>Information about the service, such as the service name, type, and path</li><li><p>Listing details about the service runtime configuration and status:</p><ul><li>Whether the service is currently running and what is the runtime state</li><li>Whether you can stop, pause, or delay the service start time</li><li>Whether the service requires interaction with the endpoint desktop</li><li>The name of the user who started the service and the start mode</li></ul></li></ul> |
| Shares             | <p>Details about network shared folders defined on an endpoint.</p><p>For each folder, Cortex XSIAM lists all the following details:</p><ul><li>Shared network folder type: Disk Drive, Print Queue, Device, IPC, Disk Drive Admin, Print Queue Admin, Device Admin, IPC Admin</li><li>Identifying details such as folder name, description, and path</li><li>Whether the folder is limited to a maximum number of shares, and the maximum number of allowed shares</li></ul>                                                                                                                                                   |
| System Information | <p>General system information about an endpoint.</p><p>For each endpoint, Cortex XSIAM lists all the following details:</p><ul><li>Information about the endpoint hardware, such as manufacturer, model, physical memory, processor architecture, and CPU</li><li>The operating system name and release running on the endpoint</li></ul>                                                                                                                                                                                                                                                                                       |
| Users              | <p>List of users whose credentials are stored on the endpoint.</p><p>For each user, Cortex XSIAM lists all the following details.</p><ul><li>Identifying details about the user, such as name and SID/UID</li><li>Details about the account, such as whether the account is active and the account type</li><li>Information about the password set for this user account, such as whether it is required to login, has an expiration date or can be changed</li></ul>                                                                                                                                                           |
| Users to Groups    | <p>A list mapping all the users, local and in your domain, to the existing user groups on an endpoint.</p><ul><li>Cortex XSIAM includes only the first 10,000 results per endpoint.</li><li>Cortex XSIAM lists only users that belong to each group directly, and does not include users who belong to a group within the main group.</li><li>If a local users group includes a domain user (whose credentials are stored on the Domain Controller server and not on the endpoint), Cortex XSIAM includes this user in the user-to-group mapping, but does not include it in the user's insights view.</li></ul>                |

<br>
