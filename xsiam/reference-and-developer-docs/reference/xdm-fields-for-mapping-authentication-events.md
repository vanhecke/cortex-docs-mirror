---
description: >-
  Map authentication events to Cortex XSIAM XDM fields for normalized identity
  data and authentication stories.
tags:
  - cortex-xsiam
---

# XDM fields for mapping authentication events

Use this reference when you write Data Model Rules to map authentication logs from custom or third-party sources to the Cortex Data Model (XDM). Cortex XSIAM creates authentication stories for XDM identity data only when every mandatory field on this page is mapped.

For each field, this page lists the corresponding **Authentication Story** field, the data type, and how to map it. Optional fields add context for investigations and detections, and are listed in [Optional XDM fields for authentication events](xdm-fields-for-mapping-authentication-events/optional-xdm-fields-for-authentication-events).

{% hint style="info" %}
**Note**

* For more information on the entire Cortex Data model (XDM) schema, see [Cortex XSIAM Data Model Schema](https://cortex-docs.paloaltonetworks.com/xsiam-data-model-schema).
* For technical conventions and implementation logic for complex authentication scenarios, see [Authentication mapping: Advanced classification and deep dives](xdm-fields-for-mapping-authentication-events/authentication-mapping-advanced-classification-and-deep-dives).
{% endhint %}

## Mandatory fields

Map all of the following fields. If the log has no matching value, use the fallback listed in the table.

| XDM field                       | Authentication Story field | Type           | Required value or fallback                        |
| ------------------------------- | -------------------------- | -------------- | ------------------------------------------------- |
| `xdm.source.port`               | `action_local_port`        | integer        | `to_integer(0)`                                   |
| `xdm.target.ipv4`               | `action_remote_ip`         | string         | `""`                                              |
| `xdm.target.port`               | `action_remote_port`       | integer        | `to_integer(0)`                                   |
| `xdm.network.ip_protocol`       | `action_network_protocol`  | integer (enum) | An `XDM_CONST.IP_PROTOCOL_*` value                |
| `xdm.event.type`                | `dfe_labels`, `event_type` | string         | Must contain `"authentication"`                   |
| `xdm.event.tags`                | `dfe_labels`               | array\<string> | Must contain `XDM_CONST.EVENT_TAG_AUTHENTICATION` |
| `xdm.source.ipv4`               | `action_local_ip`          | string         | No fallback: map a real value                     |
| `xdm.event.operation`           | `event_sub_type`           | string         | Leave unmapped if unclear or for logouts          |
| `xdm.event.original_event_type` | `sso_event_type`           | string         | Raw event name from the log                       |
| `xdm.auth.service`              | `auth_service`             | string         | `IDP`, `SP`, or `Universal`                       |
| `xdm.event.outcome`             | `auth_outcome`             | string (enum)  | Conclusive events only                            |
| `xdm.source.user.upn`           | `auth_identity`            | string         | Synthesize a UPN from the username                |

### xdm.source.port

* **Authentication Story Field**: `action_local_port`
* **Type**: integer
* **Implementation**: Map the real value; otherwise `to_integer(0)`.
* **Data Model Rule example**:

```sql
xdm.source.port = to_integer(0)
```

### xdm.target.ipv4

* **Authentication Story Field**: `action_remote_ip`
* **Type**: string
* **Description**: The IPv4 address of the target the user authenticated to.

{% hint style="info" %}
**Note**

Map this field from a raw log field, not a static string or a list. If there is no relevant field to map to the target IP, populate this field with an empty string (`""`).
{% endhint %}

* **Data Model Rule example**:

```sql
xdm.target.ipv4 = ""
```

### xdm.target.port

* **Authentication Story Field**: `action_remote_port`
* **Type**: integer
* **Implementation**: Map the real value; otherwise `to_integer(0)`.
* **Data Model Rule example**:

```sql
xdm.target.port = to_integer(0)
```

### xdm.network.ip\_protocol

* **Authentication Story Field**: `action_network_protocol`
* **Type**: integer (enum)
* **Supported values**: See the full list of options for this enum in the [XDM IP Protocol documentation](https://cortex-docs.paloaltonetworks.com/xsiam-data-model-schema/consts/ip-protocol).
* **Data Model Rule example**:

```sql
xdm.network.ip_protocol = XDM_CONST.IP_PROTOCOL_TCP
```

### xdm.event.type

* **Authentication Story Field**: `dfe_labels` and `event_type`
* **Type**: string
* **Description**: Represents events related to authentication activity, such as login attempts, SSO sessions, and MFA challenges.
* **Required Value**: Must resolve to a value that contains `"authentication"`.
* **Data Model Rule example**:

{% code expandable="true" collapsedlinecount="3" %}
```sql
xdm.event.type = if(eventType in ("user.authentication.sso", "user.session.start", "user.mfa.okta_verify.deny_push", "user.mfa.factor.update", "user.authentication.auth_via_mfa", "user.authentication.auth_via_AD_agent", "user.authentication.verify", "user.authentication.auth_via_radius", "user.authentication.auth_via_richclient", "system.push.send_factor_verify_push"), "authentication", "")
```
{% endcode %}

### xdm.event.tags

* **Authentication Story Field**: `dfe_labels`
* **Type**: array\<string>
* **Description**: Represents events related to authentication activity, such as login attempts, SSO sessions, and MFA challenges.
* **Required Value**: Must contain `XDM_CONST.EVENT_TAG_AUTHENTICATION`.
* **Data Model Rule example**:

```sql
xdm.event.tags = arraycreate(XDM_CONST.EVENT_TAG_AUTHENTICATION)
```

### xdm.source.ipv4

* **Authentication Story Field**: `action_local_ip`
* **Type**: string
* **Description**: Represents the external IPv4 address from which the user authenticated. This is the IP address observed by the identity provider or SaaS system when the authentication request was processed. It typically reflects the user’s public-facing network location, such as their home IP, office gateway, or VPN egress point.

{% hint style="info" %}
**Note**

Do not map a static string, list, or empty string. You must map this field from the raw log field that best represents the actual source IP used in the authentication attempt. In cases where multiple IP fields are available, such as `client_ip`, `source_ip`, and `original_client_ip`, choose the field that captures the IP address from which the user initially triggered the authentication request - before any processing by proxies or intermediate systems.
{% endhint %}

### xdm.event.operation

* **Authentication Story Field**: `event_sub_type`
* **Type**: string
* **Description**: This field describes the type of authentication flow, such as a regular login or a multi-factor authentication (MFA) event. It helps standardize different event types from various sources into clear categories - making detection logic easier to build, understand, and reuse across systems.
* **Supported values**:
  * `XDM_CONST.OPERATION_TYPE_AUTH_LOGIN`: Login using only a password.
  * `XDM_CONST.OPERATION_TYPE_AUTH_MFA`: Login that involves multi-factor authentication.
  * `XDM_CONST.OPERATION_TYPE_AUDIT`: Authorization, accounting, or policy evaluation.
* **Data Model Rule example**: The following pseudocode is an example only, which must be modified to implement the logic in the correct syntax by the mapped data source to different event types.

{% code expandable="true" collapsedlinecount="3" %}
```sql
xdm.event.operation =
   if eventType IN ("authentication", "oauth2", "mfa", "mfa_challenge", "mfa_verify")
      then XDM_CONST.OPERATION_TYPE_AUTH_MFA
   else if eventType IN ("session", "access_request", "iwa", "ldap")
      then XDM_CONST.OPERATION_TYPE_AUTH_LOGIN
   else if is_null(eventType)
      then null
   else to_string(eventType)
```
{% endcode %}

{% hint style="info" %}
**Note**

There is no neutral member. Never blind-default to login; if the kind is genuinely unclear, leave the field unmapped. For logouts, leave this field unset to ensure logout events do not incorrectly inflate login metrics.
{% endhint %}

### xdm.event.original\_event\_type

* **Authentication Story Field**: `sso_event_type`
* **Type**: string
* **Description**: This field captures the original name or label of the event as it appears in the raw log source. It serves as a direct reflection of the source-specific event type and is essential for maintaining source context.
* **Example values**:
  * `user.authentication.sso` _(Okta – SSO authentication event)_
  * `user.mfa.okta_verify.push.deny` _(Okta – MFA denied)_
  * `user.session.start` _(Okta – Session initiated)_
  * `microsoft.login.success` _(Azure AD – Successful login)_
  * `microsoft.mfa.challenge.fail` _(Azure AD – MFA failure)_
  * `google.sign_in.challenge` _(Google Workspace – Sign-in challenged)_
  * `user.lockout` _(Generic – Account locked due to failed attempts)_

### xdm.auth.service

* **Authentication Story Field**: `auth_service`
* **Type**: string
* **Description**: This field defines the **role** the system played in the authentication flow for this specific record, such as identity provider or relying party, and should reflect event-specific context.
* **Supported values**:
  * **IDP**: Use when the system validates the credential (such as Okta, Entra ID, Domain Controller).
  * **SP**: Use when the system initiates the request and relies on another to validate (such as a relying-party app consuming SSO).
  * **Universal**: Use when the source is NOT a known IdP provider (such as local accounts, TACACS+, RADIUS, device SSH).
* **Data Model Rule example for Okta**:

```sql
if(eventType = "user.authentication.auth_via_AD_agent", "IDP",
 eventType = "user.authentication.auth_via_radius", "IDP", ..., eventType = "user.authentication.sso", "SP", null)
```

{% hint style="info" %}
**Note**

Mapping should be done per event type. The same system could be an IDP in one event and an SP in another. NEVER use a service or protocol name like "Kerberos", "SSH", or "Login" in this field.
{% endhint %}

### xdm.event.outcome

* **Authentication Story Field**: `auth_outcome`
* **Type**: string (enum)
* **Description**: Specifies the final result of the authentication attempt. Use values such as `OUTCOME_SUCCESS` or `OUTCOME_FAILURE` only for events that definitively represent the conclusion of the authentication process, such as when access is explicitly granted or denied. Avoid assigning these values to intermediate steps that don’t reflect the outcome.
* **Supported values**:
  * `XDM_CONST.OUTCOME_SUCCESS`
  * `XDM_CONST.OUTCOME_FAILED`

{% hint style="info" %}
**Note**

For more information on the event outcome constants in the Cortex Data Model, see [XDM\_CONST.OUTCOME](https://cortex-docs.paloaltonetworks.com/xsiam-data-model-schema/consts/outcome).
{% endhint %}

* **Data Model Rule example logic**:

```sql
if(res ~= "[Ss]uccess" OR res = "sent",
 XDM_CONST.OUTCOME_SUCCESS, res ~= "fail",
 XDM_CONST.OUTCOME_FAILED)
```

{% hint style="info" %}
**Note**

Base the outcome on a conclusive event type that reflects the true end state of the authentication flow. This is critical for the effectiveness of detection rules: incorrect derivation can lead to missed detections or false positives.
{% endhint %}

### xdm.source.user.upn

* **Authentication Story Field**: `auth_identity`
* **Type**: string
* **Description**: Represents the user identity associated with the authentication or access event. This field must be populated using the User Principal Name (UPN) format. It cannot be left empty.\
  \
  Using UPN as a normalized identity format ensures consistency across diverse identity providers, such as Azure AD, Okta, and on-prem AD, and authentication flows. It plays a central role in correlating activity across logs, enriching detections, and building an accurate authentication story across systems.
* **Example value**: `jane.doe@company.com`
* **Data Model Rule implementation**: If the raw identity is a bare username, synthesize the UPN format: `if(tmp_username contains "@", tmp_username, tmp_username != null, concat(tmp_username, "@localhost"))`.

## Recommended field for detections

This field isn't needed to create authentication stories, but out-of-the-box detections require it. Map it whenever the log identifies what the user authenticated to.

### xdm.target.resource.name

* **Authentication Story Field**: `auth_target`
* **Type**: string
* **Description**: Provides the readable name of the resource or application accessed during the event: the device, application, or service the principal is authenticating to. This should reflect the logical service or platform the user interacted with.
* **Example values**: `"Exchange"`, `"SharePoint"`, `"ServiceNow"`, `"HR Portal"`, `"Okta Admin Portal"`

{% hint style="info" %}
**Note**

Set this field **IN ADDITION** to type-specific target fields. **NEVER pad this field.** If the record genuinely has no target, let it resolve to null.
{% endhint %}
