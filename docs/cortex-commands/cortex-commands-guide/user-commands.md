# User commands

Path: Cortex Commands Guide > User commands
Source: https://cortex-docs.paloaltonetworks.com/cortex-commands-guide/cortex-commands-guide/user-commands
Products: cortex-xsiam, cortex-xdr, cortex-cloud, cortex-cloud-runtime, cortex-cloud-posture, cortex-agentix
* [getSystemUsers](#getsystemusers)
* [getUserGroups](#getusergroups)

### getSystemUsers

***

Retrieves the list of current users in the environment.

**Required licenses**

This command is available with any Cortex XSIAM, Cortex XDR, and Cortex Cloud licenses.

**Arguments**

| Argument Name | Description | Required |
| --- | --- | --- |
| emails | A comma-separated list of user email addresses to filter the response by. Only users whose email matches an entry in the list are returned. | Optional |
| names | A comma-separated list of user names (full or partial) to filter the response by. Each entry is matched case-insensitively against the user's first and last name combined. | Optional |
| limit | Maximum number of users to return. Default value is 50. Set to 0 to return all users. | Optional |

**Outputs**

**Core.User.user_email** _string_

Email address of the user.

**Core.User.user_first_name** _string_

First name of the user.

**Core.User.user_last_name** _string_

Last name of the user.

**Core.User.role_name** _string_

Role name associated with the user.

**Core.User.last_logged_in** _number_

Timestamp of when the user last logged in.

**Core.User.user_type** _string_

Type of user.

**Core.User.groups** _string_

Name of user groups associated with the user, if applicable.

**Core.User.scope** _unknown_

Name of scope associated with the user, if applicable.

### getUserGroups

***

Retrieves the list of current user emails associated with one or more user groups in the environment. Use this to see who has the permissions granted to a given group.

**Required licenses**

This command is available with any Cortex XSIAM, Cortex XDR, and Cortex Cloud licenses.

**Arguments**

| Argument Name | Description | Required |
| --- | --- | --- |
| group_names | A comma-separated list of one or more user group names for which to retrieve the associated users. | Required |

**Outputs**

**Core.UserGroup.group_name** _string_

Name of the user group.

**Core.UserGroup.description** _string_

Description of the user group, if available.

**Core.UserGroup.pretty_name** _string_

Name of the user group as it appears in the management console.

**Core.UserGroup.insert_time** _number_

Timestamp of when the user group was created.

**Core.UserGroup.update_time** _number_

Timestamp of when the user group was last updated.

**Core.UserGroup.user_email** _string_

List of email addresses belonging to the users associated with the user group.

**Core.UserGroup.source** _string_

Type of user group.
