# Scan Management

Path: Cortex XSIAM APIs > ASPM, CICD and Application Security > Scan Management
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/aspm-cicd-and-application-security/scan-management
Part: 2 of 3
## Get unscanned AppSec scan management repositories

> Get a list of Application Security repositories that have not been scanned. You can optionally filter by specifying the number of days past during which the repositories were not scanned.\
> \
> **Required license:** Cortex XSIAM Premium. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the Cortex Cloud Posture Management add-on. Not supported in XSIAM Enterprise Plus.

```yaml
security: []
paths:
  "/public_api/appsec/v1/scans/unscanned-repositories":
    get:
      tags:
      - Scan management
      summary: Get unscanned AppSec scan management repositories
      description: |-
        Get a list of Application Security repositories that have not been scanned. You can optionally filter by specifying the number of days past during which the repositories were not scanned.

        **Required license:** Cortex XSIAM Premium. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the Cortex Cloud Posture Management add-on. Not supported in XSIAM Enterprise Plus.
      operationId: GetUnscannedRepos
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
      - name: days
        in: query
        description: Define the time period in days previous to now
        required: false
        schema:
          type: number
          format: double
          default: 7
      responses:
        '200':
          description: Ok
          content:
            application/json:
              schema:
                type: array
                items:
                  "$ref": "#/components/schemas/BasicScanInfo"
components:
  schemas:
    BasicScanInfo:
      type: object
      properties:
        organizationId:
          type: string
          description: Organization ID
        repoName:
          type: string
          description: Name of the repository
        repoId:
          type: string
          description: ID of the repository
```

## Get AppSec branch periodic scans

> Branch periodic scans are automated checks that assess the security posture of applications and infrastructure. \
> \
> Get the details of branch periodic scans.\
> \
> **How to access branch periodic scans in the UI:** Under **Modules** select **Application Security** > **Branch Periodic Scanning** (under **Scans**).\
> \
> **Required license:** Cortex XSIAM Premium. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the Cortex Cloud Posture Management add-on. Not supported in XSIAM Enterprise Plus.

```yaml
security: []
paths:
  "/public_api/appsec/v1/scans/periodic":
    get:
      operationId: GetPeriodicScans
      responses:
        '200':
          description: Ok
          content:
            application/json:
              schema:
                items:
                  "$ref": "#/components/schemas/PeriodicScansResponse"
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
      - in: query
        name: organizationName
        required: false
        schema:
          type: string
      - in: query
        name: repositories
        required: false
        schema:
          type: array
          items:
            type: string
      - in: query
        name: branchName
        required: false
        schema:
          type: string
      - in: query
        name: scanHealth
        required: false
        schema:
          "$ref": "#/components/schemas/ScanHealthEnum"
      - in: query
        name: days
        required: false
        schema:
          default: 7
          format: double
          type: number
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
      summary: Get AppSec branch periodic scans
      description: "Branch periodic scans are automated checks that assess the security posture of applications and infrastructure. \n\nGet the details of branch periodic scans.\n\n**How to access branch periodic scans in the UI:** Under **Modules** select **Application Security** > **Branch Periodic Scanning** (under **Scans**).\n\n**Required license:** Cortex XSIAM Premium. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the Cortex Cloud Posture Management add-on. Not supported in XSIAM Enterprise Plus."
components:
  schemas:
    PeriodicScansResponse:
      type: object
      properties:
        issuesFound:
          "$ref": "#/components/schemas/Record_string.number_"
        findingsSeverityBreakdown:
          "$ref": "#/components/schemas/Record_string.number_"
        findingsTypesBreakdown:
          "$ref": "#/components/schemas/Record_string.number_"
        issuesTypesBreakdown:
          "$ref": "#/components/schemas/Record_string.number_"
        repositoryId:
          type: string
          description: ID of the scanned repository
        integrationId:
          type: string
        provider:
          type: string
        scanId:
          type: string
          description: Scan ID
        scanHealth:
          "$ref": "#/components/schemas/ScanHealthEnum"
        scanDate:
          type: string
          description: Timestamp of the last scan execution
        branchName:
          type: string
          description: The branch analyzed during the scan
        organizationName:
          type: string
          description: The organization owning the repository
        repoName:
          type: string
          description: Name of the scanned repository
    Record_string.number_:
      properties: {}
      additionalProperties:
        type: number
        format: double
      type: object
    ScanHealthEnum:
      enum:
      - COMPLETED
      - ERROR
      - PARTIALLY_COMPLETED
      - IN_PROGRESS
      type: string
      description: |-
        The health of the scan. Valid values include:
        - `ERROR`: Indicates an error with the scan
        - `PARTIALLY_COMPLETED`: Indicates that the scan executed partially with some scan modules succeeded and others failing
        - `IN_PROGRESS`: The scan is in progress
        - `COMPLETED`: Indicates that the scan is complete
```

## Get AppSec Pull Request scans

> Pull Request (PR) scans are initiated by events triggered by version control systems such as GitHub, GitLab, Bitbucket and Azure Repos, or via webhooks. These scans are run on default or non-default branches containing open PRs or Merge Requests (MR) from your integrated repositories.\
> \
> Get the details of PR scans.\
> \
> **How to access Pull Request scans in the UI:** Under **Modules** select **Application Security** **Pull Request Scans** (under **Scans**).\
> \
> **Required license:** Cortex XSIAM Premium. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the Cortex Cloud Posture Management add-on. Not supported in XSIAM Enterprise Plus.

```yaml
security: []
paths:
  "/public_api/appsec/v1/scans/pr":
    get:
      operationId: GetPRScans
      responses:
        '200':
          description: Ok
          content:
            application/json:
              schema:
                items:
                  "$ref": "#/components/schemas/PRScansResponse"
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
      - in: query
        name: organizationName
        required: false
        schema:
          type: string
      - in: query
        name: repositories
        required: false
        schema:
          type: array
          items:
            type: string
      - in: query
        name: branchName
        required: false
        schema:
          type: string
      - in: query
        name: prId
        required: false
        schema:
          type: string
      - in: query
        name: prTitle
        required: false
        schema:
          type: string
      - in: query
        name: prStatus
        required: false
        schema:
          "$ref": "#/components/schemas/ScanStatus"
      - in: query
        name: scanHealth
        required: false
        schema:
          "$ref": "#/components/schemas/ScanHealthEnum"
      - in: query
        name: days
        required: false
        schema:
          default: 7
          format: double
          type: number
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
      summary: Get AppSec Pull Request scans
      description: |-
        Pull Request (PR) scans are initiated by events triggered by version control systems such as GitHub, GitLab, Bitbucket and Azure Repos, or via webhooks. These scans are run on default or non-default branches containing open PRs or Merge Requests (MR) from your integrated repositories.

        Get the details of PR scans.

        **How to access Pull Request scans in the UI:** Under **Modules** select **Application Security** **Pull Request Scans** (under **Scans**).

        **Required license:** Cortex XSIAM Premium. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the Cortex Cloud Posture Management add-on. Not supported in XSIAM Enterprise Plus.
components:
  schemas:
    PRScansResponse:
      type: object
      properties:
        issuesFound:
          "$ref": "#/components/schemas/Record_string.number_"
        findingsSeverityBreakdown:
          "$ref": "#/components/schemas/Record_string.number_"
        findingsTypesBreakdown:
          "$ref": "#/components/schemas/Record_string.number_"
        issuesTypesBreakdown:
          "$ref": "#/components/schemas/Record_string.number_"
        pullRequestTitle:
          type: string
        integrationId:
          type: string
        repositoryId:
          type: string
          description: ID of the scanned repository
        scanId:
          type: string
        provider:
          type: string
        userEmail:
          type: string
        blockingPolicyName:
          type: string
        blockingPolicyId:
          type: string
        scanHealth:
          "$ref": "#/components/schemas/ScanHealthEnum"
        scanDate:
          type: string
          description: The timestamp of the last scan execution
        commitId:
          type: string
          description: The commit included in the PR
        pullRequestStatus:
          "$ref": "#/components/schemas/ScanStatus"
        pullRequestId:
          type: string
          description: The ID of the PR
        branchName:
          type: string
          description: Name of the branch analyzed during the scan
        organizationName:
          type: string
          description: Specifies the organization owning the repository
        repoName:
          type: string
    Record_string.number_:
      properties: {}
      additionalProperties:
        type: number
        format: double
      type: object
    ScanHealthEnum:
      enum:
      - COMPLETED
      - ERROR
      - PARTIALLY_COMPLETED
      - IN_PROGRESS
      type: string
      description: |-
        The health of the scan. Valid values include:
        - `ERROR`: Indicates an error with the scan
        - `PARTIALLY_COMPLETED`: Indicates that the scan executed partially with some scan modules succeeded and others failing
        - `IN_PROGRESS`: The scan is in progress
        - `COMPLETED`: Indicates that the scan is complete
    ScanStatus:
      enum:
      - ERROR
      - FAILED
      - IN_PROGRESS
      - PASSED
      - PASSED_WITH_ISSUES
      type: string
      description: |-
        Status of the PR scan. Valid values include:
        - `PASSED`
        - `PASSED_WITH_ISSUES`
        - `BLOCKED`
        - `IN_PROGRESS`
        - `ERROR`
        - `FAILED`
```

## Get AppSec CI scans

> CI scans detect exposed secrets, misconfigurations in your infrastructure-as-code (IaC) files, vulnerabilities in your software composition analysis (SCA) packages, and license non-compliance in your CI pipelines.\
> \
> Get the details of CI scans.\
> \
> **How to access CI scans in the UI:** Under **Modules** select **Application Security** > **CI Scans** (under **Scans**).\
> \
> **Required license:** Cortex XSIAM Premium. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the Cortex Cloud Posture Management add-on. Not supported in XSIAM Enterprise Plus.

```yaml
security: []
paths:
  "/public_api/appsec/v1/scans/ci":
    get:
      operationId: GetCIScans
      responses:
        '200':
          description: Ok
          content:
            application/json:
              schema:
                items:
                  "$ref": "#/components/schemas/CIScansResponse"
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
      - in: query
        name: organizationName
        required: false
        schema:
          type: string
      - in: query
        name: repositories
        required: false
        schema:
          type: array
          items:
            type: string
      - in: query
        name: ciStatus
        required: false
        schema:
          "$ref": "#/components/schemas/ScanStatus"
      - in: query
        name: scanHealth
        required: false
        schema:
          "$ref": "#/components/schemas/ScanHealthEnum"
      - in: query
        name: days
        required: false
        schema:
          default: 7
          format: double
          type: number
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
      summary: Get AppSec CI scans
      description: |-
        CI scans detect exposed secrets, misconfigurations in your infrastructure-as-code (IaC) files, vulnerabilities in your software composition analysis (SCA) packages, and license non-compliance in your CI pipelines.

        Get the details of CI scans.

        **How to access CI scans in the UI:** Under **Modules** select **Application Security** > **CI Scans** (under **Scans**).

        **Required license:** Cortex XSIAM Premium. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the Cortex Cloud Posture Management add-on. Not supported in XSIAM Enterprise Plus.
components:
  schemas:
    CIScansResponse:
      type: object
      properties:
        issuesFound:
          "$ref": "#/components/schemas/Record_string.number_"
        findingsSeverityBreakdown:
          "$ref": "#/components/schemas/Record_string.number_"
        findingsTypesBreakdown:
          "$ref": "#/components/schemas/Record_string.number_"
        issuesTypesBreakdown:
          "$ref": "#/components/schemas/Record_string.number_"
        repositoryId:
          type: string
          description: ID of the scanned repository
        integrationId:
          type: string
        scanId:
          type: string
        provider:
          type: string
        blockingPolicyName:
          type: string
        blockingPolicyId:
          type: string
        ciStatus:
          "$ref": "#/components/schemas/ScanStatus"
        scanHealth:
          "$ref": "#/components/schemas/ScanHealthEnum"
        scanDate:
          type: string
          description: The timestamp of the last scan execution
        branchName:
          type: string
          description: The name of the branch analyzed during the scan
        organizationName:
          type: string
          description: Name of the organization owning the repository
        repoName:
          type: string
          description: Name of the scanned repository
    Record_string.number_:
      properties: {}
      additionalProperties:
        type: number
        format: double
      type: object
    ScanStatus:
      enum:
      - ERROR
      - FAILED
      - IN_PROGRESS
      - PASSED
      - PASSED_WITH_ISSUES
      type: string
      description: |-
        Status of the PR scan. Valid values include:
        - `PASSED`
        - `PASSED_WITH_ISSUES`
        - `BLOCKED`
        - `IN_PROGRESS`
        - `ERROR`
        - `FAILED`
    ScanHealthEnum:
      enum:
      - COMPLETED
      - ERROR
      - PARTIALLY_COMPLETED
      - IN_PROGRESS
      type: string
      description: |-
        The health of the scan. Valid values include:
        - `ERROR`: Indicates an error with the scan
        - `PARTIALLY_COMPLETED`: Indicates that the scan executed partially with some scan modules succeeded and others failing
        - `IN_PROGRESS`: The scan is in progress
        - `COMPLETED`: Indicates that the scan is complete
```

