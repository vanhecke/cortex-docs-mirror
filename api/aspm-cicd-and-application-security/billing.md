# Billing
Applies to: XSIAM XDR CLOUD
src: xsiam-api/aspm-cicd-and-application-security/billing, xdr-api/aspm-cicd-and-application-security/billing, cortex-cloud-api/aspm-cicd-and-application-security/billing

APIs for managing billing contributors

## Get Billing Contributors

[only XSIAM]

> Returns a list of unique repository users who are considered \*\*active contributors\*\* for billing calculations. \
> \
> An active contributor is defined as a unique (by email), non-bot human user who has committed code within the last 90 days to a billable, non-archived repository that has at least one security scanner enabled.\
> \
> \> \*\*Note:\*\* You must have the \*\*Instance Administrator\*\* permissions to run this endpoint.\
> \
> \> \*\*Required license\*\*:\
> \>\
> \> Cortex XSIAM Premium. In Cortex XSIAM Enterprise and Cortex NG SIEM, requires the Cortex Cloud Posture Management add-on. Not supported in XSIAM Enterprise Plus.

[/only]

[only XDR]

> Returns a list of unique repository users who are considered \*\*active contributors\*\* for billing calculations. \
> \
> An active contributor is defined as a unique (by email), non-bot human user who has committed code within the last 90 days to a billable, non-archived repository that has at least one security scanner enabled.\
> \
> \> \*\*Note:\*\* You must have the \*\*Instance Administrator\*\* permissions to run this endpoint.\
> \
> \> \*\*Required license\*\*:\
> \>\
> \> Cortex XDR with the Cortex Cloud Posture Management or Cortex Cloud Runtime Security with Application Security Add-on.

[/only]

[only CLOUD]

> Returns a list of unique repository users who are considered \*\*active contributors\*\* for billing calculations. \
> \
> An active contributor is defined as a unique (by email), non-bot human user who has committed code within the last 90 days to a billable, non-archived repository that has at least one security scanner enabled.\
> \
> \> \*\*Note:\*\* You must have the \*\*Instance Administrator\*\* permissions to run this endpoint.\
> \
> \> \*\*Required license\*\*:\
> \>\
> \> Cortex Cloud Posture Management or Cortex Cloud Runtime Security, together with the Application Security add-on.

[/only]

Server: `https://api-yourfqdn`

Tag `Billing`

**GET** `/public_api/appsec/v1/billing/contributors` (GetContributors)
Headers: `Authorization` (string, required): {api_key}; `x-xdr-auth-id` (string, required): {api_key_id}
Responses:
- 200: Ok
  - (array of `RepositoryUser`)
- 400: Bad Request - The request was malformed or contains invalid parameters.
  - `BillingErrorResponse`
- 401: Unauthorized - The request is unauthenticated. Pass the correct auth credentials.
  - `BillingErrorResponse`
- 403: Forbidden - Access to the resource is prohibited. Try with different auth credentials.
  - `BillingErrorResponse`
- 404: Not Found - The requested resource could not be found.
  - `BillingErrorResponse`
- 500: Internal Server Error

Schemas:
- `RepositoryUser` (object): Represents a user associated with a repository.
  - Represents a user associated with a repository.
  - `creationDate` (string, required): The date and time when the user record was created in the system.
  - `email` (string, required): The email address associated with the user. This value is used to uniquely identify contributors across repositories. Emails associated with bots or automated accounts (for example, action@github.com or *@users.noreply.github.com) are excluded.
  - `emailOrigin` (`EmailOrigin`)
  - `hasMfa` (boolean): Indicates whether the user has multi-factor authentication (MFA) enabled on their VCS account.
  - `isAdmin` (boolean): Indicates whether the user has admin permissions for the repository.
  - `isContributor` (boolean): Indicates whether the user is an active contributor.
  - `isGuest` (boolean): Indicates whether the user is a guest (external collaborator) in the repository.
  - `lastCommitDate` (string): The date and time of the user's most recent commit. Used to determine contributor activity. **Note:** Only users who committed within the last 90 days are considered active contributors for billing.
  - `name` (string, required): The display name of the repository user.
  - `repositoryId` (string, required): The unique identifier of the repository associated with the user. The repository must be billable (not archived and with at least one security scanner enabled).
  - `role` (`VcsUserPermissionLevel`)
  - `teams` (array of string): The names of the teams in the VCS organization that the user belongs to.
  - `uniqueVcsId` (string): A unique identifier assigned to the user by the VCS platform. Used to correlate the user across repositories and systems.
  - `userName` (string): The username of the repository user on the VCS platform.
- `BillingErrorResponse` (object)
  - `reply` (object)
    - `err_code` (integer): The HTTP status code of the error.
    - `err_extra` (string): A detailed message explaining the cause of the error.
    - `err_msg` (string): A short description of the error type.
- `EmailOrigin` (string, enum: API, GIT): The source from which the user's email address was obtained.
  - (string, enum: API, GIT): The source from which the user's email address was obtained.
- `VcsUserPermissionLevel` (string, enum: ADMIN, MAINTAIN, WRITE, READ, TRIAGE, OWNER, MAINTAINER, DEVELOPER, GUEST, REPORTER, PLANNER, NONE): The permission level of the user within the repository.
  - (string, enum: ADMIN, MAINTAIN, WRITE, READ, TRIAGE, OWNER, MAINTAINER, DEVELOPER, GUEST, REPORTER, PLANNER, NONE): The permission level of the user within the repository.
