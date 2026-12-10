---
description: Cortex XSIAM integration and script metadata YAML file reference.
tags:
  - cortex-xsiam
---

# Integration metadata YAML file

The YAML Ain't Markup Language (YAML) file contains your integration metadata as key-value pairs. When you submit content for public release, the YAML file must meet structural requirements. Scripts use a similar metadata YAML file.

### Cortex XSIAM integration YAML common fields

The `commonfields` section contains the information Cortex XSIAM uses to identify an integration.

```yaml
commonfields:
  id: New Integration
  version: -1
```

This section contains these fields:

| Name    | Description                                      |
| ------- | ------------------------------------------------ |
| id      | Unique identifier for the integration.           |
| version | Set to `-1` to prevent integration modification. |

### Basic integration metadata

This section defines integration metadata.

```yaml
name: MaxMind GeoIP2
display: MaxMind GeoIP2
category: Data Enrichment & Threat Intelligence
image: data:image/png;base64,**Base64 of Image Here**
description: Enriches IP addresses
detaileddescription: 'The MaxMind GeoIP2 integration allows you to query the MaxMind
  API service and retrieve a JSON of all details. '
```

It includes these parameters:

| Name                | Description                                                                                                                                   |
| ------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| sectionOrder        | Organizes related connection and collection parameters into sections on the integration settings page. Apply it to each applicable parameter. |
| name                | Integration name. This can differ from the display name.                                                                                      |
| display             | Integration display name.                                                                                                                     |
| category            | Applicable content pack category. See [all available values](https://github.com/demisto/content/blob/master/Config/approved_categories.json). |
| image               | Integration icon. The image must use Base64 encoding.                                                                                         |
| description         | Brief description of the integration.                                                                                                         |
| detaileddescription | Detailed description of the integration.                                                                                                      |

### Integration settings configuration

The `configuration` section defines the settings required for the integration to run.

```yaml
configuration:
- display: API Key
  name: apikey
  defaultvalue: ""
  type: 0
  required: true
- display: Use system proxy
  name: proxy
  defaultvalue: ""
  type: 8
  required: false
```

It includes these parameters:

| Name           | Description                                                                                                                                                                                                                                                                                                                                                                                                                             |
| -------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| display        | Display name for the setting field.                                                                                                                                                                                                                                                                                                                                                                                                     |
| name           | Setting field name used by the integration.                                                                                                                                                                                                                                                                                                                                                                                             |
| defaultvalue   | Default field value.                                                                                                                                                                                                                                                                                                                                                                                                                    |
| type           | <p>An Integer representing the field type.</p><p>Possible values</p><ul><li>0 - Short text field</li><li>4 - Encrypted text field</li><li>8 - Boolean checkbox</li><li>9 - Authentication text - allows switching to credentials</li><li>12 - Long text block</li><li>13 - special use - automatically added - Incident type single select dropdown</li><li>15 - Single select dropdown</li><li>16 - Multiple select dropdown</li></ul> |
| required       | Indicates whether the parameter is required.                                                                                                                                                                                                                                                                                                                                                                                            |
| additionalinfo | Additional field information shown when users select the question mark in the settings panel.                                                                                                                                                                                                                                                                                                                                           |
| fromlicense    | Uses credentials from the Cortex XSIAM license. Relevant for type `9` authentication text fields.                                                                                                                                                                                                                                                                                                                                       |
| advanced       | Indicates whether to show the setting under advanced settings. Valid values are `true` and `false`.                                                                                                                                                                                                                                                                                                                                     |
| section        | Configuration section. Valid values are `Collect` and `Connect`.                                                                                                                                                                                                                                                                                                                                                                        |

#### Hide integration settings parameters

To hide an integration parameter from the UI in all Marketplaces, set the optional `hidden` field to `true`.

To hide a parameter in specific Marketplace versions, provide a list of version names:

* `xsoar` - Cortex XSOAR 6 and 8
* `xsoar_on_prem` - Cortex XSOAR 6
* `xsoar_saas` - Cortex XSOAR 8 Cloud and On-prem
* `marketplacev2` - Cortex XSIAM
* `xpanse` - Cortex Xpanse

#### Integration configuration sections

Use configuration sections to help users find parameters.

**Connect parameters**

Use for parameters required to connect to the product:

* Name
* Server URL or URL address
* Classifier, issue type, or mapper
* Username
* Password
* API key
* Other mandatory parameters

**Advanced Connect parameters**

* Trust any certificate (not secure)
* Use system proxy settings
* Log level
* Run on single engine
* Any additional filters or non-mandatory parameters

**Collect parameters**

Use for parameters required to collect information from the product:

* Fetch events / Do not fetch radio buttons or Fetch/Do not fetch indicators
* First fetch timestamp
* Number of events to fetch per fetch
* Do not use by default
* Indicator reputation
* Source reliability
* Traffic light protocol color

**Advanced Collect parameters**

Use for additional collection parameters:

* Events fetch interval
* Indicator expiration method
* Feed fetch interval
* Bypass exclusion list
* Create relationships
* Any additional filters or non-mandatory parameters

**Optimize parameters**

Use for parameters that do not belong to the **Connect** or **Collect** sections, such as **Advanced Thresholds** and **Advanced Queries**.

#### Add configuration sections to an integration YAML file

To add sections to an integration:

1. Add `sectionOrder` to the YAML root. List the required sections. Supported section types are `Connect`, `Collect`, and `Optimize`.
2. Add `section` to each configuration parameter. Use one of the listed section types.
3. To show a parameter only in advanced settings, set `advanced` to `true`.

```yaml
category: Analytics & SIEM
sectionOrder:
- Connect
- Collect
commonfields:
  id: GitLab Event Collector
  version: -1
configuration:
- display: Server URL
  name: url
  required: true
  type: 0
  section: Connect
- displaypassword: API Key
  additionalinfo: The API Key to use for connection.
  name: api_key
  required: true
  hiddenusername: true
  type: 9
  section: Connect
- display: Groups IDs
  name: group_ids
  required: false
  type: 0
  section: Collect
- display: First fetch timestamp (<number> <time unit>, for example, 12 hours, 7 days, 3 months, 1 year)
  name: after
  required: true
  defaultvalue: 1 day
  type: 0
  section: Collect
- display: Trust any certificate (not secure)
  name: insecure
  required: false
  type: 8
  section: Connect
  advanced: true
- display: Use system proxy settings
  name: proxy
  type: 8
  required: false
  section: Connect
  advanced: true
```

#### Configuration sections example

In this example, advanced parameters remain hidden until users expand **Advanced Settings**.

![Integration settings with standard configuration parameters](https://4088726609-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FurXrv6qkJRLbdhMdvPIU%2Fuploads%2Fgit-blob-abad9b50ada5ee3c6673ad5765aa3fa5d515ef54%2F8f745106ad17dd9bfd0704fd787801a5d89161fe410b650bb2f8e5fe874e9c82.png?alt=media)

![Integration settings with the Advanced Settings section expanded](https://4088726609-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FurXrv6qkJRLbdhMdvPIU%2Fuploads%2Fgit-blob-d2e93d3ea5b3083ed67fbf4e3912f581df1e66da%2F36cb5cf5de12180ab9f8662658da0968a7086fc94e22abf3f4687e5e63195042.png?alt=media)

### Integration script configuration

The `script` section contains the integration code.

```yaml
script:
  script: |
    import requests
    import collections

    def explain_yaml():
        if user.understands is False:
            re_read_documentation()

  type: python
  subtype: python3
  dockerimage: demisto/python3:3.7.5.3066
```

It includes these parameters:

| Name        | Description                                                                                                                                                                                                                                                                                                                                                                                            |
| ----------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| type        | Programming language used by the integration. Cortex XSIAM currently supports Python.                                                                                                                                                                                                                                                                                                                  |
| subtype     | Required for Python. Use `python3`.                                                                                                                                                                                                                                                                                                                                                                    |
| dockerimage | <p>Specify a Docker image for Python. If you do not specify one, Cortex XSIAM uses a default Python 3 image.</p><p>You can also specify a publicly available image from the <a href="https://hub.docker.com/u/demisto">Demisto Docker Hub account</a>.</p><p>To create a custom image with required Python packages, see <a href="https://github.com/demisto/dockerfiles">demisto/dockerfiles</a>.</p> |

### Integration command configuration

The `command` section defines the command arguments and outputs.

```yaml
  commands:
  - name: command-name
    arguments:
    - name: command-argument
      required: true
      default: false
      isArray: false
      secret: true
      description: This is a description for the argument
    outputs:
    - contextPath: Example.Sample.Name
      description: The name of the sample
      type: string
    - contextPath: Example.Sample.ID
      description: The ID for the sample
      type: string
    description: Sample description for the command-name function
  runonce: false
```

It includes these parameters:

#### Command fields

| Name        | Description                                    | Standard           |
| ----------- | ---------------------------------------------- | ------------------ |
| name        | Command name.                                  | vendorname-command |
| description | Command description.                           |                    |
| runonce     | Indicates whether the command runs repeatedly. |                    |

#### Command argument fields

| Name        | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                               | Standard       |
| ----------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------- |
| name        | Argument name.                                                                                                                                                                                                                                                                                                                                                                                                                                                            | argument\_name |
| required    | Indicates whether the argument is required.                                                                                                                                                                                                                                                                                                                                                                                                                               |                |
| default     | <p>Boolean. If set to true, the user can pass a value for this argument without specifying the argument name. For example if an argument called <code>ip</code> is marked as default, running <code>!ip 1.1.1.1</code> will be equivalent to running <code>!ip ip=1.1.1.1</code>.</p><div data-gb-custom-block data-tag="hint" data-style="info" class="hint hint-info"><p><strong>Note</strong></p><p>Only one argument per command can be set as the default.</p></div> |                |
| isArray     | Indicates whether the argument accepts a comma-separated values (CSV) list. If `true`, the command runs once for each input.                                                                                                                                                                                                                                                                                                                                              |                |
| secret      | If `true`, the War Room does not display the argument value when the command runs.                                                                                                                                                                                                                                                                                                                                                                                        |                |
| execution   | If `true`, the command is marked as `Potentially harmful`.                                                                                                                                                                                                                                                                                                                                                                                                                |                |
| description | Argument description.                                                                                                                                                                                                                                                                                                                                                                                                                                                     |                |
| type        | Argument type. For example, `keyValue` is valid. The code receives this argument as a Python dictionary.                                                                                                                                                                                                                                                                                                                                                                  |                |

#### Command output fields

| Name        | Description                         | Standard                                                   |
| ----------- | ----------------------------------- | ---------------------------------------------------------- |
| contextPath | Context path in dot notation.       | Product.Entity.EntityDetails                               |
| description | Context item description.           |                                                            |
| type        | Format applied to the context item. | Available options: Unknown, String, Number, Date, Boolean. |

### Integration version compatibility and tests

The last YAML section defines supported versions and tests.

```yaml
fromversion: 6.5.0
tests:
  - Sample Integration Test
```

It includes these parameters:

| Name        | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| ----------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| fromversion | Lowest server version supported by the integration. The integration does not appear in **Settings** when the server version is lower than `fromversion`.                                                                                                                                                                                                                                                                                                                                                                                 |
| tests       | <p>Specifies the test that the Cortex XSIAM build runs to verify the integration.</p><p>To run all tests, set <code>tests</code> to <code>Run all tests</code>.</p><p>To skip tests, which is not recommended, set <code>tests</code> to <code>No test - &#x3C;reason></code>.</p><div data-gb-custom-block data-tag="hint" data-style="info" class="hint hint-info"><p><strong>Note</strong></p><p>Automatic and manual test mechanisms run in parallel. They do not override each other or run the same test more than once.</p></div> |

### War Room entry types

| ID    | Name             | Details                                                                                  |
| ----- | ---------------- | ---------------------------------------------------------------------------------------- |
| 1     | Note             | A text entry in the War Room.                                                            |
| 2     | Download Agent   | Internal use only.                                                                       |
| 3     | File             | Displays a file and its metadata.                                                        |
| 4     | Error            | Displayed with a red background, this indicates that a command did not run successfully. |
| 5     | Pinned           | Internal use only.                                                                       |
| 6     | User Management  | Internal use only.                                                                       |
| 7     | Image            | Displays an image in the War Room.                                                       |
| 8     | Playground Error | Indicates an error has occurred in the playground.                                       |
| 9     | Entry Info File  | Used in the `FileResult` function in ServerCommon. Similar to the `file` entry type.     |
| 10-14 | Reserved         | For future entry types.                                                                  |
| 15    | Map              | Posts a map location in the War Room. This requires an API key from Google maps.         |
