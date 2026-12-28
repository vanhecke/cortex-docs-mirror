---
tags:
  - cortex-xsiam
  - cortex-xdr
  - cortex-cloud
  - cortex-cloud-runtime
  - cortex-cloud-posture
  - cortex-agentix
---

# Triage commands

* [getTriagePresets](#gettriagepresets)
* [triageEndpoints](#triageendpoints)

### getTriagePresets

***

Gets a list of available triage presets (collector configurations) for endpoint forensics. Use a preset's collector UUID with triageEndpoints to start a triage.

**Required licenses**

This command is available with any Cortex XSIAM, Cortex XDR, and Cortex Cloud licenses with the Forensics add-on.

There are no input arguments for this command.

<details>

<summary>Outputs</summary>

**Core.EndpointTriagePreset.uuid** _string_

The unique identifier of the triage preset.

**Core.EndpointTriagePreset.name** _string_

The name of the triage preset.

**Core.EndpointTriagePreset.os** _string_

The operating system the triage preset applies to.

**Core.EndpointTriagePreset.description** _string_

A description of the triage preset.

**Core.EndpointTriagePreset.created\_by** _string_

The user who created the triage preset.

**Core.EndpointTriagePreset.type** _string_

The type of the triage preset.

</details>

### triageEndpoints

***

Initiates a forensics triage on the specified endpoints. Note the following requirements: up to 10 triage actions may run concurrently; all specified agents must have the Forensics License enabled; all specified agents must run the same OS (either Windows or macOS, not a mix); and the specified triage configuration must be of type Online (Online = True).

**Required licenses**

This command is available with any Cortex XSIAM, Cortex XDR, and Cortex Cloud licenses with the Forensics add-on.

<details>

<summary>Arguments</summary>

| Argument Name   | Description                                                                                                                   | Required |
| --------------- | ----------------------------------------------------------------------------------------------------------------------------- | -------- |
| endpoint\_ids   | A comma-separated list of endpoint IDs to initiate triage on. Use the getEndpoints command to get the available endpoint IDs. | Required |
| collector\_uuid | The collector UUID (preset) to use for the triage. Use the getTriagePresets command to get the available collector UUIDs.     | Optional |

</details>

<details>

<summary>Outputs</summary>

**Core.EndpointTriage.TRIAGE\_ID** _string_

The unique identifier assigned to the created triage action.

**Core.EndpointTriage.SUCCESSFUL\_ENDPOINT\_IDS** _string_

A list of endpoint IDs where the triage action was successfully initiated.

**Core.EndpointTriage.UNSUCCESSFUL\_ENDPOINT\_IDS** _string_

A list of endpoint IDs where the triage action failed to initiate.

</details>
