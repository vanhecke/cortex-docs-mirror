---
description: Rotate, adjust, or decommission registered signing keys.
tags:
  - cortex-cloud
  - appsec
---

# Step 2: Key maintenance and lifecycle

Manage, adjust, rotate, or decommission existing keys already registered in your Cortex tenant. **Frequency**: Ongoing or scheduled maintenance (such as every 90 days or upon credential event)

#### Step 2.1: View key metadata and status

Retrieve the details, rotation schedule, and operational status (active, rotation-due, expired) of a registered key.

{% tabs %}
{% tab title="✅ Option A: UI (tenant)" %}
Open the table under **Settings > Configuration > Supply Chain Security > Attestation** to inspect key details, statuses, and rotation schedules.
{% endtab %}

{% tab title="✅ Option B: API (programmatic)" %}
Query a specific key's metadata registered in Step 1.5:

```bash
curl -s "$BASE/public-key/get?publicKeyName=my-cosign-key" \
  -H "Authorization: $CORTEX_API_KEY" \
  -H "x-xdr-auth-id: $CORTEX_API_KEY_ID"
```

**Result**: `get` is the only endpoint that returns the key material itself, alongside the metadata. Use `/public-key/list` for metadata across all keys without the key material.
{% endtab %}

{% tab title="✅ Option C: CLI (CortexCLI)" %}
Query the key JSON manifest directly:

```bash
cortexcli attest view-keys --public-key-name my-cosign-key
```

**Note**: The command returns one of four statuses for your key: **active**, **rotation-due** **(less than 7 days remaining)**, **expired**, or **deleted**.
{% endtab %}
{% endtabs %}

#### Step 2.2: Modify rotation reminder interval

Adjust the rotation reminder interval for a key without changing the registered public key material.

{% tabs %}
{% tab title="✅ Option A: UI (tenant)" %}
1. Go to **Settings > Configurations > Supply Chain Security > Attestation**.
2. Select the row action menu next to your target key, and right-click to select **Edit/Update**.
3. Change the rotation days input field and save.
{% endtab %}

{% tab title="✅ Option B: API (programmatic)" %}
Submit a **POST** request with the updated rotation parameters:

```bash
curl -s -X POST "$BASE/public-key/update?publicKeyName=my-cosign-key" \
  -H "Authorization: $CORTEX_API_KEY" \
  -H "x-xdr-auth-id: $CORTEX_API_KEY_ID" \
  -H "Content-Type: application/json" \
  -d '{ "rotation": { "policyDays": 30 } }'
```
{% endtab %}

{% tab title="✅ Option C: CLI (CortexCLI)" %}
Set the key rotation reminder window using the `set-rotation-days` command:

```bash
cortexcli attest setting set-rotation-days \
  --public-key-name my-cosign-key \
  --public-key-value "30"
```

**Note**:

* **90-day default:** The `register-key` command automatically applies a default 90-day rotation period. Because `register-key` does not accept the `--days` flag, you must use `set-rotation-days` to change this schedule
* **Strict enforcement:** Rotation dates are strictly enforced. Once a key passes its rotation date, both signing and verification operations fail immediately
* **Grace window:** During the final 7 days before expiration, the key enters a rotation-due state. In this window, the key still signs and verifies artifacts but emits a warning
{% endtab %}
{% endtabs %}

#### Step 2.3: Rotate public key material in-place

Rotate public key material behind the existing key name to maintain continuity for configured pipeline targets.

{% tabs %}
{% tab title="✅ Option A: UI (tenant)" %}
1. Go to **Settings > Configurations > Supply Chain Security > Attestation**.
2. Select the row action menu next to your target key, and right-click to select **Edit/Update**.
3. Upload the new public key file and save.
{% endtab %}

{% tab title="✅ Option B: API (programmatic)" %}
Package the new public key material and submit an update POST request. `publicKeyName` is a query parameter even though the request also carries a body:

```bash
jq -Rs '{publicKey: ., rotation: {policyDays: 90}}' < new-signing.pub > body.json

curl -s -X POST "$BASE/public-key/update?publicKeyName=my-cosign-key" \
  -H "Authorization: $CORTEX_API_KEY" \
  -H "x-xdr-auth-id: $CORTEX_API_KEY_ID" \
  -H "Content-Type: application/json" \
  -d @body.json
```

**Note**: This endpoint returns an empty `200 OK` on success. Add `-o /dev/null -w '%{http_code}\n'` to your `curl` command to see the status code, or run a **GET** request to confirm the update.
{% endtab %}

{% tab title="✅ Option C: CLI (CortexCLI)" %}
Rotate the public key material using the `update-key` command:

```bash
cortexcli attest setting update-key \
  --public-key-name my-cosign-key \
  --public-key-value @new-signing.pub
```

**Note**: Rotating public key material immediately invalidates signatures made with the old private key. Update the corresponding pipeline secret `COSIGN_PRIVATE_KEY` in [Workflow 3 (Step 3.1)](step-3-build-time-signing-and-verification-ci-cd-pipeline-execution) within the same maintenance window.
{% endtab %}
{% endtabs %}

#### Step 2.4: Soft-delete or decommission key

Soft-delete the key, instantly withdrawing trust from all historical container signatures associated with it.

{% tabs %}
{% tab title="✅ Option A: UI (tenant)" %}
1. Go to **Settings > Configurations > Supply Chain Security > Attestation**.
2. Select the row action menu next to your key, right-click, and select **Delete**.
{% endtab %}

{% tab title="✅ Option B: API (programmatic)" %}
Submit a **DELETE** request targeting the unique key name:

```bash
curl -s -X DELETE "$BASE/public-key/delete?publicKeyName=my-cosign-key" \
  -H "Authorization: $CORTEX_API_KEY" \
  -H "x-xdr-auth-id: $CORTEX_API_KEY_ID"
```

**Note**: Returns a `200 OK` with an empty body.
{% endtab %}

{% tab title="✅ Option C: CLI (CortexCLI)" %}
Decommission the key using the `delete-key` command:

```bash
cortexcli attest setting delete-key \
  --public-key-name my-cosign-key
```

**Note**: Deleting a key causes signature verification steps in [Workflow 3 (Step 3.4) ](../step-3-build-time-signing-and-verification-ci-cd-pipeline-execution#step-3.4-verify-cryptographic-signatures)to fail for all images signed with this key.
{% endtab %}
{% endtabs %}
