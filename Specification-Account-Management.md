# Specification: Account & Credential Management

- **Spec ID**: SPEC-001
- **Status**: Verified & Implemented
- **Bounded Context**: Identity & Credential Management

---

## 1. Objective & Requirements

Kumokura manages multiple S3-compatible cloud storage accounts and credential profiles. Credentials must never be stored in plaintext configuration files. Users must be able to switch profiles effortlessly across CLI, TUI, and GUI.

### Key Capabilities:
1. Support multiple named accounts/profiles (e.g. `aws-prod`, `r2-personal`, `minio-local`).
2. Secure credential storage using native operating system keyrings:
   - macOS: Apple Keychain Services
   - Windows: Windows Credential Manager
   - Linux: Secret Service API via DBus (GNOME Keyring, KWallet)
3. Headless / Fallback Support: If OS keyring is unavailable (CI/CD, headless Linux, Docker), fallback to local AES-256-GCM encrypted file vault (`~/.config/kumokura/secrets/vault.enc`).
4. Flexible Credential Sources:
   - Access Key ID + Secret Access Key
   - Optional Session Token (STS temporary credentials)
   - AWS IAM Role / Instance Profile assumption
   - Standard AWS environment variables (`AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_REGION`, `AWS_ENDPOINT_URL`)
5. Profile attributes:
   - Profile Name (Unique slug, alphanumeric and hyphens, 1–64 characters)
   - Provider Type (`aws`, `cloudflare_r2`, `minio`, `wasabi`, `backblaze_b2`, `generic_s3`)
   - Endpoint URL (optional for AWS, mandatory for third-party providers)
   - Default Region (e.g. `us-east-1`, `auto`, `eu-central-1`)
   - Path-Style Addressing flag (`bool`)
   - Created / Last Used timestamps

---

## 2. Domain Model & Entities

```
+---------------------------------------------------------------------------------+
|                                    Account                                      |
+---------------------------------------------------------------------------------+
| - ID: AccountID (UUID)                                                          |
| - Name: AccountName (Value Object: validated slug 1-64 chars)                   |
| - Provider: ProviderType (Enum)                                                 |
| - EndpointURL: *url.URL (Optional)                                              |
| - Region: string                                                                |
| - UsePathStyle: bool                                                            |
| - CreatedAt: time.Time                                                          |
| - UpdatedAt: time.Time                                                          |
+---------------------------------------------------------------------------------+
| + Validate() error                                                              |
| + IsCustomEndpoint() bool                                                       |
+---------------------------------------------------------------------------------+
```

---

## 3. Port Interfaces

### Secondary Driven Port: `CredentialStorePort`
```go
type CredentialStorePort interface {
    GetCredentials(ctx context.Context, accountName string) (Credentials, error)
    SaveCredentials(ctx context.Context, accountName string, creds Credentials) error
    DeleteCredentials(ctx context.Context, accountName string) error
    HasCredentials(ctx context.Context, accountName string) (bool, error)
}
```

### Secondary Driven Port: `AccountRepositoryPort`
```go
type AccountRepositoryPort interface {
    Save(ctx context.Context, account Account) error
    FindByID(ctx context.Context, id string) (Account, error)
    FindByName(ctx context.Context, name string) (Account, error)
    List(ctx context.Context) ([]Account, error)
    Delete(ctx context.Context, id string) error
    SetDefault(ctx context.Context, id string) error
    GetDefault(ctx context.Context) (Account, error)
}
```

---

## 4. Acceptance Criteria & Validation

1. **Zero Plaintext Invariant**: No access keys or secret keys are written into the SQLite database or configuration JSON/YAML files.
2. **Deterministic Fallback**: If `keyring.Set` fails due to headless environment, the system automatically initializes the AES-256-GCM vault with mode `0600`.
3. **Validation Guard**: Creating an account with an empty name or invalid URL returns a descriptive domain validation error.
