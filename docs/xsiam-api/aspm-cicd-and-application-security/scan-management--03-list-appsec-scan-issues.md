# Scan Management

Path: Cortex XSIAM APIs > ASPM, CICD and Application Security > Scan Management
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/aspm-cicd-and-application-security/scan-management
Part: 3 of 3
## List AppSec scan issues

> Get a list of the issues discovered in the scan specified by scan ID.\
> \
> **Required license:** Cortex XSIAM Premium. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the Cortex Cloud Posture Management add-on. Not supported in XSIAM Enterprise Plus.

```yaml
security: []
paths:
  "/public_api/appsec/v1/scans/{scanId}/issues":
    get:
      operationId: GetScanIssues
      responses:
        '200':
          description: Ok
          content:
            application/json:
              schema:
                items:
                  "$ref": "#/components/schemas/ScanIssuesResponse"
                type: array
      tags:
      - Scan management
      parameters:
      - schema:
          type: string
        in: header
        name: Authorization
        description: "{api_key}"
        required: true
      - schema:
          type: string
        in: header
        name: x-xdr-auth-id
        description: "{api_key_id}"
        required: true
      - in: path
        name: scanId
        required: true
        schema:
          type: string
      - in: query
        name: severity
        required: false
        schema:
          "$ref": "#/components/schemas/SeverityEnum"
      - in: query
        name: offset
        required: false
        schema:
          format: double
          type: number
          default: 0
      - in: query
        name: limit
        required: false
        schema:
          format: double
          type: number
          default: 100
      summary: List AppSec scan issues
      description: |-
        Get a list of the issues discovered in the scan specified by scan ID.

        **Required license:** Cortex XSIAM Premium. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the Cortex Cloud Posture Management add-on. Not supported in XSIAM Enterprise Plus.
components:
  schemas:
    ScanIssuesResponse:
      properties:
        resolution_comment:
          type: string
        resolution_reason:
          "$ref": "#/components/schemas/ResolutionReason"
        resolution_status:
          "$ref": "#/components/schemas/ResolutionStatus"
        assignee:
          type: string
        branch:
          type: string
        run_id:
          type: string
        pull_request_id:
          type: string
        repo_id:
          type: string
        created:
          type: string
        file_path:
          type: string
        asset_name:
          type: string
        detection_method:
          "$ref": "#/components/schemas/DetectionMethod"
        alert_name:
          type: string
        severity:
          "$ref": "#/components/schemas/SeverityEnum"
        scan_id:
          type: string
        issue_id:
          type: string
      required:
      - resolution_comment
      - resolution_reason
      - resolution_status
      - assignee
      - branch
      - run_id
      - pull_request_id
      - repo_id
      - created
      - file_path
      - asset_name
      - detection_method
      - alert_name
      - severity
      - scan_id
      - issue_id
      type: object
    ResolutionReason:
      enum:
      - Resolved - Known Issue
      - Resolved - Duplicate Incident
      - Resolved - False Positive
      - Resolved - Other
      - Resolved - True Positive
      - Resolved - Security Testing
      - Resolved - Dismissed
      - Resolved - Fixed
      - Resolved - Auto Resolve
      - Resolved - Threat Handled
      type: string
    ResolutionStatus:
      enum:
      - New
      - Under Investigation
      - Resolved
      type: string
    DetectionMethod:
      enum:
      - Secrets Security
      - Attack Path
      - Cve Security
      - Operational Risk Security
      - License Security
      - IaC Security
      - CIEM Scanner
      - API Traffic Monitor
      - API Posture Scanner
      - CLI Scanner
      - Agentless Disk Scanner
      - Kubernetes Scanner
      - Compute Policy
      - CSPM Scanner
      type: string
    SeverityEnum:
      enum:
      - Critical
      - High
      - Medium
      - Low
      type: string
```

## List AppSec scan findings

> Get a list of the findings discovered in the scan specified by scan ID.\
> \
> **Required license:** Cortex XSIAM Premium. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the Cortex Cloud Posture Management add-on. Not supported in XSIAM Enterprise Plus.

```yaml
security: []
paths:
  "/public_api/appsec/v1/scans/{scanId}/findings":
    get:
      operationId: GetScanFindings
      responses:
        '200':
          description: Ok
          content:
            application/json:
              schema:
                items:
                  "$ref": "#/components/schemas/ScanFindingsResponse"
                type: array
      tags:
      - Scan management
      parameters:
      - schema:
          type: string
        in: header
        name: Authorization
        description: "{api_key}"
        required: true
      - schema:
          type: string
        in: header
        name: x-xdr-auth-id
        description: "{api_key_id}"
        required: true
      - in: path
        name: scanId
        required: true
        schema:
          type: string
      - in: query
        name: severity
        required: false
        schema:
          "$ref": "#/components/schemas/SeverityEnum"
      - in: query
        name: offset
        required: false
        schema:
          format: double
          type: number
          default: 0
      - in: query
        name: limit
        required: false
        schema:
          format: double
          type: number
          default: 100
      summary: List AppSec scan findings
      description: |-
        Get a list of the findings discovered in the scan specified by scan ID.

        **Required license:** Cortex XSIAM Premium. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the Cortex Cloud Posture Management add-on. Not supported in XSIAM Enterprise Plus.
components:
  schemas:
    ScanFindingsResponse:
      properties:
        scan_source:
          "$ref": "#/components/schemas/ScanType"
        git_user:
          type: string
        first_hash_time:
          type: string
        first_hash:
          type: string
        platform_id:
          type: string
        branch:
          type: string
        detection_method:
          "$ref": "#/components/schemas/DetectionMethod"
        file_path:
          type: string
        description:
          type: string
        last_observed:
          type: string
        first_observed:
          type: string
        suppression_type:
          "$ref": "#/components/schemas/SuppressionType"
        data_source:
          "$ref": "#/components/schemas/DataSource"
        name:
          type: string
        category:
          type: string
        asset_id:
          type: string
        asset_name:
          type: string
        severity:
          "$ref": "#/components/schemas/SeverityEnum"
        scan_id:
          type: string
        issue_name:
          type: string
      required:
      - scan_source
      - git_user
      - first_hash_time
      - first_hash
      - platform_id
      - branch
      - detection_method
      - file_path
      - description
      - last_observed
      - first_observed
      - suppression_type
      - data_source
      - name
      - category
      - asset_id
      - asset_name
      - severity
      - scan_id
      - issue_name
      type: object
    ScanType:
      enum:
      - pr
      - cicd
      - periodic
      type: string
    DetectionMethod:
      enum:
      - Secrets Security
      - Attack Path
      - Cve Security
      - Operational Risk Security
      - License Security
      - IaC Security
      - CIEM Scanner
      - API Traffic Monitor
      - API Posture Scanner
      - CLI Scanner
      - Agentless Disk Scanner
      - Kubernetes Scanner
      - Compute Policy
      - CSPM Scanner
      type: string
    SuppressionType:
      enum:
      - Inline
      type: string
    DataSource:
      enum:
      - GitHub
      - GitLab
      - Bitbucket
      - Azure Repos
      - Bitbucket Server
      - Bitbucket DataCenter
      - GitLab Dedicated
      - GitHub Enterprise
      - GitLab Self-Managed
      - Aws Code Commit
      type: string
    SeverityEnum:
      enum:
      - Critical
      - High
      - Medium
      - Low
      type: string
```

## Rerun a repository scan

> Create a repository scan by specifying the branch name.\
> \
> **Required license:** Cortex XSIAM Premium. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the Cortex Cloud Posture Management add-on. Not supported in XSIAM Enterprise Plus.

```yaml
security: []
paths:
  "/public_api/appsec/v1/scan/repository/{repositoryId}":
    post:
      operationId: ScanRepository
      responses:
        '200':
          description: Ok
          content:
            application/json:
              schema:
                anyOf:
                - "$ref": "#/components/schemas/ScanRepositorySuccessResponse"
                - "$ref": "#/components/schemas/ScanFailureResponse"
      tags:
      - Scan management
      parameters:
      - schema:
          type: string
        in: header
        name: Authorization
        description: "{api_key}"
        required: true
      - schema:
          type: string
        in: header
        name: x-xdr-auth-id
        description: "{api_key_id}"
        required: true
      - in: path
        name: repositoryId
        required: true
        schema:
          type: string
      - schema:
          type: boolean
        in: query
        name: scanFullGitHistory
      requestBody:
        required: true
        content:
          application/json:
            schema:
              "$ref": "#/components/schemas/PublicScanRepositoryInput"
      summary: Rerun a repository scan
      description: |-
        Create a repository scan by specifying the branch name.

        **Required license:** Cortex XSIAM Premium. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the Cortex Cloud Posture Management add-on. Not supported in XSIAM Enterprise Plus.
components:
  schemas:
    ScanRepositorySuccessResponse:
      properties:
        metadata:
          properties:
            scan_id:
              type: string
          required:
          - scan_id
          type: object
      required:
      - metadata
      type: object
      additionalProperties: false
    ScanFailureResponse:
      properties:
        err_msg:
          type: string
        metadata:
          properties: {}
          additionalProperties: {}
          type: object
      required:
      - err_msg
      - metadata
      type: object
      additionalProperties: false
    PublicScanRepositoryInput:
      properties:
        branchName:
          type: string
      type: object
      additionalProperties: false
      title: ''
```
