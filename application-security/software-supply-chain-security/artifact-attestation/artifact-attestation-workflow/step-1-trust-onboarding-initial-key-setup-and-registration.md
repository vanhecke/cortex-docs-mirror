---
description: Register signing keys for a new project, repository, or team.
tags:
  - cortex-cloud
  - appsec
---

# Step 1: Trust onboarding (initial key setup and registration)

Establish initial cryptographic trust in Cortex for a new project, repository, or team before configuring build pipelines.

#### Step 1.1: Generate the cryptographic key pair

Generate an asymmetric ECDSA P-256 cryptographic key pair locally on your workstation or runner.

{% tabs %}
{% tab title="❌ Option A: UI (tenant)" %}
**Not supported**. Cryptographic key generation must be performed locally on your workstation or build runner to ensure private key secrecy.
{% endtab %}

{% tab title="❌ Option B: API (programmatic)" %}
**Not supported**. The API manages trust declarations of pre-existing keys but does not generate key material.
{% endtab %}

{% tab title="✅ Option C: CLI (Cosign)" %}
Run the open-source Cosign tool locally to generate the private/public key pair:

```
COSIGN_PASSWORD="" cosign generate-key-pair --output-key-prefix demo-signing
```

**Result**: outputs `demo-signing.key` (private key, keep secret) and `demo-signing.pub` (public key used in Step 1.5 below).
{% endtab %}
{% endtabs %}

#### Step 1.2: Inspect key fingerprint

Cortex identifies and audits registered keys using a unique `SHA-256` fingerprint prefixed with `SHA256`. Calculating this locally lets you verify that the key file on disk matches its registered record in the Cortex tenant or API response.

{% tabs %}
{% tab title="✅ Option A: UI (tenant)" %}
Navigate to **Settings > Configuration > Supply Chain Security > Attestation** to view the `keyfingerprint` column in the registered public keys table.
{% endtab %}

{% tab title="✅ Option B: API (programmatic)" %}
The fingerprint is returned within the metadata JSON payload upon successful key registration (`publickeyfingerprint` in Step 1.5) or key retrieval (Step 2.1):

```
{ "publicKeyFingerprint": "SHA256:9pS2v0Qk1v8ZlY0m3d4c..." }
```
{% endtab %}

{% tab title="✅ Option C: CLI (local shell / OpenSSL)" %}
To calculate the fingerprint locally from the public key generated in Step 1.1 before uploading, run this standard OpenSSL pipe:

```
echo "SHA256:$(openssl pkey -pubin -in demo-signing.pub -outform DER | openssl dgst -sha256 -binary | openssl base64)"
```

**Note**: The local value and the registered value are the same string, so this is the fastest way to confirm which registry row corresponds to a key file on disk.
{% endtab %}
{% endtabs %}

#### Step 1.3: Pre-validate key type

Before registering, verify if the public key algorithm and curve format are supported by Cortex.

{% tabs %}
{% tab title="❌ Option A: UI (tenant)" %}
**Not supported**. The tenant wizard does not offer a dry-run validation step; unsupported keys are rejected only at final submission in Step 1.5.
{% endtab %}

{% tab title="✅ Option B: API (programmatic)" %}
Execute a dry-run validation POST request using the public key file from Step 1.1 to prevent namespace pollution:

```
jq -Rs '{publicKey: .}' < demo-signing.pub > body.json

curl -s -X POST "$BASE/public-key/is-key-type-supported" \
  -H "Authorization: $CORTEX_API_KEY" \
  -H "x-xdr-auth-id: $CORTEX_API_KEY_ID" \
  -H "Content-Type: application/json" \
  -d @body.json
```

**Result**: a supported key returns `{ "supported": true, "keyType": "ecdsa", "curveOrSize": "P-256" }`.

**Note**: inspect the body boolean supported (for example `{ "supported": true }`) as this endpoint returns **HTTP** status `200` regardless of validity.
{% endtab %}

{% tab title="❌ Option C: CLI" %}
**Not supported**. The CortexCLI does not offer a standalone pre-flight validation endpoint.
{% endtab %}
{% endtabs %}

#### Step 1.4: Check key name availability

Key names must be globally unique within your tenant; duplicate registrations fail with conflict errors.

{% tabs %}
{% tab title="✅ Option A: UI (tenant)" %}
Navigate to **Settings > Configuration > Supply Chain Security > Attestation** and inspect the table to verify if your intended name is already in use.
{% endtab %}

{% tab title="✅ Option B: API (programmatic)" %}
Query the name availability endpoint directly:

```
curl -s "$BASE/public-key/is-key-exist?publicKeyName=my-cosign-key" \
  -H "Authorization: $CORTEX_API_KEY" \
  -H "x-xdr-auth-id: $CORTEX_API_KEY_ID"
```

**Result**: returns `{ "exists": true|false }` with a `200 OK`.
{% endtab %}

{% tab title="✅ Option C: CLI (CortexCLI)" %}
Look up a specific key name using the view-keys command:

```
cortexcli attest view-keys --public-key-name my-cosign-key
```

**Result**: If unregistered, returns a **404** and a `public_key_not_registered` JSON envelope.
{% endtab %}
{% endtabs %}

#### Step 1.5: Register the public key

Upload and register the public key with Cortex to establish cryptographic trust for signatures executed in Workflow 3.

{% tabs %}
{% tab title="✅ Option A: UI (tenant)" %}
1. Navigate to **Settings > Configuration > Supply Chain Security > Attestation**.
2. Click **Register public key**.
3. Refer to [supply-chain-security-settings](../../../settings/supply-chain-security-settings "mention")for more information.
{% endtab %}

{% tab title="✅ Option B: API (programmatic)" %}
Submit a **POST** request with the safely-escaped PEM public key and rotation policy:

```
jq -Rs '{keyName:"my-cosign-key", publicKey:., rotation:{policyDays:90}}' < demo-signing.pub > body.json

curl -s -X POST "$BASE/public-key/add" \
  -H "Authorization: $CORTEX_API_KEY" \
  -H "x-xdr-auth-id: $CORTEX_API_KEY_ID" \
  -H "Content-Type: application/json" \
  -d @body.json
```

**Result**: Returns the key metadata. Save the `publicKeyFingerprint` from this response to use in subsequent steps.
{% endtab %}

{% tab title="✅ Option C: CLI (CortexCLI)" %}
Register the public key file directly. The `--public-key-value` flag takes a file path in `@<path>` form, not the key text:

```
cortexcli attest setting register-key \
  --public-key-name my-cosign-key \
  --public-key-value @demo-signing.pub
```

IMPORTANT: The register-key command automatically applies a **default 90-day rotation period**. If you need to configure a different schedule, run:

```
cortexcli attest setting set-rotation-days \
  --public-key-name my-cosign-key \
  --public-key-value "120"
```

**Note**: The value in the example is changed to 120 so it clearly demonstrates how to override the 90-day default.
{% endtab %}
{% endtabs %}

<br>
