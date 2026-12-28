---
description: Create a Personal Access Token for Bitbucket Data Center integration.
tags:
  - cortex-cloud
  - appsec
---

# Reference A: Create a Bitbucket Data Center PAT

## Reference A: Create a Bitbucket Data Center PAT

Create a properly scoped Personal Access Token (PAT) for this integration.

{% hint style="info" %}
Refer to the [Bitbucket documentation](https://confluence.atlassian.com/bitbucketserver072/personal-access-tokens-1005335924.html) for PAT details.
{% endhint %}

1. Navigate to **Bitbucket Server** → **Manage account** → **Account settings** → **Personal access tokens**.
2. Enter a token name.
3. Select the **Permissions** scope:
   * **Projects**: Administrator permissions.
   * **Repositories**: Administrator permissions.
4. Select **Expire automatically**.
5. Select **Create**.
6. Copy the generated token.

{% hint style="info" %}
Repository permissions must match or exceed project permissions. An expiration requires token rotation before expiry.
{% endhint %}
