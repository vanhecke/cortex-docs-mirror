# What's new in this release

Path: Cortex XSIAM APIs > What's new in this release
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/api-release-notes
Products: cortex-xsiam
Part: 2 of 5
## Deprecation Notice: Cortex XSIAM 2.x APIs

The documentation for the Cortex XSIAM 2.x APIs has been deprecated and will no longer be maintained. Customers should use the latest Cortex Platform API documentation for ongoing development and integration activities.

The current Cortex Platform API documentation provides coverage for Cortex XSIAM 2.x functionality through direct endpoint mappings and successor APIs across Platform API services. The mappings below highlight notable API transitions where legacy Incident and Alert workflows have been consolidated into the Cases and Issues services.

### Notable API Migrations

| Legacy XSIAM 2.x API | Platform API |
| --- | --- |
| `POST /public_api/v1/incidents/get_incidents` | `POST /public_api/v1/case/search` |
| `POST /public_api/v1/incidents/update_incident` | `POST /public_api/v1/case/update/{case-id}` |
| `POST /public_api/v1/incidents/get_incident_extra_data` | `GET /public_api/v1/case/artifacts/{case-id}` |
| `POST /public_api/v1/alerts/get_alerts` | `POST /public_api/v1/issue/search` |
| `POST /public_api/v1/alerts/update_alerts` | `POST /public_api/v1/issue/{issue-id}` |
| `POST /public_api/v1/alerts/create_alert` | `POST /public_api/v1/issue` |

As part of the Cortex Platform API architecture, incident-related workflows have been migrated to the Cases service and alert-related workflows have been migrated to the Issues service.

All other Cortex XSIAM 2.x APIs are available within the current Cortex Platform API documentation, with the exception of the endpoints listed below.

### Legacy APIs Without Identified Successor APIs

The following Cortex XSIAM 2.x APIs have not been mapped to a corresponding Cortex Platform API. Customers using these APIs should evaluate their existing integrations and validate migration requirements before transitioning to the Cortex Platform APIs.

#### Alert APIs

* `POST /public_api/v1/alerts/insert_cef_alerts`
* `POST /public_api/v1/alerts/insert_parsed_alerts`
* `POST /public_api/v1/alerts/get_alerts_pcap`
* `POST /public_api/v1/alerts/get_alerts_multi_events`
* `POST /public_api/v2/alerts/get_alerts_multi_events`

#### Featured Fields APIs

* `POST /public_api/v1/featured_fields/replace_hosts`
* `POST /public_api/v1/featured_fields/replace_users`
* `POST /public_api/v1/featured_fields/replace_ip_addresses`
* `POST /public_api/v1/featured_fields/replace_ad_groups`

#### Entries APIs

* `POST /public_api/v1/entries/get`
* `POST /public_api/v1/entries/insert`

