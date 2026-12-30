# Phase 2: Platform Identity and Base Role

Path: Azure Manual Onboarding Guide > Azure Manual Onboarding: Management group or tenant scope > Phase 2: Platform Identity and Base Role
Source: https://cortex-docs.paloaltonetworks.com/microsoft-azure-manual-onboarding/readme/azure-manual-onboarding-management-group-or-tenant-scope/phase-2-platform-identity-and-base-role
Products: cortex-cloud
Part: 2 of 4
### 2.1 Grant Microsoft Graph API application permission to the Cortex service principal

Required for tenant root management group only. Skip this section entirely for management group onboarding.

Microsoft Graph API application permissions are required exclusively for tenant root management group onboarding. These permissions allow Cortex to inventory Microsoft Entra ID resources like users, groups, role assignments, sign-in policies, and audit logs. They are not required if you are onboarding at a specific management group scope.

| Permission | Purpose | App Role ID | Cloud Env |
| --- | --- | --- | --- |
| `Domain.Read.All` | Read domains | `dbb9058a-0e50-45d7-ae91-66909b5d4664` | All |
| `IdentityProvider.Read.All` | Read identity providers | `e321f0bb-e7f7-481e-bb28-e3b0b32d4bd0` | All |
| `Organization.Read.All` | Read organization information | `498476ce-e0fe-48b0-b801-37ba7e2685c6` | All |
| `EntitlementManagement.Read.All` | Read all entitlement management resources | `c74fd47d-ed3c-45c3-9a9e-b8676de685d2` | All |
| `User.Read.All` | Read all users' full profiles | `df021288-bdef-4463-88db-98f22de89214` | All |
| `Policy.Read.AuthenticationMethod` | Read authentication method policies | `8e3bc81b-d2f3-4b7b-838c-32c88218d2f0` | All |
| `GroupMember.Read.All` | Read all group memberships | `98830695-27a2-44f7-8c18-0c3ebc9698f6` | All |
| `RoleManagement.Read.All` | Read role management data for all RBAC providers | `c7fbd983-d9aa-4fa7-84b8-17382c103bc4` | All |
| `Group.Read.All` | Read all groups | `5b567255-7703-4780-807c-7be8301ae99b` | All |
| `AuditLog.Read.All` | Read all audit log data | `b0afded3-3588-46d8-8b3d-9842eff778da` | All |
| `Policy.Read.All` | Read your organization's policies | `246dd0d5-5bd0-4def-940b-0421030a5b68` | All |
| `Directory.Read.All` | Read directory data | `7ab1d382-f21e-4acd-a863-ba3e13f7da61` | All |
| `RoleAssignmentSchedule.Read.Directory` | Read all active role assignments and role schedules for your directory | `d5fe8ce8-684c-4c83-a52c-46e882ce4be1` | Commercial-only |

For Azure Government, omit the last row

```bash
# REQUIRED: set the real Cortex service principal object ID before running the loop
export CORTEX_OBJECT_ID="<CORTEX_OBJECT_ID>"

# Resolve the Microsoft Graph SP once (well-known app ID, present in every tenant)
GRAPH_SP_ID=$(az ad sp show --id 00000003-0000-0000-c000-000000000000 --query id -o tsv)
echo "GRAPH_SP_ID=${GRAPH_SP_ID}"
echo "CORTEX_OBJECT_ID=${CORTEX_OBJECT_ID}"

# Permissions to grant (by human-readable Graph appRole `value`)
COMMON_PERMS=(
  "Domain.Read.All"
  "IdentityProvider.Read.All"
  "Organization.Read.All"
  "EntitlementManagement.Read.All"
  "User.Read.All"
  "Policy.Read.AuthenticationMethod"
  "GroupMember.Read.All"
  "RoleManagement.Read.All"
  "Group.Read.All"
  "AuditLog.Read.All"
  "Policy.Read.All"
  "Directory.Read.All"
)

# Commercial-only: skip on Azure Government
PUBLIC_ONLY_PERMS=(
  "RoleAssignmentSchedule.Read.Directory"
)

# Combine. On Azure Government, leave PUBLIC_ONLY_PERMS out of the union.
PERMS=("${COMMON_PERMS[@]}" "${PUBLIC_ONLY_PERMS[@]}")

for PERM in "${PERMS[@]}"; do
  # Resolve the appRole ID for this permission by name
  ROLE_ID=$(az ad sp show --id 00000003-0000-0000-c000-000000000000     --query "appRoles[?value=='${PERM}'].id | [0]" -o tsv)

  if [ -z "${ROLE_ID}" ] || [ "${ROLE_ID}" = "None" ]; then
    echo "MISSING in this cloud: ${PERM}"
    continue
  fi

  BODY=$(printf '{"principalId": "%s", "resourceId": "%s", "appRoleId": "%s"}'     "${CORTEX_OBJECT_ID}" "${GRAPH_SP_ID}" "${ROLE_ID}")

  OUT=$(az rest --method post     --uri "https://graph.microsoft.com/v1.0/servicePrincipals/${CORTEX_OBJECT_ID}/appRoleAssignments"     --headers "Content-Type=application/json"     --body "${BODY}" 2>&1)
  RC=$?

  if [ $RC -eq 0 ]; then
    echo "granted: ${PERM}"
  elif echo "${OUT}" | grep -q "Permission being assigned already exists"; then
    echo "exists: ${PERM}"
  else
    echo "FAILED: ${PERM}"
    echo " -> ${OUT}"
  fi
done
```

Where: `<CORTEX_OBJECT_ID>` is the Cortex service principal object ID in your tenant

#### 2.1.2 Verify the assigned Microsoft Graph permissions

Run the following to list the assigned Microsoft Graph permissions and validate that the permissions have all been assigned:

```bash
az rest --method get   --uri "https://graph.microsoft.com/v1.0/servicePrincipals/${CORTEX_OBJECT_ID}/appRoleAssignments?\$select=appRoleId,resourceDisplayName"   --query "value[?resourceDisplayName=='Microsoft Graph'].appRoleId" -o tsv |
  while read RID; do
    az ad sp show --id 00000003-0000-0000-c000-000000000000       --query "appRoles[?id=='${RID}'].value | [0]" -o tsv
  done | sort
```

### 2.2 Create the Cortex-Platform-Base custom role (required)

**Module:** Assets Discovery

The Cortex-Platform-Base custom role combines wide-read access and specific control-plane action permissions that Cortex needs for inventory, discovery, networking, and configuration retrieval.

