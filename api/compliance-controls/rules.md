# Rules
Applies to: XSIAM XDR CLOUD
Other versions: XSIAM XDR CLOUD `../aspm-cicd-and-application-security/rules.md`
src: xsiam-api/compliance-controls/rules, xdr-api/compliance-controls/rules, cortex-cloud-api/compliance-controls/rules

Operations for managing compliance rules

## Add compliance rules to a compliance control

[only XSIAM]

> Add compliance rules to the specific compliance control. \
> \
> \*\*Required license:\*\* Cortex Cloud Runtime Security or Cortex Cloud Posture Management

[/only]

[only XDR]

> Add compliance rules to the specific compliance control. \
> \
> \*\*Required license:\*\* Requires the Cortex Cloud Posture Management add-on.

[/only]

[only CLOUD]

> Add compliance rules to the specific compliance control. \
> \
> \*\*Required license:\*\* Cortex Cloud Runtime Security or Cortex Cloud Posture Management.

[/only]

[shared B0006 B0007]

Tag `Rules`

**POST** `/public_api/v1/compliance/add_rules_to_control` (addRulesToControl)
Request body (application/json, required):
- `request_data` (object, required)
  - `control_id` (string, required): Compliance control ID
  - `rules` (array of `Rule`, required)
Responses:
- 200: Rules added successfully
  - `success` (boolean): Whether the rules were added successfully
- 400: Bad request - invalid input parameters
  - `Error`
- 500: Internal server error
  - `Error`

Schemas:
- `Rule` (object)
  - `description` (string): Description of the rule
  - `generate_findings` (boolean, required): Whether to generate findings for this rule
  - `generate_issues` (boolean, required): Whether to generate issues for this rule
  - `generate_scan_logs` (boolean, required): Whether to generate scan logs for this rule
  - `logical_id` (string, required): Logical identifier for the rule
  - `name` (string, required): Rule name
  - `remediation_steps` (string): Steps to remediate violations
  - `scannable_assets` (array of string, required): List of scannable asset types
  - `severity` (string, default `low`, enum: low, medium, high, critical): Rule severity level
  - `type` (string, required, enum: Identity, k8s, Kubernetes, VM, Config, Data, CI_CD, CI/CD, AI, ASM, Graph, Saas): Rule type. `k8s` is deprecated; use `Kubernetes`. `CI_CD` is deprecated; use `CI/CD`.
- `Error` (object)
  - `reply` (object)
    - `err_code` (integer): Error code
    - `err_extra` (object): Additional error details
    - `err_msg` (string): Error message

## Delete rules from control

[only XSIAM]

> Remove specific rules from the specified compliance control.\
> \
> \*\*Required license:\*\* Cortex Cloud Runtime Security or Cortex Cloud Posture Management

[/only]

[only XDR]

> Remove specific rules from the specified compliance control.\
> \
> \*\*Required license:\*\* Requires the Cortex Cloud Posture Management add-on.

[/only]

[only CLOUD]

> Remove specific rules from the specified compliance control.\
> \
> \*\*Required license:\*\* Cortex Cloud Runtime Security or Cortex Cloud Posture Management.

[/only]

[shared B0006 B0007]

Tag `Rules`

**POST** `/public_api/v1/compliance/delete_rules_from_control` (deleteRulesFromControl)
Request body (application/json, required):
- `request_data` (object, required)
  - `control_id` (string, required): Compliance control ID
  - `rules_ids` (array of string, required): List of rule IDs to delete
Responses:
- 200: Rules deleted successfully
  - `success` (boolean): Whether the rules were successfully deleted from the compliance control
- 400: Bad request - invalid input parameters
  - `Error`
- 500: Internal server error
  - `Error`

Schemas:
- `Error` (object)
  - `reply` (object)
    - `err_code` (integer): Error code
    - `err_extra` (object): Additional error details
    - `err_msg` (string): Error message
