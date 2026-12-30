# Attestation Public Keys

Path: Cortex XSIAM APIs > ASPM, CICD and Application Security > Attestation Public Keys
Source: https://cortex-docs.paloaltonetworks.com/xsiam-api/aspm-cicd-and-application-security/attestation-public-keys
Server: https://api-yourfqdn
API version: Cortex XSIAM 4.0
Use the Attestation API to manage the public keys that verify signed CI/CD artifacts (cosign attestations). Register, list, read, update, and delete keys, and validate a key before you register it.

#### Conventions

* `publicKeyName` is always a query parameter, including on the update endpoint, which also takes a request body.
* The delete endpoint uses the `DELETE` method. The update endpoint uses `POST`, not `PUT` or `PATCH`.
* The update and delete endpoints return no body. A successful call returns `200` with an empty response.

#### Error format

Every expected error returns the same two-field body, with the HTTP status set according to the `errorStatus` value:

```json
{
  "errorMessage": "human-readable description",
  "errorStatus": "PUBLIC_KEY_NOT_REGISTERED"
}
```

Unexpected failures are handled by the platform's generic 500 handler and don't include this body.


## Parts

- [Part 2](attestation-public-keys--02-check-whether-a-key-type-is-supported.md)
- [Part 3](attestation-public-keys--03-add-a-public-key.md)
- [Part 4](attestation-public-keys--04-get-a-public-key.md)
- [Part 5](attestation-public-keys--05-delete-a-public-key.md)
