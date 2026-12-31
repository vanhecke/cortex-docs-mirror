# Assessment Results
Applies to: XSIAM XDR CLOUD
src: xsiam-api/compliance-controls/assessment-results, xdr-api/compliance-controls/assessment-results, cortex-cloud-api/compliance-controls/assessment-results

Operations for managing assessment results

## Get assessment profile results

[only XSIAM]

> Retrieve assessment profile results with optional filtering based on the last successful evaluation. Sorting will not take effect even if it is specified in the payload.\
> \
> \*\*Filtering Support:\*\*\
> \- Field (\`labels\`): \`contains\`, \`not\_contains\`\
> \
> \*\*Note:\*\* This API does not support sorting or pagination.\
> \
> \*\*Required license:\*\* Cortex Cloud Runtime Security or Cortex Cloud Posture Management

[/only]

[only XDR]

> Retrieve assessment profile results with optional filtering based on the last successful evaluation.\
> \
> \*\*Filtering Support:\*\*\
> \- Field (\`labels\`): \`contains\`, \`not\_contains\`\
> \
> \*\*Note:\*\* This API does not support sorting or pagination. Sorting will not take effect even if it is specified in the payload. \
> \
> \*\*Required license:\*\* Requires the Cortex Cloud Posture Management add-on.

[/only]

[only CLOUD]

> Retrieve assessment profile results with optional filtering based on the last successful evaluation.\
> \
> \*\*Filtering Support:\*\*\
> \- Field (\`labels\`): \`contains\`, \`not\_contains\`\
> \
> \*\*Note:\*\* This API does not support sorting or pagination. Sorting will not take effect even if it is specified in the payload. The results will not return the results based on sorting'\
> \
> \*\*Required license:\*\* Cortex Cloud Runtime Security or Cortex Cloud Posture Management.

[/only]

[shared B0006 B0007]

Tag `Assessment results`

**POST** `/public_api/v1/compliance/get_assessment_results` (getAssessmentProfileResults)
Request body (application/json, required):
- `GetAssessmentResultsRequest`
Responses:
- 200: Successfully retrieved assessment profile results
  - `AssessmentResultsResponse`
- 400: Bad request - invalid input parameters
  - `Error`
- 401: Authentication required
  - `ErrorResponse`
- 403: Access denied - insufficient permissions
  - `ErrorResponse`
- 500: Internal server error
  - `Error`

Schemas:
- `GetAssessmentResultsRequest` (object)
  - `request_data` (object, required)
    - `filters` (array of `AssessmentResultFilterObject`): Array of filter objects
- `AssessmentResultsResponse` (object)
  - `reply` (object)
    - `data` (array of `AssessmentResult`): Array of assessment profile results
    - `result_count` (integer): Number of assessment results matching the applied filters
    - `standard_filter_count` (integer): Count from standard filter processing
    - `standard_total_count` (integer): Total count from standard processing
    - `total_count` (integer): Total number of assessment results available
- `Error` (object)
  - `reply` (object)
    - `err_code` (integer): Error code
    - `err_extra` (object): Additional error details
    - `err_msg` (string): Error message
- `ErrorResponse` (object)
  - `reply` (object)
    - `err_code` (integer, required): Error code
    - `err_extra` (object): Additional error details
    - `err_msg` (string, required): Error message describing what went wrong
- `AssessmentResult` (object): Individual assessment profile result data
  - (object): Individual assessment profile result data
- `AssessmentResultFilterObject` (object): Filter object for querying assessment results
  - Filter object for querying assessment results
  - `field` (string, required, enum: labels): Field to filter on (only 'labels' is supported)
  - `operator` (string, required, enum: contains, not_contains): Filter operator to apply. Valid values include: - `contains` - `not_contains`
  - `value` (string, required): Value to filter by
