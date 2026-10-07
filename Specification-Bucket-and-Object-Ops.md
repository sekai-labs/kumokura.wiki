# Specification: Bucket & Object Operations

- **Spec ID**: SPEC-003
- **Status**: Verified & Implemented
- **Bounded Context**: Object Storage Core

---

## 1. Objective & Requirements

Provide complete primitives for interacting with S3 buckets and hierarchical object keys across all storage providers. Operations adhere to standard S3 specifications while abstracting provider quirks.

### Key Capabilities:
1. **Bucket Management**:
   - List buckets with creation dates and regions.
   - Create bucket with location constraint resolution.
   - Delete bucket (with optional recursive force-empty deletion flag).
   - Get/Set bucket versioning status (`Enabled`, `Suspended`).
   - Inspect bucket storage size and object count statistics.
2. **Object Hierarchy & Navigation**:
   - Virtual directory browsing: Paginated `ListObjectsV2` using `/` delimiter and continuation tokens.
   - Common prefixes treated as virtual folders.
   - Filter objects by prefix, wildcard pattern, or modification time range.
3. **Object CRUD Operations**:
   - Single object download (`GetObject`).
   - Single object upload (`PutObject`) with automatic content-type detection.
   - Delete single object or batch delete up to 1,000 objects in a single API call (`DeleteObjects`).
   - Server-side copy / rename (`CopyObject`).
4. **Metadata & Governance**:
   - Inspect and edit user-defined metadata headers (`x-amz-meta-*`).
   - Set standard HTTP headers (`Content-Type`, `Cache-Control`, `Content-Disposition`, `Content-Encoding`).
   - Tagging operations (`GetObjectTagging`, `PutObjectTagging`, `DeleteObjectTagging`).
   - Generate presigned URLs for temporary download or upload with configurable TTL (1 minute to 7 days).

---

## 2. Domain Entities & Value Objects

```
+---------------------------------------------------------------------------------+
|                                     Bucket                                      |
+---------------------------------------------------------------------------------+
| - Name: BucketName (Value Object: 3-63 chars, lowercase, no consecutive dots)   |
| - Region: string                                                                |
| - CreationDate: time.Time                                                       |
| - VersioningStatus: VersioningState (Enabled, Suspended, Disabled)              |
+---------------------------------------------------------------------------------+

+---------------------------------------------------------------------------------+
|                                  StorageObject                                  |
+---------------------------------------------------------------------------------+
| - Bucket: BucketName                                                            |
| - Key: ObjectKey (Value Object: validated UTF-8 string)                         |
| - Size: int64                                                                   |
| - ETag: string                                                                  |
| - LastModified: time.Time                                                       |
| - StorageClass: string                                                          |
| - ContentType: string                                                           |
| - Metadata: map[string]string                                                   |
+---------------------------------------------------------------------------------+
```

---

## 3. Port Interfaces

### Secondary Driven Port: `ObjectStoragePort`
```go
type ObjectStoragePort interface {
    ListBuckets(ctx context.Context) ([]Bucket, error)
    CreateBucket(ctx context.Context, name string, region string) error
    DeleteBucket(ctx context.Context, name string) error
    GetBucketVersioning(ctx context.Context, name string) (VersioningState, error)
    SetBucketVersioning(ctx context.Context, name string, enabled bool) error

    ListObjects(ctx context.Context, bucket string, prefix string, delimiter string, continuationToken string) (ObjectListing, error)
    GetObject(ctx context.Context, bucket string, key string) (io.ReadCloser, ObjectMetadata, error)
    PutObject(ctx context.Context, bucket string, key string, body io.Reader, size int64, contentType string) error
    DeleteObject(ctx context.Context, bucket string, key string) error
    DeleteObjects(ctx context.Context, bucket string, keys []string) error
    CopyObject(ctx context.Context, srcBucket, srcKey, dstBucket, dstKey string) error

    PresignGetObject(ctx context.Context, bucket string, key string, expires time.Duration) (string, error)
    PresignPutObject(ctx context.Context, bucket string, key string, expires time.Duration) (string, error)
    GetObjectTagging(ctx context.Context, bucket string, key string) (map[string]string, error)
    PutObjectTagging(ctx context.Context, bucket string, key string, tags map[string]string) error
}
```

---

## 4. Acceptance Criteria & Validation

1. **Bucket Naming Invariants**: Invalid bucket names (e.g. containing uppercase letters, underscores, or length outside 3–63 chars) are rejected in the domain layer before sending HTTP requests.
2. **Directory Delimiter Handling**: Common prefixes returned by S3 are represented cleanly as folder rows with navigation hooks.
3. **Presigned URL Expiry Check**: Presigned URLs generated with 15-minute TTL are signed with canonical SigV4 parameters and verified to produce valid downloads.
