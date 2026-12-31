# xdm.source.user.idp
Applies to: XSIAM
src: xsiam-data-model-schema/fields/source/user/idp

The user who initiated the activity.

Datatype: Compound.Idp
Dataclass: Compound

## Fields

#### `xdm.source.user.idp.provider`

Description: The identity provider
Datatype: [`XDM_CONST.IDENTITY_PROVIDER`](../../../consts/identity-provider.md)
Dataclass: Scalar
Examples: XDM\_CONST.IDENTITY\_PROVIDER\_OKTA, XDM\_CONST.IDENTITY\_PROVIDER\_AWS\_IDENTITY\_CENTER, XDM\_CONST.IDENTITY\_PROVIDER\_AZURE\_ACTIVE\_DIRECTORY
