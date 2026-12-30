# Design best practices

Path: Cortex XSIAM Developer Guide > Cortex XSIAM Development Guide > Getting Started > Design > Design best practices
Source: https://cortex-docs.paloaltonetworks.com/cortex-xsiam-developer-guide/cortex-xsiam-development-guide/readme/design/design-best-practices
Products: cortex-xsiam
Summary: Cortex XSIAM best practices for designing integrations.
Use these design best practices when building an integration.

### Integration categories

Assign your integration to one of these categories:

* Import events as cases
* Threat intel feeds
* Analysis & SIEM
* Authentication
* Data enrichment and threat intelligence
* Database
* Endpoint
* Forensics & malware analysis
* Messaging
* Utilities
* Vulnerability management

Review [common use cases](use-case-design-for-cortex-xsiam.md) to help categorize your integration.

### Data clarity

Return clear, readable data to analysts. Convert epoch timestamps and decrypt data when necessary. When you return IDs, also return the original asset name, category type, or group name.

Write clear parameter and command descriptions. Users must understand each command and its argument or parameter defaults, maximums, and minimums. Use product terminology where possible. Use the product UI as the baseline for human-readable output.

### DBotScore

When mapping a score to DBotScore, align with the integrated product's scoring thresholds and categories. Find these values in the product documentation or tenant. DBotScore reputation uses these scores:

* `0` – Unknown
* `1` – Good
* `2` – Suspicious
* `3` – Bad

Provide a threshold argument to override the default mapping and implement alternative scoring logic. Document the score thresholds and DBotScore mapping in the integration documentation.

Set [generic reputation commands](../../integrations-and-scripts/developing/generic-commands.md) that report entity reputation, such as `!url`, `!ip`, and `!file`.

### Global context

Global context outputs let analysts receive information from multiple integrated products when they run commands and playbooks. You can also use global context outputs for DBot scoring and global indicators.

### Commands

Follow these best practices for commands.

* Use the `PRODUCTNAME-OBJECTNAME-ACTION` naming convention. This structure helps analysts find the right object in the UI.
* Use lowercase snake case for command arguments, such as `argument_name`.
* Add a polling playbook when a command takes more than a few seconds to run, such as a vulnerability scan, complex query, or sandbox file detonation. Include a `status` command with every polling playbook.
* When a command supports time-based filtering, use start and end time parameters when the UI supports them. Also provide a time frame parameter that accepts values such as “4 days ago” or “5 minutes ago”.

### Backward compatibility

Cortex XSIAM components, such as playbooks, can rely on previous inputs. To maintain backward compatibility, keep the existing context, add paths as needed, and update outputs. If a command requires major changes, deprecate it and create a new command.

### Limitations

* Keep the logo under 10 kB. Use the company logo, not the product logo.
* Limit the context size when results contain more than 50 entries.
