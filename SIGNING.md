# Geodata Toolbox signing identity

This document records the project-specific signing configuration under `CODING_STANDARDS.txt` and `DEVELOPMENT_WORKFLOW.md`. It does not authorize release activation or access to private credentials by development agents.

## Permanent configuration

| Item | Value |
| --- | --- |
| Local private key | `/storage/emulated/0/Documents/pem/Geodata-Toolbox.key.pem` |
| Local certificate | `/storage/emulated/0/Documents/pem/Geodata-Toolbox.cert.pem` |
| Key format | Unencrypted PKCS#8 PEM (RSA-3072) |
| Certificate format | X.509 PEM, self-signed, SHA-256, requested validity 36500 days |
| GitHub Actions environment | `release` (main only) |
| Private key environment secret | `ANDROID_SIGNING_KEY_PEM` (raw PEM) |
| Certificate environment secret | `ANDROID_SIGNING_CERT_PEM` (raw PEM) |
| Expected certificate SHA-256 fingerprint | `3B:29:43:40:46:F8:AB:CE:42:D6:4A:1E:13:BD:81:29:D1:B0:D2:EB:79:21:48:19:FC:62:B7:75:7C:F5:54:89` |

The owner selected passwordless signing for both local builds and releases. No keystore, alias or password is required. The configured paths and secret names are established; their actual contents, provisioning and matching identity have not been independently verified. The expected fingerprint above was supplied by the owner from the existing public certificate; never derive the expected fingerprint from whichever key happens to be supplied to a build. Normalize it to 64 hexadecimal digits for comparisons. Retrieve it locally with:

```sh
openssl x509 -in /storage/emulated/0/Documents/pem/Geodata-Toolbox.cert.pem -noout -fingerprint -sha256
```

## Signing implementation

Preflight the persistent PEM files on Termux and the PEM secrets in the restricted release signing job. Require the independently pinned expected fingerprint, verify the certificate and private key have the same public key, and reject missing, malformed or mismatched inputs. Convert the existing private key to unencrypted PKCS#8 DER in private disposable storage using OpenSSL (not a new key). Use the existing X.509 certificate with Android `apksigner` to sign the aligned APK. Verify the output with `apksigner verify --verbose --print-certs`, requiring the expected certificate SHA-256 digest and intended application identity/version under the coding standards. Fail closed on any verification error or unset expected fingerprint. Remove temporary signing files on success or failure. Do not require an interactive password prompt.

The private key must never be committed, placed in build packages or artifacts, printed, or made accessible to Codex or unprivileged build/test jobs. CI must materialize raw PEM secret values without shell interpolation or logging. Follow the signing-job isolation and owner approval rules in `DEVELOPMENT_WORKFLOW.md`. Unencrypted shared-storage keys may be readable by Android applications with broad storage access; CC0 licensing does not authorize disclosure of the private key. Never regenerate this identity automatically. Keep release publication disabled until the signing setup, local acceptance and release gates have been verified.
