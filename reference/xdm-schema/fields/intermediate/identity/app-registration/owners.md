# xdm.intermediate.identity.app_registration.owners
Applies to: XSIAM
src: xsiam-data-model-schema/fields/intermediate/identity/app-registration/owners

List of Azure Entra ID users who are owners of this app registration.

Datatype: Compound.AppRegistrationOwner
Dataclass: Array

## Fields

#### `xdm.intermediate.identity.app_registration.owners.id`

Description: The id of Azure Entra ID owner.
Datatype: String
Dataclass: Scalar
Examples: 92a41fdb-580a-4502-8fca-123456ggft44, 958gg84y-580a-4502-8fca-123456ggft44

#### `xdm.intermediate.identity.app_registration.owners.userPrincipalName`

Description: The User Principal Name of Azure Entra ID owner.
Datatype: String
Dataclass: Scalar
Examples: jon.doe@mycompany.com, jan.darc@mybettercompany.com
