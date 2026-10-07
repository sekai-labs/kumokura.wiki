# Kumokura Security Architecture & Keyring Integration

Security is a foundational pillar of Kumokura. S3 access keys, secret keys, and session tokens are strictly **never stored in plaintext on disk**.

---

## 🔒 Zero-Plaintext Credential Storage

```
+-----------------------------------------------------------------------------------------+
|                                    CREDENTIAL VAULT                                     |
+-----------------------------------------------------------------------------------------+
|                                                                                         |
|       +-----------------------------------+     +-----------------------------------+   |
|       |     PRIMARY VAULT: OS KEYRING     |     |   FALLBACK: AES-256-GCM FILE      |   |
|       |  (macOS Keychain, WinCred, DBus)  |     |   (~/.config/kumokura/vault.enc)  |   |
|       +-----------------------------------+     +-----------------------------------+   |
|                         ^                                         ^                     |
|                         |                                         |                     |
|       +-----------------+-----------------------------------------+-----------------+   |
|       |                      CredentialStorePort Interface                          |   |
|       +-----------------------------------------------------------------------------+   |
|                                                 ^                                       |
|                                                 |                                       |
|                                 +---------------+---------------+                       |
|                                 |    Account & Identity Core    |                       |
|                                 +-------------------------------+                       |
+-----------------------------------------------------------------------------------------+
```

### 1. Primary Vault (Native OS Keyring)
Kumokura integrates directly with the native credential storage APIs of the host operating system using `zalando/go-keyring`:
- **macOS**: Apple Keychain Services (`Security.framework`).
- **Windows**: Windows Credential Manager (`wincred.dll`).
- **Linux Desktop**: Freedesktop Secret Service API over D-Bus (GNOME Keyring, KWallet).

Access is scoped under the service identifier `com.sekai-labs.kumokura`, keyed by unique account slugs.

### 2. Encrypted Fallback Vault (Headless / Containerized Environments)
In headless Linux environments, remote SSH sessions without X11/D-Bus forwarding, Docker containers, or CI/CD runners, native keyrings are unavailable.

Kumokura detects keyring absence and activates an encrypted file fallback:
- **Vault Location**: `~/.config/kumokura/secrets/vault.enc`.
- **Encryption Algorithm**: **AES-256-GCM** (Galois/Counter Mode) providing authenticated encryption.
- **Key Derivation**: High-entropy system seed mixed with machine-id or master passkey via Argon2id / PBKDF2.
- **Nonces**: Cryptographically secure 12-byte random nonces generated via `crypto/rand` per write operation.

---

## 🛡️ Filesystem & Database Permissions

All local state created by Kumokura enforces strict POSIX filesystem permissions:
- **Configuration & State Directory**: `~/.config/kumokura/` is created with mode `0700` (`drwx------`, user-only access).
- **SQLite Ledger Database**: `~/.config/kumokura/kumokura.db` is opened and chmodded with mode `0600` (`-rw-------`, readable and writable exclusively by the process user).
- **WAL Journal Files**: Managed under matching restricted permissions.

---

## 🌐 Network & Transport Security

- **TLS 1.2+ Enforced**: Kumokura enforces TLS 1.2 as the minimum acceptable TLS protocol version across all HTTP transports; SSLv3, TLS 1.0, and TLS 1.1 are explicitly rejected.
- **System CA Trust Store**: Standard system CA root certificates are loaded by default.
- **Custom Enterprise Certificates**: Organizations utilizing internal private CAs can provide custom PEM bundles without disabling certificate verification.
- **Plaintext Warning**: If a user attempts to configure a non-localhost endpoint using unencrypted HTTP (`http://`), Kumokura raises an interactive security warning.

---

## 🔗 Related Pages
- [[Specification-Account-Management]]
- [[Architecture]]
