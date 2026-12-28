---
tags:
  - cortex-xsiam
  - cortex-xdr
  - cortex-cloud
  - cortex-cloud-runtime
  - cortex-cloud-posture
  - cortex-agentix
---

# Indicators commands

* [addIOCRule](#addiocrule)
* [disableIOCs](#disableiocs)
* [enableIOCs](#enableiocs)
* [pushIOCs](#pushiocs)
* [getIOCRules](#getiocrules)
* [getIOCBIOCSuppressionRules](#getiocbiocsuppressionrules)

### addIOCRule

***

Adds an IOC rule. When ioc\_object is provided, other arguments are ignored. For multiple vendors, use ioc\_object in JSON format. Adding a rule with the same IOC but different parameters updates the existing rule.

**Required licenses**

This command is available with any Cortex XSIAM, Cortex XDR, and Cortex Cloud licenses.

<details>

<summary>Arguments</summary>

| Argument Name       | Description                                                                                                                        | Required |
| ------------------- | ---------------------------------------------------------------------------------------------------------------------------------- | -------- |
| indicator           | The indicator value to ingest (e.g., IP address, domain, hash). Required when ioc\_object is not provided.                         | Optional |
| type                | The indicator type. Required when ioc\_object is not provided. Possible values are: HASH, IP, PATH, DOMAIN\_NAME, FILENAME.        | Optional |
| severity            | The indicator severity. Required when ioc\_object is not provided. Possible values are: INFO, LOW, MEDIUM, HIGH, CRITICAL.         | Optional |
| expiration\_date    | Expiration as epoch milliseconds, relative time (e.g., '7 days'), or 'Never'. If omitted, uses the default for the indicator type. | Optional |
| comment             | A comment to associate with the indicator.                                                                                         | Optional |
| reputation          | The indicator reputation. Possible values are: GOOD, BAD, SUSPICIOUS, UNKNOWN.                                                     | Optional |
| reliability         | The indicator reliability rating (A is most reliable, F is least). Possible values are: A, B, C, D, E, F.                          | Optional |
| class               | The indicator classification (e.g., 'Malware').                                                                                    | Optional |
| vendor\_name        | The name of the vendor reporting this indicator.                                                                                   | Optional |
| vendor\_reputation  | The vendor's reputation. Required when vendor\_name is provided. Possible values are: GOOD, BAD, SUSPICIOUS, UNKNOWN.              | Optional |
| vendor\_reliability | The vendor's reliability rating (A-F). Required when vendor\_reputation is provided. Possible values are: A, B, C, D, E, F.        | Optional |
| input\_format       | The format for sending the IOC data to the API. Possible values are: CSV, JSON. Default is JSON.                                   | Optional |
| ioc\_object         | A pre-built IOC object in JSON or CSV format. When provided, all other arguments are ignored.                                      | Optional |

</details>

<details>

<summary>Outputs</summary>

**Core.Indicator.indicator** _string_

String that identifies the indicator that was ingested into XSIAM.

**Core.Indicator.type** _string_

Keyword identifying the type of indicator.

**Core.Indicator.severity** _string_

Keyword identifying the indicator's severity.

**Core.Indicator.expiration\_date** _unknown_

Integer representing the indicator's expiration timestamp.

**Core.Indicator.comment** _string_

Comment string.

**Core.Indicator.reputation** _string_

Keyword representing the indicator's reputation.

**Core.Indicator.reliability** _string_

Keyword representing the indicator's reliability rating.

**Core.Indicator.class** _string_

String representing the indicator class.

**Core.Indicator.vendors** _unknown_

List representing the vendors who reported this indicator.

</details>

### disableIOCs

***

Disables IOC indicators in the Cortex XDR. Only supports indicators that were previously pushed using the `pushIOCs` command.

**Required licenses**

This command is available with any Cortex XSIAM, Cortex XDR, and Cortex Cloud licenses.

<details>

<summary>Arguments</summary>

| Argument Name | Description                                      | Required |
| ------------- | ------------------------------------------------ | -------- |
| indicators    | A comma-separated list of indicators to disable. | Required |

</details>

There are no outputs for this command.

### enableIOCs

***

Enables IOC indicators in the Cortex XDR. Only supports indicators that were previously pushed using the `pushIOCs` command.

**Required licenses**

This command is available with any Cortex XSIAM, Cortex XDR, and Cortex Cloud licenses.

<details>

<summary>Arguments</summary>

| Argument Name | Description                                     | Required |
| ------------- | ----------------------------------------------- | -------- |
| indicators    | A comma-separated list of indicators to enable. | Required |

</details>

There are no outputs for this command.

### pushIOCs

***

Pushes indicators from Threat Management to Detection IOC Rules. Supported indicator types: hash, IP, domain, and file name.

**Required licenses**

This command is available with any Cortex XSIAM, Cortex XDR, and Cortex Cloud licenses.

<details>

<summary>Arguments</summary>

| Argument Name | Description                                                                                                               | Required |
| ------------- | ------------------------------------------------------------------------------------------------------------------------- | -------- |
| indicators    | A comma-separated list of indicators to push. Leave empty to push all recently modified IOCs.                             | Optional |
| severity      | Severity level for pushed IOCs. Possible values are: info, low, medium, high, critical, unknown. Default is low.          | Optional |
| query         | Query to filter IOCs when no indicator is specified. Default is reputation:Bad and (type:File or type:Domain or type:IP). | Optional |

</details>

There are no outputs for this command.

### getIOCRules

***

Returns a list of IOC rules, with optional filtering based on the provided filter criteria.

**Required licenses**

This command is available with any Cortex XSIAM, Cortex XDR, and Cortex Cloud licenses.

<details>

<summary>Arguments</summary>

| Argument Name  | Description                                                                                                             | Required |
| -------------- | ----------------------------------------------------------------------------------------------------------------------- | -------- |
| indicator      | Filters results by the indicator value. Supports partial matching.                                                      | Optional |
| type           | Filters results by the indicator type. Possible values are: Domain Name, Email Address, File Name, Hash, IP, Path, URL. | Optional |
| severity       | Filters results by the severity level. Possible values are: info, low, medium, high, critical, unknown.                 | Optional |
| filter\_object | A JSON-encoded string representing a raw filter object. Overrides all other filter arguments when provided.             | Optional |
| limit          | The maximum number of results to return. Ignored when `page` or `page_size` is provided. Default is 50.                 | Optional |
| page\_size     | The number of results per page. When provided, manual pagination is used and `limit` is ignored.                        | Optional |
| page           | The page number to return (0-based). When provided, manual pagination is used and `limit` is ignored.                   | Optional |

</details>

<details>

<summary>Outputs</summary>

**Core.IOC.rule\_id** _number_

The unique identifier of the IOC rule.

**Core.IOC.indicator** _string_

The indicator value of the IOC rule.

**Core.IOC.type** _string_

The type of indicator.

**Core.IOC.severity** _string_

The severity of the indicator.

**Core.IOC.status** _string_

The status of the IOC rule.

**Core.IOC.comment** _string_

The comment associated with the IOC rule.

**Core.IOC.reputation** _string_

The reputation of the indicator.

**Core.IOC.reliability** _string_

The reliability rating of the indicator.

**Core.IOC.source** _string_

The source that created the IOC rule.

**Core.IOC.insert\_time** _number_

The timestamp when the rule was inserted.

**Core.IOC.modify\_time** _number_

The timestamp when the rule was last modified.

**Core.IOC.expiration\_time** _number_

The expiration timestamp of the rule.

**Core.IOC.number\_of\_hits** _number_

The number of times the rule has been triggered.

**Core.IOC.klass** _unknown_

The class of the IOC rule.

**Core.IOC.vendors** _unknown_

The vendors associated with the IOC rule.

**Core.IOC.is\_default\_ttl** _boolean_

Whether the rule uses the default TTL.

**Core.IOC.rule\_ttl** _number_

The time-to-live value of the IOC rule.

**Core.IOC.marked\_deleted** _number_

Whether the rule is marked for deletion.

**Core.IOC.bs\_status** _string_

The backend sync status of the IOC rule.

**Core.IOC.bs\_ts** _number_

The backend sync timestamp of the IOC rule.

**Core.IOC.bs\_retries** _number_

The number of backend sync retries.

**Core.IOC.indicator\_last\_modified\_ts** _number_

The timestamp when the indicator was last modified.

</details>

### getIOCBIOCSuppressionRules

***

Returns a list of IOC/BIOC suppression rules, with optional filtering based on the provided filter criteria.

**Required licenses**

This command is available with any Cortex XSIAM, Cortex XDR, and Cortex Cloud licenses.

<details>

<summary>Arguments</summary>

| Argument Name  | Description                                                                                                 | Required |
| -------------- | ----------------------------------------------------------------------------------------------------------- | -------- |
| filter\_object | A JSON-encoded string representing a raw filter object. Overrides all other filter arguments when provided. | Optional |
| limit          | The maximum number of results to return. Ignored when 'page' or 'page\_size' is provided. Default is 50.    | Optional |
| page\_size     | The number of results per page. When provided, manual pagination is used and 'limit' is ignored.            | Optional |
| page           | The page number to return (0-based). When provided, manual pagination is used and 'limit' is ignored.       | Optional |

</details>

<details>

<summary>Outputs</summary>

**Core.SuppressionRule.exception\_id** _number_

The unique identifier of the suppression rule.

**Core.SuppressionRule.rule\_name** _string_

The name of the suppression rule.

**Core.SuppressionRule.comment** _string_

The comment associated with the suppression rule.

**Core.SuppressionRule.created\_by** _string_

The user who created the suppression rule.

**Core.SuppressionRule.enabled** _boolean_

Whether the suppression rule is enabled.

**Core.SuppressionRule.is\_wildcard** _boolean_

Whether the suppression rule is a wildcard exception.

**Core.SuppressionRule.is\_ioc\_wildcard** _boolean_

Whether the suppression rule is an IOC wildcard exception.

**Core.SuppressionRule.is\_xti\_wildcard** _boolean_

Whether the suppression rule is an XTI wildcard exception.

**Core.SuppressionRule.raw\_indicator** _string_

The raw JSON indicator string of the suppression rule.

**Core.SuppressionRule.indicator\_text** _unknown_

The human-readable indicator text tokens of the suppression rule.

**Core.SuppressionRule.entity\_details** _unknown_

The entity details associated with the suppression rule.

**Core.SuppressionRule.insert\_time** _number_

The timestamp when the rule was created.

**Core.SuppressionRule.modify\_time** _number_

The timestamp when the rule was last modified.

</details>
