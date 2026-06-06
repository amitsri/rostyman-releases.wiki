# Certificates

Rostyman lets you configure custom SSL/TLS certificates for servers that use self-signed certificates, mutual TLS (mTLS), or a private certificate authority — common with internal APIs, staging environments, and enterprise systems.

Open certificate settings in **Settings → Certificates**.

## When to Use Custom Certificates

- **Self-signed servers** — the server's certificate isn't trusted by the system. Add the server's CA certificate instead of disabling SSL verification globally.
- **Mutual TLS (mTLS)** — the server requires the client to present a certificate. Add your client certificate and private key.
- **Private CA** — your organization runs its own certificate authority. Add the CA certificate so Rostyman trusts servers it signs.
- **Development environments** — local or staging servers with custom certificates.

## Supported Formats

| Format | Description |
|--------|-------------|
| **PEM certificate + key** | Separate `.pem` / `.crt` certificate and `.pem` / `.key` private key |
| **PFX / PKCS#12** | A single `.pfx` / `.p12` file containing both certificate and key |
| **CA certificate** | A `.pem` / `.crt` file for a certificate authority |

Provide **either** a PEM certificate + key pair **or** a single PFX file — not both.

## Adding a Certificate

1. Go to **Settings → Certificates**
2. Click **Add Certificate**
3. Fill in the details:

| Field | Description |
|-------|-------------|
| **Name** | A descriptive name (e.g. "Staging API", "Internal CA") |
| **Host** | The hostname pattern this certificate applies to (e.g. `api.internal.com`, `*.staging.example.com`) |
| **Certificate (CRT)** | Path to the PEM certificate file |
| **Key** | Path to the private key file (PEM format) |
| **Passphrase** | Passphrase for the private key, if encrypted |
| **CA Certificate** | Path to a CA certificate file (optional — for custom CAs) |
| **PFX File** | Path to a PFX/PKCS#12 file (alternative to separate cert + key) |

4. Click **Save**

## Host → Certificate Mapping

The **Host** field decides which servers a certificate applies to. Rostyman matches the request URL's hostname against the pattern:

- **Exact match** — `api.example.com` applies only to that host
- **Wildcard** — `*.example.com` applies to any subdomain of `example.com`

Certificates are matched by hostname, so you can keep different certificates for different servers and the correct one is applied automatically at request time.

## Enable / Disable

Each certificate has a toggle. Disabled certificates stay in your list but aren't used when making requests — handy for switching configurations without deleting and re-adding them.

## How It Applies to Requests

When you send a request, Rostyman looks up the URL's hostname, finds the first **enabled** certificate whose Host pattern matches, and uses it for that connection:

- A **client certificate + key** (or PFX) is presented to the server for mTLS authentication.
- A **CA certificate** is added to the trust store so a self-signed or privately-signed server is trusted — without globally disabling SSL verification.

Private keys are read from disk at request time and are not copied.

## Common Scenarios

### Self-signed server

1. Obtain the server's CA certificate (from your server admin, or export it from a browser).
2. Add a certificate with the server's hostname and the CA certificate path.
3. Requests to that server are now trusted without disabling SSL verification globally.

### Mutual TLS (mTLS)

1. Obtain your client certificate and private key.
2. Add a certificate with the server's hostname, the client certificate path, and the key path.
3. If the key is encrypted, enter the passphrase.
4. Rostyman presents your client certificate when connecting to that server.

### PFX file (common on Windows)

1. Add a certificate with the server's hostname and the `.pfx` / `.p12` file path.
2. Enter the passphrase if the file is password-protected.

## Troubleshooting

| Problem | Solution |
|---------|----------|
| "Certificate not trusted" | Add the server's CA (or the issuing CA's) certificate |
| "Client certificate required" | Add your client certificate and key for the target host |
| "Passphrase required" / decryption error | Enter the correct passphrase for the key or PFX file |
| Certificate not being used | Check the **Host** pattern matches the request URL and the certificate is **enabled** |
| Still getting SSL errors | As a temporary workaround, disable SSL Verification in General Settings — but add the proper certificate for production use |

## Tips

- Use the **Host** pattern (with wildcards) to cover whole environments with one certificate.
- Keep private keys secure — Rostyman never copies them.
- If you also use a proxy, you may need certificates for both the proxy and the target server.

## See Also

- [Authentication](Authentication)
- [Workspaces](Workspaces) — proxy and per-workspace settings
