# Provider Compatibility Matrix

Kumokura provides first-class support for standard S3 APIs across public cloud and on-premise object storage backends. This document outlines compatibility, addressing styles, and supported features across major cloud providers.

---

## 📊 Comprehensive Provider Compatibility Matrix

| Provider | Addressing Style | Object Lock | Versioning | Multipart Uploads | Storage Classes | Notes |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **AWS S3** | Virtual-Hosted (Recommended) | ✅ Yes | ✅ Yes | ✅ Yes | Standard, IA, Glacier, Deep Archive, Express One Zone | Full canonical feature support |
| **MinIO** | Path-Style (Recommended) | ✅ Yes | ✅ Yes | ✅ Yes | STANDARD | High-performance self-hosted S3 |
| **Cloudflare R2** | Virtual-Hosted / Path-Style | ❌ No | ❌ No | ✅ Yes | STANDARD | Zero egress fee object storage |
| **Wasabi** | Virtual-Hosted | ✅ Yes | ✅ Yes | ✅ Yes | STANDARD | Hot cloud storage, no egress fees |
| **Backblaze B2** | Virtual-Hosted | ✅ Yes | ✅ Yes | ✅ Yes | STANDARD | S3-compatible API endpoint |
| **Ceph Object Gateway** | Path-Style | ✅ Yes | ✅ Yes | ✅ Yes | STANDARD | RADOS Gateway S3 API |
| **DigitalOcean Spaces** | Path-Style | ❌ No | ❌ No | ✅ Yes | STANDARD | High-availability droplet storage |

---

## 🛠️ Provider Details & Configuration Presets

### 1. Amazon Web Services (AWS S3)
- **Addressing**: Virtual-hosted style (`https://<bucket>.s3.<region>.amazonaws.com`).
- **Authentication**: SigV4 and SigV4a multi-region access point support.
- **Regions**: All global standard regions, AWS GovCloud, and China regions.
- **Capabilities**: Lifecycle policies, server-side encryption (SSE-S3, SSE-KMS, SSE-C), bucket versioning, object tagging, public access block.

### 2. MinIO (Self-Hosted / Distributed)
- **Addressing**: Strict path-style addressing (`http://<host>:<port>/<bucket>`).
- **Endpoint Pattern**: User-defined (e.g. `http://127.0.0.1:9000` or `https://minio.company.internal`).
- **Default Region**: `us-east-1` (MinIO accepts any string, defaults to `us-east-1`).
- **Capabilities**: Full multipart support, bucket notifications, SSE-KMS, and object tagging.

### 3. Cloudflare R2
- **Addressing**: Supports both virtual-hosted and path-style.
- **Endpoint Pattern**: `https://<account_id>.r2.cloudflarestorage.com`.
- **Region**: Set to `auto` or geographical zones (`wnam`, `enam`, `weur`, `eeur`, `apac`).
- **Cost Profile**: Zero egress bandwidth fees. Kumokura optimizes transfer chunk size for maximum throughput without worrying about egress pricing penalties.
- **Limitations**: Does not support S3 Object Lock, Bucket Website Hosting, or Glacier storage classes.

### 4. Wasabi Hot Cloud Storage
- **Addressing**: Virtual-hosted style.
- **Endpoint Pattern**: `https://s3.<region>.wasabisys.com` (e.g. `s3.wasabisys.com`, `s3.eu-central-1.wasabisys.com`).
- **Capabilities**: Full bucket versioning, object lock compliance, immutability, zero API egress costs.

### 5. Backblaze B2 (S3 Compatible)
- **Addressing**: Virtual-hosted style.
- **Endpoint Pattern**: `https://s3.<region>.backblazeb2.com` (e.g. `s3.us-west-004.backblazeb2.com`).
- **Authentication**: Application Key ID (mapped to Access Key) and Application Key (mapped to Secret Key).
- **Capabilities**: Bucket lifecycle rules, versioning, object lock, and multipart chunking.

### 6. Ceph Object Gateway (RADOS GW)
- **Addressing**: Path-style addressing.
- **Endpoint Pattern**: Custom cluster endpoint (e.g. `https://ceph-rgw.internal.net:8080`).
- **Capabilities**: Open-source distributed object storage with extensive S3 API coverage.

---

## ⚠️ Addressing Style Guidelines

- **Virtual-Hosted Style**: `https://<bucket-name>.s3.<region>.amazonaws.com/<key>`  
  Bucket name forms the subdomain. Required for modern AWS buckets and modern DNS-compliant bucket names.
- **Path-Style Addressing**: `https://<endpoint>/<bucket-name>/<key>`  
  Bucket name is the first path segment. Strongly recommended for MinIO, Ceph, and localhost development environments.
