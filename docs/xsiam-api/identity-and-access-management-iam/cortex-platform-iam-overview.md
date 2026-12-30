# Cortex Platform IAM Overview

Path: Cortex XSIAM APIs > Identity and Access Management (IAM) > Cortex Platform IAM Overview
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/identity-and-access-management-iam/cortex-platform-iam-overview
Source: https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/cortex-platform-identity-and-access-management-iam/iam-overview
Source: https://cortex-docs.paloaltonetworks.com/xdr-api/identity-and-access-management-iam/cortex-platform-iam-overview
Applies to: Cortex XSIAM, Cortex Cloud, Cortex XDR
Products: cortex-xsiam

Identity and Access Management (IAM) APIs for the Cortex platform. These APIs enable programmatic management of roles, user groups, users, API keys, scope-based access control (SBAC) configurations, and access to objects. With these endpoints, you can create, read, update, and delete IAM entities, manage permissions and access controls, configure security scopes for users, groups, and API keys, and control who can access individual objects.

> **Note:** These APIs are intended to be accessed via API keys. Except for the Objects APIs, the API key must have the RBAC permission `access_management_view` for list and read operations, and `access_management_action` for create, edit, and delete operations. The Objects APIs have their own permission requirements; see [Objects](#objects).

## Objects

Use the Objects APIs to manage who can access individual objects, such as dashboards, report templates, scripts, playbooks, and saved queries. You can get the access settings of an object, make it public or restricted, grant, change, or revoke the access of principals, and transfer ownership. For details on how object access works, see Manage access to objects.

These APIs refer to two different kinds of API key:

* **The calling API key**: The API key that you use to authenticate the request. Its role and permissions determine which operations you can perform.
* **An API key principal**: An API key that is granted access to an object, alongside users and user groups. In requests and responses, an API key principal has the principal type `API Key`.

The calling API key needs the following permissions:

| Operation | Required permission |
| --- | --- |
| Get the access settings of an object | Permission to share the object |
| Set the general access of an object | The **Access Management** permission (`access_management_action`), and permission to view the object and change its general access |
| Grant, change, or revoke access to an object | Permission to view and share the object |
| Change the owner of an object | An administrator role |

Unlike the other IAM APIs, the Objects APIs use the `/public_api/v1/object/` path prefix and return their results in a `reply` object.
