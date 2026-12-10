---
description: >-
  Optional Cortex XSIAM XDM fields that add context to authentication stories
  for investigations and detections.
tags:
  - cortex-xsiam
---

# Optional XDM fields for authentication events

These fields aren't needed to create authentication stories, but they add context that analysts and detections use, such as why an authentication failed, which device and method were used, and where the request came from. Map the ones your logs support, after you map the fields in [XDM fields for mapping authentication events]().

## Outcome details

### xdm.event.outcome\_reason

* **Authentication Story Field**: `auth_outcome_reason_category`
* **Type**: string
* **Description**: Specifies a standardized and descriptive reason for the outcome of an authentication or access-related event. This field offers detailed context beyond a simple success or failure result and is essential for accurate risk assessment, efficient triage, and effective incident response.
* **Supported values**:
  * `user_does_not_exist`
  * `bad_credentials`
  * `account_expired_or_disabled`
  * `account_locked`
  * `failed_login`
  * `auth_policy_access_violation`
  * `mfa_failure`
  * `mfa_expired`
  * `user_reject`
  * `user_cancelled`
  * `OTHER`
  * `NOT_SPECIFIED`
* **Required action**: Explicit mapping logic is required between the raw event fields that contain outcome/error messages, such as `get_reason` and `debug_data_error_code`, and this canonical field. Mapping must normalize provider-specific strings or error codes into one of the supported values.
* **Data Model Rule example**: The following pseudocode is an example only, which must be modified to implement the logic in the correct syntax.

{% code expandable="true" collapsedlinecount="3" %}
```sql
xdm.event.outcome_reason = if(  get_reason ~= "UNKNOWN_USER",                        "user_does_not_exist",
  get_reason ~= "Login denied. No matching user",      "user_does_not_exist",
  get_reason ~= "INVALID_CREDENTIALS",                 "bad_credentials",  debugdata_errorcode ~= "1326",                       "bad_credentials",
  get_reason ~= "account is expired",                  "account_expired_or_disabled",
  get_reason ~= "USER_ACCOUNT_EXPIRE",                 "account_expired_or_disabled",  debugdata_errorcode IN ("1331", "1793"),             "account_expired_or_disabled",
  get_reason ~= "account is locked",                   "account_locked",
  get_reason ~= "LOCKED_OUT",                          "account_locked",
  get_reason ~= "Login failed",                        "failed_login",
  get_reason ~= "PASSWORD_BASED_LOGIN_DISALLOWED",     "auth_policy_access_violation",
  get_reason ~= "login denied",                        "auth_policy_access_violation",
  get_reason ~= "VERIFICATION_ERROR",                  "mfa_failure",
  get_reason ~= "DEL_AUTH_TIMEOUT",                    "mfa_expired",
  get_reason ~= "User rejected Okta push verify",      "user_reject",
  get_reason ~= "Login aborted",                       "user_cancelled",
  get_reason ~= "NOT_SPECIFIED",                       "OTHER")
```
{% endcode %}

## Authentication identity and context

### xdm.event.description

* **Authentication Story Field**: `sso_display_message`
* **Type**: string
* **Description**: Provides a human-readable summary describing the nature of the authentication event. This value is typically derived from the source system's descriptive message and is intended to offer clear context for analysts during monitoring and investigations.
* **Example values**:
  * `"A push was sent to a user for verification"`
  * `"User single sign on to app"`
  * `"Authentication of user via MFA"`

## Device and authentication method

### xdm.source.host.device.id

* **Authentication Story Field**: `agent_id`
* **Type**: string
* **Description**: This field represents the unique identifier of the device that initiated or is associated with the current authentication event.\
  \
  The value should remain consistent per device over time and be mapped from the most reliable source-specific field, such as device ID, machine ID, or equivalent. If there isn't a sufficient device ID field, the alternative will be to map the IP address that initiated the authentication (same as `xdm.source.ipv4`).

### xdm.source.host.hostname

* **Authentication Story Field**: `auth_device_name`
* **Type**: string
* **Description**: Represents the host/device name associated with the authentication event that initiated or is responsible for authentication events.

### xdm.logon.type

* **Authentication Story Field**: `auth_is_interactive`
* **Type**: string
* **Description**: Represents the type of logon associated with the authentication event, with a focus on distinguishing between interactive (user-driven) and non-interactive (system or service-based) activity. This distinction is important for behavioral analysis, risk scoring, and threat detection.
* **Common values**:
  * `XDM_CONST.LOGON_TYPE_INTERACTIVE`: Indicates a user is interactively using the machine, such as logging in through a terminal session, remote shell, or console.
  * `XDM_CONST.LOGON_TYPE_SERVICE`: Indicates a service-type logon, such as Windows service, automations, and application tokens, where the account must have the service logon privilege.

{% hint style="info" %}
**Note**

These are the most common values, but other logon types also exist. For a complete list, see [XDM\_CONST.LOGON\_TYPE](https://app.gitbook.com/s/HVBaxKOW1b6qcIQ6iMBh/consts/logon-type).
{% endhint %}

### xdm.event.operation.sub\_type

* **Authentication Story Field**: `auth_method`
* **Type**: string
* **Description**: Specifies the authentication method or factor used in the event, such as a password, SMS code, authenticator app, or hardware token.
* **Required action**: You must define explicit mapping logic between the raw field in the source log that contains the authentication method information, such as `authMethod`, `authenticationFlow.type`, and `factorUsed`, and this XDM field.\
  \
  This mapping should translate raw values into one of the supported values listed below.
* **Data Model Rule example**: The following pseudocode is an example only, which must be modified to implement the logic in the correct syntax.

{% code expandable="true" collapsedlinecount="3" %}
```sql
if(lowercase_auth_method = "password",       "password",
   lowercase_auth_method = "otp_sms",        "sms",
   lowercase_auth_method = "push",           "application",
   lowercase_auth_method = "yubikey",        "hardware_token",
   lowercase_auth_method = "trusted_device", "trusted_login",
   lowercase_auth_method = "sso",            "Generic SSO",
   lowercase_auth_method = "email",          "email",
   lowercase_auth_method = "voice",          "voice",
   lowercase_auth_method = null,             null,   to_string(lowercase_auth_method))
```
{% endcode %}

* **Supported values (per applicable event type)**:
  * `hardware_token`: Physical device-based authentication, such as RSA token or YubiKey.
  * `password`: Standard password-based login.
  * `application`: Action approved via an authenticator app, such as push notification.
  * `email`: Verification through email link or one-time code.
  * `sms`: SMS-based one-time password (OTP) or verification.
  * `voice`: Verification via voice call.
  * `trusted_login`: Login from a known or previously trusted device.
  * `Generic SSO`: Federated authentication using a standard single sign-on provider.
  * `null`: No sub-type specified or not applicable.

## User identity attributes

### xdm.source.user.identifier

* **Authentication Story Field**: `auth_identity_id`
* **Type**: string
* **Description**: This field should contain a unique and consistent identifier for the user associated with the event.
* **Example values**:
  * `a1b2c3d4-e5f6-7890-ab12-3456789cdef0`: Directory object GUID, such as Azure AD object ID.
  * `S-1-5-21-3623811015-3361044348-30300820-1013`: Windows Security Identifier (SID).
* **Best Practice**: Populate with the most persistent and canonical user identifier available from the identity source.

### xdm.source.user.username

* **Authentication Story Field**: `auth_identity_display_name`
* **Type**: string
* **Description**: User Display Name Field. This field should contain the user's name in a human-readable format, typically including the first and last name, such as John Smith.

### xdm.source.user.user\_type

* **Authentication Story Field**: `auth_normalized_user.identity_type`
* **Type**: string
* **Description**: Indicates the type of identity associated with the authentication event. Defines the operational account class.
* **Supported values (Constants)**:
  * `XDM_CONST.USER_TYPE_REGULAR ("USER")`: Standard interactive user account (\~90% of events).
  * `XDM_CONST.USER_TYPE_SERVICE_ACCOUNT ("SERVICE ACCOUNT")`: Accounts used by programs (such as `svc_<prefix>`).
  * `XDM_CONST.USER_TYPE_MACHINE_ACCOUNT ("MACHINE ACCOUNT")`: Computer or host accounts.
* **Example mapping logic**: The following pseudocode is an example only, which must be modified to implement the logic in the correct syntax.

{% code expandable="true" collapsedlinecount="3" %}
```sql
if(actor_type in("User"), XDM_CONST.USER_TYPE_REGULAR, actor_type
 in("SystemPrincipal"),
 XDM_CONST.USER_TYPE_SERVICE_ACCOUNT,actor_type in("IP address"),
 XDM_CONST.USER_TYPE_MACHINE_ACCOUNT, to_string(actor_type))
```
{% endcode %}

{% hint style="info" %}
**Note**

For more information, see [XDM\_CONST.USER\_TYPE](https://app.gitbook.com/s/HVBaxKOW1b6qcIQ6iMBh/consts/user-type).
{% endhint %}

### xdm.auth.privilege.level

* **Authentication Story Field**: `auth_normalized_user.privilege_level`
* **Type**: string
* **Description**: Represents the privilege level or role of the user during the authentication event, such as admin, user, or guest. Used to assess risk and impact. Should reflect a canonical privilege level.
* **Supported values (Constants)**:
  * `XDM_CONST.PRIVILEGE_LEVEL_GUEST`
  * `XDM_CONST.PRIVILEGE_LEVEL_USER`
  * `XDM_CONST.PRIVILEGE_LEVEL_ADMIN`
  * `XDM_CONST.PRIVILEGE_LEVEL_SYSTEM`
* **Example mapping logic**: The following pseudocode is an example only, which must be modified to implement the logic in the correct syntax.

{% code expandable="true" collapsedlinecount="3" %}
```sql
if(lowercase_user_type = "user", XDM_CONST.PRIVILEGE_LEVEL_USER,
 lowercase_user_type = "guest", XDM_CONST.PRIVILEGE_LEVEL_GUEST,
 lowercase_user_type = "admin", XDM_CONST.PRIVILEGE_LEVEL_ADMIN,
 lowercase_user_type = "system", XDM_CONST.PRIVILEGE_LEVEL_SYSTEM,
 lowercase_user_type = null, null, to_string(lowercase_user_type))
```
{% endcode %}

{% hint style="info" %}
**Note**

For more information, see [XDM\_CONST.PRIVILEGE\_LEVEL](https://app.gitbook.com/s/HVBaxKOW1b6qcIQ6iMBh/consts/privilege-level).
{% endhint %}

## Target and session context

{% hint style="info" %}
**Note**

`xdm.target.resource.name` is required for out-of-the-box detections, so it's listed with the mandatory fields. See [Recommended field for detections](..#recommended-field-for-detections).
{% endhint %}

### xdm.target.resource.id

* **Authentication Story Field**: `auth_target_id`
* **Type**: string
* **Description**: Represents the unique identifier of the accessed resource or application during the authentication event, such as application ID or internal resource ID.

### xdm.source.user.agent

* **Authentication Story Field**: `action_user_agent`
* **Type**: string
* **Description**: Captures the full user-agent string from the client initiating the authentication request. Typically includes information about the browser, operating system, device type, and version details.
* **Example values**: `"Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/123.0.6312.86 Safari/537.36"`

### xdm.network.session\_id

* **Authentication Story Field**: `sso_debug_data.session_id`
* **Type**: string
* **Description**: Represents the session identifier associated with the user interaction. This value is typically issued by the application or identity platform and is used to group multiple related actions or requests made by the same user or device within a defined time window, commonly referred to as a session.\
  \
  These can include login, token refresh, or other events that occur as part of a continuous authenticated interaction.
* **Example use cases**:
  * Tracking session duration
  * Linking session start and end events
  * Grouping multiple MFA prompts within a single login session

## Source location

### xdm.source.location.city

* **Authentication Story Field**: `action_location.city`
* **Type**: string
* **Description**: Represents the city associated with the source IP address.

### xdm.source.location.country

* **Authentication Story Field**: `action_location.country`
* **Type**: string
* **Description**: Identifies the country where the authentication request originated, based on the source IP address.
* **Example values**: `"US"`, `"IL"`, `"DE"`, `"FRANCE"`

### xdm.source.location.region

* **Authentication Story Field**: `action_location.region`
* **Type**: string
* **Description**: Captures the region, province, or state associated with the source IP address.
* **Example values**: `"California"`, `"Bavaria"`, `"Tel Aviv"`

### xdm.source.location.latitude

* **Authentication Story Field**: `action_location.latitude`
* **Type**: float
* **Description**: Represents the latitude coordinate of the source IP address's estimated physical location.
* **Example values**: `40.7128`, `48.8566`

### xdm.source.location.longitude

* **Authentication Story Field**: `action_location.longitude`
* **Type**: float
* **Description**: Represents the longitude coordinate of the source IP address's estimated physical location.

### xdm.source.location.continent

* **Authentication Story Field**: `action_location.continent`
* **Type**: string
* **Description**: Indicates the continent associated with the source IP's location, such as Europe, Asia, or North America.

### xdm.source.location.timezone

* **Authentication Story Field**: `action_location.timezone`
* **Type**: string
* **Description**: The time zone of the source IP's location. This enables time-based correlation between user activity and local context.
* **Example values**: `"Asia/Jerusalem"`, `"America/New_York"`, `"UTC"`

## Client device and operating system

### xdm.source.host.device.category

* **Authentication Story Field**: `auth_client_type`
* **Type**: string
* **Description**: Represents the category of the device or client that initiated the event.
* **Supported values**:
  * `"Computer"`: A desktop or laptop device.
  * `"Mobile"`: A mobile phone or smartphone.
  * `"IOT"`: An Internet of Things device, such as smart TV or smart speaker.
  * `"Tablet"`: A tablet computing device.

### xdm.source.application.name

* **Authentication Story Field**: `agent_extra_data.browser`
* **Type**: string
* **Description**: Represents browser vendor used during the authentication event.
* **Example values**: `"Chrome"`, `"Firefox"`, `"Safari"`, `"Edge"`

### xdm.source.application.version

* **Authentication Story Field**: `agent_extra_data.browser_version`
* **Type**: string
* **Description**: Represents the version of the browser used during the authentication event.
* **Example values**: `"Chrome 113"`, `"Firefox 102"`, `"Safari 16.3"`

### xdm.source.host.os.family

* **Authentication Story Field**: `agent_os_type`
* **Type**: string
* **Description**: Provides a normalized, high-level abstraction of the operating system associated with the source host. This field enables consistent behavior across different data sources.
* **Required action**: You must explicitly define a mapping logic between the raw field in the original data source that contains the OS information, such as `device.os_name`, and normalize into the XDM field.
* **Common values (Constants)**:
  * `XDM_CONST.OS_FAMILY_WINDOWS`
  * `XDM_CONST.OS_FAMILY_MACOS`
  * `XDM_CONST.OS_FAMILY_LINUX`
  * `XDM_CONST.OS_FAMILY_ANDROID`
  * `XDM_CONST.OS_FAMILY_IOS`

{% hint style="info" %}
**Note**

For more information, see [XDM\_CONST.OS\_FAMILY](https://app.gitbook.com/s/HVBaxKOW1b6qcIQ6iMBh/consts/os-family).
{% endhint %}

* **Example mapping logic**: The following pseudocode is an example only, which must be modified to implement the logic in the correct syntax.

{% code expandable="true" collapsedlinecount="3" %}
```sql
if raw_event.host_os contains "windows"      → XDM_CONST.OS_FAMILY_WINDOWS  
if raw_event.host_os contains "mac"          → XDM_CONST.OS_FAMILY_MACOS  
if raw_event.host_os contains "linux"        → XDM_CONST.OS_FAMILY_LINUX  
if raw_event.host_os contains "android"      → XDM_CONST.OS_FAMILY_ANDROID  
if raw_event.host_os contains "ios"          → XDM_CONST.OS_FAMILY_IOS  
```
{% endcode %}

* **Data Model Rule example logic**:

```sql
 if(os contains "windows", XDM_CONST.OS_FAMILY_WINDOWS, os contains "mac", XDM_CONST.OS_FAMILY_MACOS, ...)
```

### xdm.source.host.os

* **Authentication Story Field**: `agent_os_sub_type`
* **Type**: string
* **Description**: This field captures the raw operating system information reported by the source host's telemetry.
* **Example values**: `"Microsoft Windows NT 10.0"`, `"Microsoft Windows NT 6.1 (Windows 7)"`, `"Darwin Kernel Version 20.6.0"`

## Time and request correlation

### xdm.session.context.id

* **Authentication Story Field**: `auth_correlation_id`
* **Type**: string
* **Description**: Represents a correlation ID tied to a single authentication or access-related request. This ID is generated by the identity provider, such as Azure AD or Okta, and used to link events belonging to a single logical transaction, such as an SSO login flow or token issuance.
* **Example values**: `"25423545-6364-5423-3232-42343760"`

{% hint style="info" %}
**Note**

`xdm.network.session_id` aggregates multiple user actions within a broader session window, while `xdm.session.context.id` correlates events that belong to a single authentication request or transaction.
{% endhint %}

### xdm.time

* **Authentication Story Field**: `generatedTime`
* **Type**: timestamp
* **Description**: Represents the timestamp of when the event occurred. This field is essential for event sequencing and correlation. This field is mapped automatically, so you don't need to map it in your Data Model Rule.
* **Example values**:

```
- "2025-05-26T14:45:32Z" (UTC format ISO 8601)
- "2025-05-26T14:45:32.123Z" (UTC with millisecond precision)
- "2025-05-26 14:45:32" (Standard datetime format non-ISO)
```
