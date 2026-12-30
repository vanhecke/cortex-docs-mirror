# Models

Path: Cortex Cloud APIs > ASPM, CICD and Application Security > Models
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/aspm-cicd-and-application-security/models
Part: 27 of 31
## The AppsecPolicyTriggersandActions object

```yaml
components:
  schemas:
    AppsecPolicyTriggersandActions:
      title: AppsecPolicyTriggersandActions
      type: object
      description: Defines when the AppSec policy should be evaluated. Configure triggers for periodic code scans, Pull Requests (PRs), CI Code scan, CI image scans, and Registry image scans. At least one trigger must have `isEnabled` set to `true`.
      required:
      - cicd
      - ciImage
      - ide
      - imageRegistry
      - periodic
      - pr
      - preReceive
      properties:
        cicd:
          type: object
          description: Configuration for the CI Code  trigger. If `true`, the policy is evaluated on CI/CD pipeline events.
          minProperties: 1
          maxProperties: 3
          required:
          - actions
          - isEnabled
          properties:
            actions:
              type: object
              description: Actions to take when the policy detects its target risk and the policy is triggered.
              required:
              - blockCicd
              - reportCicd
              - reportIssue
              properties:
                blockCicd:
                  type: boolean
                  description: Indicates if triggering the policy should block the CI/CD pipeline.
                reportCicd:
                  type: boolean
                  description: Indicates if triggering the policy should soft fail the CI/CD pipeline in the platform.
                reportIssue:
                  type: boolean
                  description: Indicates if triggering the policy should create an issue.
            isEnabled:
              type: boolean
              description: Indicates whether the CI Code Scan trigger is enabled.
              default: true
            overrideIssueSeverity:
              description: "**Optional**. Set the severity of the issue (and override the system severity). If not used or set to `null`, system severity is kept."
              enum:
              - Critical
              - High
              - Medium
              - Low
              nullable: true
        ciImage:
          type: object
          description: Configuration for the CI image trigger. If `true`, the policy is evaluated during CI image scans.
          required:
          - actions
          - isEnabled
          - overrideIssueSeverity
          properties:
            actions:
              type: object
              description: Actions to take when the policy detects its target risk and the policy is triggered.
              required:
              - blockCicd
              - reportCicd
              - reportIssue
              properties:
                blockCicd:
                  type: boolean
                  description: Indicates if triggering the policy should block the CI image.
                reportCicd:
                  type: boolean
                  description: Indicates if triggering the policy should soft fail the CI image in the platform.
                reportIssue:
                  type: boolean
                  description: Indicates if triggering the policy should create an issue.
            isEnabled:
              type: boolean
              description: Indicates whether the CI Image Scan trigger is enabled.
              default: true
            overrideIssueSeverity:
              enum:
              - Critical
              - High
              - Medium
              - Low
              description: Set the severity of the issue (and override the system severity). If not used or set to `null`, system severity is kept.
              nullable: true
        ide:
          type: object
          description: Configuration for the IDE Scan trigger. If `true`, the policy is evaluated during scans inside the developer IDE while code is being written, providing early feedback.
          required:
          - actions
          - isEnabled
          properties:
            actions:
              type: object
              description: Actions to take when the policy is triggered in the IDE. All actions are required.
              required:
              - reportIde
              properties:
                reportIde:
                  type: boolean
                  description: Indicates if triggering the policy should show an informative report in the IDE.
            isEnabled:
              type: boolean
              description: Indicates whether the IDE Scan trigger is enabled.
        imageRegistry:
          type: object
          description: Configuration for the image registry trigger. If `true`, the policy is evaluated during registry image scans.
          required:
          - actions
          - isEnabled
          - overrideIssueSeverity
          properties:
            actions:
              type: object
              description: Actions to take when the policy detects its target risk and the policy is triggered.
              required:
              - reportIssue
              properties:
                reportIssue:
                  type: boolean
                  description: Indicates if triggering the policy should create an issue.
            isEnabled:
              type: boolean
              description: Indicates whether the Registry Image Scan trigger is enabled.
            overrideIssueSeverity:
              enum:
              - Critical
              - High
              - Medium
              - Low
              description: Set the severity of the issue (and override the system severity). If not used or set to `null`, system severity is kept.
              nullable: true
        periodic:
          type: object
          minProperties: 1
          maxProperties: 3
          description: Configuration for the periodic code scan (scheduled) trigger. If `true`, the policy is evaluated.
          required:
          - actions
          - isEnabled
          properties:
            actions:
              type: object
              minProperties: 1
              maxProperties: 2
              description: Actions to take when the policy detects its target risk and the policy is triggered.
              required:
              - reportIssue
              properties:
                reportIssue:
                  type: boolean
                  description: Indicates if triggering the policy should create an issue.
            isEnabled:
              type: boolean
              default: true
              description: Indicates whether the Periodic Scan trigger is enabled.
            overrideIssueSeverity:
              description: "**Optional**. Set the severity of the issue (and override the system severity). If not used or set to `null`, system severity is kept."
              enum:
              - Critical
              - High
              - Medium
              - Low
              nullable: true
        pr:
          type: object
          description: Configuration for the pull request (PR) trigger. If `true`, the policy is evaluated on Pull Request (PR) events
          minProperties: 1
          maxProperties: 3
          required:
          - actions
          - isEnabled
          properties:
            actions:
              type: object
              description: 'Actions to take when the policy detects its target risk and the policy is triggered. '
              required:
              - blockPr
              - reportIssue
              - reportPrComment
              properties:
                blockPr:
                  type: boolean
                  description: Indicates if triggering the policy should block the pull request.
                reportIssue:
                  type: boolean
                  description: Indicates if triggering the policy should create an issue.
                reportPrComment:
                  type: boolean
                  description: Indicates if triggering the policy should create comments on the pull request.
            isEnabled:
              type: boolean
              description: Indicates whether the PR Scan trigger is enabled.
              default: true
            overrideIssueSeverity:
              enum:
              - Critical
              - High
              - Medium
              - Low
              description: "**Optional**. Set the severity of the issue (and override the system severity). If not used or set to `null`, system severity is kept."
              nullable: true
        preReceive:
          type: object
          description: Configuration for the pre-receive trigger. If `true`, the policy is evaluated on the pre-receive hook before changes are accepted into the repository. Supported only for Secrets findings.
          required:
          - actions
          - isEnabled
          properties:
            actions:
              type: object
              description: 'Actions to take when the policy detects its target risk and the policy is triggered. '
              required:
              - blockPreReceive
              - reportPreReceive
              properties:
                blockPreReceive:
                  type: boolean
                  description: Indicates if triggering the policy should block the push at the Git pre-receive hook.
                reportPreReceive:
                  type: boolean
                  description: Indicates if triggering the policy should show an informative report at the Git pre-receive hook without blocking the push.
            isEnabled:
              type: boolean
              description: Indicates whether the pre-receive trigger is enabled.
              default: true
```

## The VcsUserPermissionLevel object

```yaml
components:
  schemas:
    VcsUserPermissionLevel:
      description: The permission level of the user within the repository.
      enum:
      - ADMIN
      - MAINTAIN
      - WRITE
      - READ
      - TRIAGE
      - OWNER
      - MAINTAINER
      - DEVELOPER
      - GUEST
      - REPORTER
      - PLANNER
      - NONE
      type: string
```

## The EmailOrigin object

```yaml
components:
  schemas:
    EmailOrigin:
      description: The source from which the user's email address was obtained.
      enum:
      - API
      - GIT
      type: string
```

## The RepositoryUser object

```yaml
components:
  schemas:
    RepositoryUser:
      description: Represents a user associated with a repository.
      type: object
      additionalProperties: false
      required:
      - name
      - email
      - repositoryId
      - creationDate
      properties:
        lastCommitDate:
          type: string
          description: |-
            The date and time of the user's most recent commit. Used to determine contributor activity.
            **Note:** Only users who committed within the last 90 days are considered active contributors for billing.
        name:
          type: string
          description: The display name of the repository user.
        userName:
          type: string
          description: The username of the repository user on the VCS platform.
        email:
          type: string
          description: The email address associated with the user. This value is used to uniquely identify contributors across repositories. Emails associated with bots or automated accounts (for example, action@github.com or *@users.noreply.github.com) are excluded.
        repositoryId:
          type: string
          description: The unique identifier of the repository associated with the user. The repository must be billable (not archived and with at least one security scanner enabled).
        creationDate:
          type: string
          description: The date and time when the user record was created in the system.
        role:
          "$ref": "#/components/schemas/VcsUserPermissionLevel"
        hasMfa:
          type: boolean
          description: Indicates whether the user has multi-factor authentication (MFA) enabled on their VCS account.
        teams:
          type: array
          description: The names of the teams in the VCS organization that the user belongs to.
          items:
            type: string
        isGuest:
          type: boolean
          description: Indicates whether the user is a guest (external collaborator) in the repository.
        isContributor:
          type: boolean
          description: Indicates whether the user is an active contributor.
        isAdmin:
          type: boolean
          description: Indicates whether the user has admin permissions for the repository.
        emailOrigin:
          "$ref": "#/components/schemas/EmailOrigin"
        uniqueVcsId:
          type: string
          description: A unique identifier assigned to the user by the VCS platform. Used to correlate the user across repositories and systems.
    VcsUserPermissionLevel:
      description: The permission level of the user within the repository.
      enum:
      - ADMIN
      - MAINTAIN
      - WRITE
      - READ
      - TRIAGE
      - OWNER
      - MAINTAINER
      - DEVELOPER
      - GUEST
      - REPORTER
      - PLANNER
      - NONE
      type: string
    EmailOrigin:
      description: The source from which the user's email address was obtained.
      enum:
      - API
      - GIT
      type: string
```

## The BillingErrorResponse object

```yaml
components:
  schemas:
    BillingErrorResponse:
      type: object
      properties:
        reply:
          type: object
          properties:
            err_code:
              type: integer
              description: The HTTP status code of the error.
            err_msg:
              type: string
              description: A short description of the error type.
            err_extra:
              type: string
              description: A detailed message explaining the cause of the error.
              nullable: true
```

## The ConditionValue object

```yaml
components:
  schemas:
    ConditionValue:
      properties:
        from:
          type: number
          format: double
          description: The lower bound of a range query.
        to:
          type: number
          format: double
          description: The upper bound of a range query.
        key:
          type: string
          description: The key for key-value pair matching.
        value:
          type: string
          description: The value for key-value pair matching.
      type: object
      additionalProperties: false
      description: A structured condition value used for range queries or key-value pair matching.
```

## The Trigger object

```yaml
components:
  schemas:
    Trigger:
      enum:
      - periodic
      - cicd
      - pr
      - ciImage
      - imageRegistry
      - ide
      - preReceive
      type: string
      description: |-
        Scan stage at which a policy is evaluated.
        - `periodic` — Periodic repository scans.
        - `cicd` — CI/CD pipeline scans.
        - `pr` — Pull request scans.
        - `ciImage` — CI image scans.
        - `imageRegistry` — Image registry scans.
        - `ide` — Scans in the developer's IDE.
        - `preReceive` — Git pre-receive hook checks on pushes.
```

## The UnifiedAction object

```yaml
components:
  schemas:
    UnifiedAction:
      description: |-
        Action that a policy takes when it is triggered.
        - `blockCiImage` — Block a CI image.
        - `blockCicd` — Block a CI/CD pipeline.
        - `blockPr` — Block a pull request.
        - `blockPreReceive` — Block a push at the Git pre-receive hook.
        - `reportCicd` — Soft-fail a CI/CD pipeline or CI image.
        - `reportIde` — Show a report in the IDE.
        - `reportIssue` — Create an issue.
        - `reportPrComment` — Comment on a pull request.
        - `reportPreReceive` — Show a report at the Git pre-receive hook.
      enum:
      - blockCiImage
      - blockCicd
      - blockPr
      - blockPreReceive
      - reportCicd
      - reportIde
      - reportIssue
      - reportPrComment
      - reportPreReceive
      type: string
```

## The PackageType object

```yaml
components:
  schemas:
    PackageType:
      type: string
      enum:
      - OSS
      - OS
      description: Type of the package. OSS indicates an open-source software package; OS indicates an operating system package.
```

## The UsedInCounts object

```yaml
components:
  schemas:
    UsedInCounts:
      type: object
      additionalProperties: false
      properties:
        code:
          type: number
          format: double
          description: Number of code repositories that include this package.
          nullable: true
        runtime:
          type: number
          format: double
          description: Number of runtime environments where this package is detected.
          nullable: true
        deploy:
          type: number
          format: double
          description: Number of deployed artifacts or images that include this package.
          nullable: true
```

## The VulnerabilityCounts object

```yaml
components:
  schemas:
    VulnerabilityCounts:
      type: object
      additionalProperties: false
      properties:
        critical:
          type: number
          format: double
          description: Number of critical-severity vulnerabilities associated with this package version.
          nullable: true
        high:
          type: number
          format: double
          description: Number of high-severity vulnerabilities associated with this package version.
          nullable: true
        medium:
          type: number
          format: double
          description: Number of medium-severity vulnerabilities associated with this package version.
          nullable: true
        low:
          type: number
          format: double
          description: Number of low-severity vulnerabilities associated with this package version.
          nullable: true
        info:
          type: number
          format: double
          description: Number of informational vulnerabilities associated with this package version.
          nullable: true
```

