# Results
Applies to: XSIAM XDR CLOUD
src: xsiam-api/compliance-controls/results, xdr-api/compliance-controls/results, cortex-cloud-api/compliance-controls/results

Operations for retrieving compliance results and findings

## Get control failed results

[only XSIAM]

> Get the failed findings and issues for a specific compliance control.\
> \
> \*\*Required license:\*\* Cortex Cloud Runtime Security or Cortex Cloud Posture Management

[/only]

[only XDR]

> Get the failed findings and issues for a specific compliance control.\
> \
> \*\*Required license:\*\* Requires the Cortex Cloud Posture Management add-on.

[/only]

[only CLOUD]

> Get the failed findings and issues for a specific compliance control.\
> \
> \*\*Required license:\*\* Cortex Cloud Runtime Security or Cortex Cloud Posture Management.

[/only]

[shared B0006 B0007]

Tag `Results`

**POST** `/public_api/v1/compliance/get_control_failed_results` (getControlFailedResults)
Request body (application/json, required):
- `request_data` (object, required)
  - `assessment_profile_revision` (string, required): Assessment profile revision ID
  - `control_revision` (string, required): Compliance control revision ID
  - `last_evaluation_time` (integer int64, required): Last evaluation timestamp (epoch time in milliseconds)
Responses:
- 200: Successfully retrieved failed results
  - `reply` (object)
    - `data` (object)
      - `findings` (array of `Findings`)
      - `issues` (array of `Issues`)
- 400: Bad request - invalid input parameters
  - `Error`
- 500: Internal server error
  - `Error`

Schemas:
- `Findings` (object)
  - `ids` (array of string)
- `Issues` (array of object)
  - `ids` (array of string): List of issue IDs with this level of severity
  - `name` (string): Severity name
  - `pretty_name` (string)
  - `value` (integer): The number of issues with this level of severity
- `Error` (object)
  - `reply` (object)
    - `err_code` (integer): Error code
    - `err_extra` (object): Additional error details
    - `err_msg` (string): Error message

## Get rule failed results

[only XSIAM]

> Get the failed findings and issues for a specific rule.\
> \
> \*\*Required license:\*\* Cortex Cloud Runtime Security or Cortex Cloud Posture Management

[/only]

[only XDR]

> Get the failed findings and issues for a specific rule.\
> \
> \*\*Required license:\*\* Requires the Cortex Cloud Posture Management add-on.

[/only]

[only CLOUD]

> Get the failed findings and issues for a specific rule.\
> \
> \*\*Required license:\*\* Cortex Cloud Runtime Security or Cortex Cloud Posture Management.

[/only]

[shared B0006 B0007]

Tag `Results`

**POST** `/public_api/v1/compliance/get_rule_failed_results` (getRuleFailedResults)
Request body (application/json, required):
- `request_data` (object, required)
  - `assessment_profile_revision` (string, required): Assessment profile revision ID
  - `control_revision` (string, required): Compliance control revision ID
  - `last_evaluation_time` (integer int64, required): Last evaluation timestamp (epoch time in milliseconds)
  - `rule_id` (string, required): Rule ID
Responses:
- 200: Successfully retrieved rule failed results
  - `reply` (object)
    - `data` (object)
      - `findings` (array of `Findings`)
      - `issues` (array of `Issues`)
- 400: Bad request - invalid input parameters
  - `Error`
- 500: Internal server error
  - `Error`

Schemas:
- `Findings` (object)
  - `ids` (array of string)
- `Issues` (array of object)
  - `ids` (array of string): List of issue IDs with this level of severity
  - `name` (string): Severity name
  - `pretty_name` (string)
  - `value` (integer): The number of issues with this level of severity
- `Error` (object)
  - `reply` (object)
    - `err_code` (integer): Error code
    - `err_extra` (object): Additional error details
    - `err_msg` (string): Error message
