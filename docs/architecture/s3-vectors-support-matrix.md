# S3 Vectors Support Matrix

**Use this when:** writing a release note, operator configuration guide, or client-compatibility statement about RustFS S3 Vectors, or deciding whether an S3 Vectors capability is supported, preview/experimental, or out of scope.
**Source of truth:** HTTP dispatch in `rustfs/src/server/vector.rs`, REST-JSON protocol and validation in `rustfs/src/vector/protocol/`, authorization in `rustfs/src/vector/access_core.rs` and `crates/policy/src/policy/`, Lance storage/index publication in `rustfs/src/vector/lance/`, and Catalog/maintenance orchestration in `rustfs/src/table_catalog/` and `rustfs/src/app/vector_usecase/`.

RustFS S3 Vectors implements a REST-JSON vector bucket and index service over managed ECStore objects, Lance fragments/IVF-PQ indexes, and `ObjectBackedCatalog`. External HTTP ingress is active by default and can be disabled at startup by setting `RUSTFS_S3VECTORS_ENABLE=false`.

## Activation And Isolation Boundaries

| Surface | Status | Contract |
|---|---|---|
| External HTTP activation | Supported (with kill-switch) | Requests signed with SigV4 service `s3vectors` are served by `VectorGateway` by default and can be refused with REST-JSON `503 ServiceUnavailableException` by setting `RUSTFS_S3VECTORS_ENABLE=false` (`0`, `off`, or `no`). |
| Gateway early-refusal error bridge | Supported | Malformed SigV4 headers, clock skew, unsupported transfer encodings, payload limits, and pre-auth gateway errors on `s3vectors`-claimed requests are bridged to `application/json` (`x-amzn-ErrorType`) via `rustfs/src/vector/protocol/gateway_error_bridge.rs` rather than S3 XML. Authorization headers take precedence over query parameters when classifying service claims. |
| Physical bucket isolation | Supported | Managed physical storage buckets use canonical IDs `rustfs-v-<32\|48 lowercase hex>` (`is_canonical_vector_storage_bucket_id` in `crates/ecstore/src/bucket/metadata.rs`). Pre-existing general S3 buckets that merely share the `rustfs-v-` prefix remain `BucketKind::General`, while new ordinary S3 `CreateBucket` calls reserve the `rustfs-v-*` prefix. Canonical Vector storage buckets are excluded from ordinary S3 data-plane access, `ListBuckets`, admin bucket metadata import/export, quota mutation APIs, and site-replication hooks. |
| Multi-pool conditional Catalog writes | Supported (single-node / local-lock scope) | Unversioned `If-None-Match: *` and `If-Match` conditional writes in `crates/ecstore/src/store/object.rs` serialize across all pools and verify the latest existing representation across every pool before publishing new Catalog or manifest objects. |
| Pool rebalance and decommission | Supported | Physical object relocation preserves `x-rustfs-internal-logical-body-revision-v1` so Catalog, GC, and quota revision proofs remain valid across pool movements, and pool decommission migrates `s3vectors/` system-bucket records. |

## API And SDK Compatibility Matrix

| Operation Family | Status | Notes |
|---|---|---|
| Vector buckets (`CreateVectorBucket`, `GetVectorBucket`, `ListVectorBuckets`, `DeleteVectorBucket`) | Supported | Supports `AES256` and `aws:kms` bucket encryption defaults, tags at creation, HMAC-authenticated `ListVectorBuckets` continuation cursors, and verified retirement before deleting previously used buckets. |
| Bucket policies (`PutVectorBucketPolicy`, `GetVectorBucketPolicy`, `DeleteVectorBucketPolicy`) | Supported | Strict JSON policy validation (`<= 20 KiB`), `s3vectors:*` action/NotAction and ARN validation, wildcard principal rejection (`Principal::has_wildcard`), explicit-deny and STS parent-account evaluation, and `404 NotFoundException` when no policy is attached. |
| Indexes (`CreateIndex`, `GetIndex`, `ListIndexes`, `DeleteIndex`) | Supported | `float32` vectors (`1..=4096` dimensions), `cosine` and `euclidean` metrics, up to 10 non-filterable metadata keys (`1..=63` chars), inherited bucket encryption defaults when index `encryptionConfiguration` is omitted, and HMAC-authenticated `ListIndexes` cursors. |
| Vector data plane (`PutVectors`, `GetVectors`, `DeleteVectors`, `ListVectors`, `QueryVectors`) | Supported | Batch writes/reads/deletes, snapshot-pinned `ListVectors` and `QueryVectors` pagination (`rustfs/src/vector/pagination.rs`), column-projected `ListVectors` scans with dynamic `maxResults` across pages, structured metadata filters, and per-operation `ValidationException` `fieldList` paths. |
| Resource tagging (`TagResource`, `UntagResource`, `ListTagsForResource`) | Supported | Enforces AWS tag key/value bounds, `1..=50` `tagKeys` per `UntagResource` call, and ABAC request/resource tag condition keys. |
| Background maintenance (`s3vectors_maintenance`) | Experimental opt-in | Periodic Compaction, ANN IVF-PQ index build, and OrphanGc under a dedicated ordinary IAM execution account (`docs/operations/s3-vectors-maintenance.md`). |
| Multi-node concurrent writers & rolling upgrades | Not claimed | Current operational scope requires single-writer / offline full-cluster upgrades (`docs/operations/s3-vectors-maintenance.md`); cross-node distributed Catalog leases and multi-node site replication for Vector buckets are not claimed. |
