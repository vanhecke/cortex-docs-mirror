# Reference A: Create a Bitbucket Data Center PAT
> Create a Personal Access Token for Bitbucket Data Center integration.
Applies to: APPSEC
src: application-security/application-security/onboard-data-sources/onboard-version-control-systems/bitbucket-data-center/reference-a-create-a-bitbucket-data-center-pat

## Reference A: Create a Bitbucket Data Center PAT

Create a properly scoped Personal Access Token (PAT) for this integration.

**Note:**
Refer to the [Bitbucket documentation](https://confluence.atlassian.com/bitbucketserver072/personal-access-tokens-1005335924.html) for PAT details.

1. Navigate to **Bitbucket Server** → **Manage account** → **Account settings** → **Personal access tokens**.
2. Enter a token name.
3. Select the **Permissions** scope:
   * **Projects**: Administrator permissions.
   * **Repositories**: Administrator permissions.
4. Select **Expire automatically**.
5. Select **Create**.
6. Copy the generated token.

**Note:**
Repository permissions must match or exceed project permissions. An expiration requires token rotation before expiry.
