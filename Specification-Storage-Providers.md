# Specification: Storage Provider Profiles & Endpoints

- **Spec ID**: SPEC-002
- **Status**: Verified & Implemented
- **Bounded Context**: Cloud Storage Infrastructure

---

## 1. Objective & Requirements

Different S3-compatible cloud storage providers enforce subtle protocol differences, URL formatting requirements, and authentication idiosyncrasies. Users should not be required to memorize low-level provider flags. Kumokura provides built-in **Provider Presets** with automatic endpoint expansion and sensible defaults.

### Supported Providers & Presets:

1. **Amazon Web Services (AWS S3)**:
   - Default endpoints resolved via AWS SDK v2 regional conventions.
   - Virtual-hosted style addressing default (`https://<bucket>.s3.<region>.amazonaws.com`).
   - Supports Standard, S3 Express One Zone, Glacier, Intelligent-Tiering.
2. **Cloudflare R2**:
   - Endpoint pattern: `https://<account_id>.r2.cloudflarestorage.com`.
   - Virtual-hosted style or path-style addressing.
   - Region: typically `auto` or `wnam`, `enam`, `weur`, `eeur`, `apac`.
   - Zero-egress fee optimizations: enables aggressive chunk throughput.
3. **MinIO (Self-Hosted / Distributed)**:
   - Endpoint: User-specified custom URL (e.g. `http://localhost:9000` or `https://minio.internal.net`).
   - Strict path-style addressing (`UsePathStyle = true`).
   - Region: default `us-east-1` if unspecified.
4. **Wasabi Hot Cloud Storage**:
   - Endpoint pattern: `https://s3.<region>.wasabisys.com` (e.g. `s3.wasabisys.com`, `s3.us-central-1.wasabisys.com`).
   - Virtual-hosted style addressing.
5. **Backblaze B2 (S3 Compatible)**:
   - Endpoint pattern: `https://s3.<region>.backblazeb2.com` (e.g. `s3.us-west-004.backblazeb2.com`).
   - Application Key ID / Application Key credential mapping.
6. **Ceph Object Gateway (RADOS Gateway)**:
   - Custom endpoint with path-style addressing.
7. **Generic S3-Compatible**:
   - Any compliant RFC / AWS S3 clone endpoint.

---

## 2. Domain Model & Provider Definitions

```go
type ProviderType string

const (
    ProviderAWS          ProviderType = "aws"
    ProviderCloudflareR2 ProviderType = "cloudflare_r2"
    ProviderMinIO        ProviderType = "minio"
    ProviderWasabi       ProviderType = "wasabi"
    ProviderBackblazeB2  ProviderType = "backblaze_b2"
    ProviderCeph         ProviderType = "ceph"
    ProviderGeneric      ProviderType = "generic_s3"
)

type ProviderProfile struct {
    Type             ProviderType
    DisplayName      string
    DefaultRegion    string
    RequiresEndpoint bool
    DefaultPathStyle bool
    SupportsLock     bool
    SupportsVersions bool
}
```

---

## 3. Capability Resolution Rules

1. **Endpoint Generation**: When a user selects `Cloudflare R2` and supplies account ID `abcdef123456`, Kumokura automatically computes `https://abcdef123456.r2.cloudflarestorage.com`.
2. **Path-Style Auto-Flag**: When the provider is `MinIO` or `Ceph`, `UsePathStyle` defaults to `true`.
3. **Security Invariant**: Any non-localhost endpoint configured with `http://` schema triggers a clear warning prompt regarding unencrypted plaintext transmission of credentials.
