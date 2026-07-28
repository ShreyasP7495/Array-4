# Designing Amazon S3 — A System Design Interview Guide

This document walks through the design of an object storage service like **Amazon S3
(Simple Storage Service)**. It is structured the way you would tackle it in a 45–60
minute system design interview: clarify requirements, estimate scale, define the API,
sketch the high-level architecture, then go deep on the hard parts (durability,
consistency, metadata scaling) and finish with trade-offs.

---

## 1. Problem Statement

Design a highly durable, highly available, and virtually unlimited object storage
service. Users create **buckets** and store **objects** (arbitrary blobs of bytes,
from 1 byte to several TB) identified by a **key**. Objects are retrieved, listed,
overwritten, and deleted over HTTP(S).

S3 is *not* a file system (no in-place partial writes, no true directory tree) and it
is *not* a block store. It is a flat **key → object** map scoped per bucket.

---

## 2. Requirements

### 2.1 Functional Requirements

- **Create / delete buckets** (globally unique bucket names).
- **PUT object** — upload an object under a key, with metadata.
- **GET object** — download a full object or a byte range.
- **DELETE object**.
- **LIST objects** in a bucket, filtered by key prefix, paginated.
- **Multipart upload** for large objects (upload in parts, then complete).
- **Object metadata** (content-type, user metadata, size, ETag/checksum).
- **Versioning** — keep historical versions of an object.

### 2.2 Non-Functional Requirements

- **Durability**: 99.999999999% ("11 nines"). Losing data is the cardinal sin.
- **Availability**: ~99.99% for reads/writes.
- **Scalability**: exabytes of data, trillions of objects, millions of requests/sec.
- **Low latency**: first-byte latency in the tens of milliseconds.
- **Strong read-after-write consistency** for new objects and overwrites.
- **Security**: encryption at rest and in transit, fine-grained access control.
- **Cost efficiency**: storage is the dominant cost; must use capacity efficiently.

### 2.3 Out of Scope (call these out to the interviewer)

- CDN / edge caching (CloudFront), cross-region replication details, billing,
  analytics, and query-in-place (S3 Select) — mention but don't design fully.

---

## 3. Back-of-the-Envelope Estimation

Assume a large service:

- **Objects**: 100 trillion (10^14).
- **Average object size**: ~1 MB (bimodal in reality: many tiny + few huge).
- **Total logical data**: 10^14 × 1 MB ≈ **100 EB**.
- **Requests**: assume 10 million requests/sec at peak; ~85% GET, ~10% PUT, ~5% other.

### Metadata sizing

Each object needs a metadata record: bucket id, key, version id, size, checksum,
storage-layer pointers, timestamps, ACL ref ≈ **~1 KB** per object.

- Metadata volume: 10^14 × 1 KB = **100 TB** of metadata (before replication).
  This alone is far too big for one machine → the metadata store must be **sharded**.

### Storage with redundancy

Using erasure coding at ~1.5× overhead (vs 3× for naive replication):

- Physical storage ≈ 100 EB × 1.5 = **150 EB** of raw disk.

The two headline scaling challenges are therefore: **(a) storing 150 EB durably and
cheaply**, and **(b) indexing 10^14 objects with low-latency lookups**.

---

## 4. API Design

A RESTful HTTP API. Bucket is in the host or path; key is the path.

```
PUT    /{bucket}/{key}          # upload object (body = bytes)
GET    /{bucket}/{key}          # download object (supports Range header)
HEAD   /{bucket}/{key}          # fetch metadata only
DELETE /{bucket}/{key}          # delete object
GET    /{bucket}?prefix=&marker=&max-keys=   # list objects (paginated)

PUT    /{bucket}                # create bucket
DELETE /{bucket}               # delete bucket
```

### Multipart upload

```
POST   /{bucket}/{key}?uploads                 -> uploadId
PUT    /{bucket}/{key}?partNumber=N&uploadId=  -> ETag per part
POST   /{bucket}/{key}?uploadId=  (part list)  -> completes/assembles object
DELETE /{bucket}/{key}?uploadId=               -> abort, free parts
```

**Why multipart matters:** it allows parallel uploads, retry of only the failed part,
and objects larger than a single request can carry. Parts are typically 5 MB–5 GB.

### Auth

Every request is signed (AWS Signature V4): HMAC over the canonical request using the
caller's secret key. The server recomputes the signature to authenticate and to
prevent tampering, then runs authorization (IAM policy + bucket policy + ACL).

---

## 5. High-Level Architecture

```
                       ┌───────────────┐
   Client ──HTTPS──▶   │  Load Balancer │
                       └───────┬───────┘
                               │
                       ┌───────▼────────┐
                       │  API / Front-   │  auth, validation, request routing,
                       │  end Servers    │  multipart orchestration
                       └───┬────────┬───┘
                           │        │
                 ┌─────────▼──┐  ┌──▼───────────────┐
                 │  Metadata   │  │  Storage Service │
                 │  Service    │  │  (data plane)    │
                 │ (key→loc,   │  │  writes/reads    │
                 │  sharded KV)│  │  object bytes    │
                 └──────┬──────┘  └───┬───────┬──────┘
                        │             │       │
                 ┌──────▼──────┐  ┌───▼──┐ ┌──▼───┐   ... thousands of nodes
                 │ Metadata DB │  │ Data  │ │ Data │
                 │  shards     │  │ node  │ │ node │  (disks + erasure-coded chunks)
                 └─────────────┘  └───────┘ └──────┘

   Cross-cutting: Placement/Allocation service, Background jobs
   (repair, GC, lifecycle, rebalancing), Billing/Usage, Monitoring.
```

### Components

1. **Load balancer** — spreads traffic across stateless front-end servers; DNS-based
   geo-routing to the nearest region.
2. **Front-end (API) servers** — stateless. Terminate TLS, authenticate/authorize,
   validate, and coordinate the read/write path. Horizontally scalable behind the LB.
3. **Metadata service** — maps `(bucket, key, version) → object metadata + list of
   chunk locations`. Backed by a sharded, replicated key-value store. This is the
   index of the whole system.
4. **Storage service (data plane)** — the fleet of storage nodes that persist the
   actual object bytes as erasure-coded (or replicated) chunks across many disks,
   racks, and availability zones.
5. **Placement / allocation service** — decides which storage nodes/disks a new object
   should be written to (capacity-aware, failure-domain-aware).
6. **Background services** — durability auditor/repair, garbage collector, lifecycle
   transitions (e.g., to cold storage), rebalancer, and replication.

**Key separation:** the **data plane** (moving bytes) is decoupled from the
**metadata/control plane** (the index and lookups). They scale independently.

---

## 6. Data Model & Metadata

### Logical model

- **Bucket**: `{ bucket_id, name (globally unique), owner, region, policy, versioning_flag, created_at }`
- **Object (version)**:

```
{
  bucket_id, key, version_id,
  size, content_type, etag/checksum,
  storage_class,           // STANDARD, IA, GLACIER...
  chunk_layout: [ {chunk_id, storage_node_ids[], offset, len, ec_group} ],
  user_metadata: {...},
  acl_ref,
  created_at, is_delete_marker
}
```

### Why a KV/NoSQL metadata store (not one big SQL DB)?

- 10^14 rows and 10M QPS cannot fit or be served by a single relational instance.
- Access pattern is a **point lookup by (bucket, key)** plus **prefix range scans**
  for LIST. This is a great fit for a sorted, sharded KV store.

### Partitioning (sharding) the metadata

- **Shard key**: hash of `(bucket_id, key)` for even load distribution on point reads.
- **But LIST needs range scans by prefix**, which pure hashing destroys. Practical
  systems keep keys **sorted within a bucket** and split a bucket's keyspace into
  **range partitions** (like DynamoDB/Bigtable tablets). A hot bucket auto-splits into
  more partitions.
- Each partition is **replicated** (e.g., Raft/Paxos group of 3–5 replicas) for
  durability and availability of metadata, with a leader handling writes.

### LIST implementation

Keys are stored sorted. `LIST prefix=photos/2024/` becomes a range scan
`[photos/2024/, photos/2024/\xff)` returning up to `max-keys`, with a continuation
token (last key returned) for pagination. Delimiter `/` support lets clients emulate
"folders" (common prefixes).

---

## 7. The Write Path (PUT)

1. Client sends `PUT /{bucket}/{key}` with bytes.
2. Front-end authenticates/authorizes and computes a checksum while streaming.
3. Front-end asks the **placement service** for target storage nodes across
   **distinct failure domains** (different racks/AZs).
4. Bytes are split into chunks; each chunk is **erasure-coded** into `k` data + `m`
   parity fragments and written to `k+m` nodes. The write is acknowledged only after a
   **write quorum** of fragments is durably persisted (fsync'd) — this is what gives
   durability.
5. Front-end writes the metadata record (key → chunk layout, checksum, size) to the
   metadata service **as the last, atomic commit step**. The object becomes visible
   only when this metadata commit succeeds → this is the basis of read-after-write
   consistency.
6. Return `200` with the ETag (checksum).

**Overwrite / versioning:** a new PUT to an existing key writes new chunks and commits
a new metadata version. If versioning is on, the old version is retained; otherwise it
is superseded and the old chunks are garbage-collected. The metadata commit is the
single point that flips which version is "current," so readers never see a torn state.

### Large objects (multipart)

Each part is uploaded and stored independently (its own chunks + temporary metadata
keyed by `uploadId`). `CompleteMultipartUpload` validates all part ETags and commits a
single object metadata record referencing all parts' chunks — a cheap metadata
operation, no re-copying of data.

---

## 8. The Read Path (GET)

1. Client sends `GET /{bucket}/{key}` (optionally with a `Range` header).
2. Front-end authenticates, then looks up metadata → chunk layout & storage nodes.
3. Front-end (or a storage coordinator) reads the required chunks. With erasure
   coding, any `k` of the `k+m` fragments reconstruct the data, so a few slow/dead
   nodes don't block the read (**read quorum**; hedged requests reduce tail latency).
4. Verify checksum, stream bytes back. `Range` requests fetch only the relevant chunks.

Because metadata commit is atomic and happens after data is durable, a successful GET
after a successful PUT always returns the latest bytes.

---

## 9. Durability: How We Get to 11 Nines

Durability is *the* defining requirement. Techniques:

- **Redundancy via erasure coding**: e.g., Reed–Solomon `k=10, m=4` (14 fragments,
  tolerate 4 losses) gives ~1.4× storage overhead while surviving multiple
  simultaneous failures — much cheaper than 3× replication for the same durability.
- **Spread across failure domains**: fragments placed on different disks, hosts,
  racks, power/network domains, and **availability zones** so no single failure
  (disk, host, rack, AZ) can lose an object.
- **Continuous integrity auditing (scrubbing)**: background jobs read chunks, verify
  checksums, detect bit rot / lost disks, and **re-replicate/re-encode** to restore the
  target redundancy *before* additional failures accumulate. Fast repair (many nodes
  reconstruct in parallel) keeps the window of vulnerability tiny — this parallel,
  proactive repair is the real driver of the "11 nines" number.
- **End-to-end checksums**: computed on upload, stored, and re-verified on every read
  and every repair, guarding against silent corruption anywhere in the stack.
- **Durable writes**: acknowledge only after data is fsync'd to a write quorum in
  multiple AZs.

**Availability vs. durability:** you can lose *availability* briefly (can't reach an
object) without losing *durability* (the bytes still exist). S3 optimizes hard for
durability and accepts rare, short availability dips.

---

## 10. Consistency Model

Modern S3 provides **strong read-after-write consistency** for PUTs (new and
overwrite) and DELETEs, plus strong consistency for LIST.

- Achieved by making the **metadata commit the single source of truth** and serving it
  from a strongly-consistent, quorum-replicated metadata store (leader-based Raft/Paxos
  per partition). The data is written durably *first*; the metadata flip is atomic and
  linearizable.
- The tricky historical problem was that a distributed metadata cache could serve a
  stale "current version" pointer. The fix is to ensure reads consult the authoritative
  (leader/quorum) metadata or use versioned/validated cache entries so a read never
  precedes the committed write it depends on.

---

## 11. Scaling & Reliability Concerns

### Hot partitions / hot keys
- A single popular object or a bucket with sequential keys ("2024-01-01...",
  "2024-01-02...") can hotspot one partition. Mitigations: automatic partition
  splitting, spreading writes across key prefixes, and **caching hot GETs** (in-memory
  cache tier or a CDN in front).

### Load balancing
- Stateless front-ends behind L7 load balancers; consistent hashing / partition maps
  route metadata requests; placement service balances storage writes by free capacity
  and heat.

### Rebalancing
- As disks fill or nodes are added/removed, a background rebalancer migrates chunks to
  even out capacity and load without downtime.

### Small-object problem
- Billions of tiny objects waste disk (per-object overhead) and metadata. Systems pack
  many small objects into large append-only "extents/blobs" on disk and track
  sub-offsets in metadata to keep disk and IOPS efficient.

### Multi-region
- Buckets live in a home region for locality/compliance. **Cross-region replication**
  asynchronously copies objects to another region for DR and lower global read latency.

---

## 12. Garbage Collection & Lifecycle

- **Deletes are logical first**: remove/hide the metadata pointer, then a background GC
  reclaims chunks no longer referenced by any version or in-flight multipart upload.
  Reference-safe GC prevents deleting chunks a live version still needs.
- **Lifecycle policies**: auto-transition objects to cheaper, colder storage classes
  (Standard → Infrequent Access → Glacier/archival) after N days, or expire them. This
  is a metadata-driven background migration of chunk layout/storage class.

---

## 13. Security

- **In transit**: TLS for all requests.
- **At rest**: server-side encryption (SSE-S3 with service-managed keys, SSE-KMS with
  customer-managed keys, or SSE-C with client-provided keys). Each object encrypted
  with a per-object data key, wrapped by a master key.
- **AuthN**: Signature V4 (HMAC) signing on every request.
- **AuthZ**: layered — IAM policies, bucket policies, ACLs, and "block public access"
  guardrails. Deny by default; explicit deny wins.
- **Auditing**: access logs / CloudTrail for every request.

---

## 14. Observability

- Per-request metrics (latency percentiles, error rates by op), per-partition heat,
  per-disk health/SMART data, durability auditor progress, replication lag.
- Alarms on rising repair backlog, quorum loss, elevated 5xx, and capacity thresholds.

---

## 15. Key Trade-offs Summary

| Decision | Choice | Trade-off |
|---|---|---|
| Redundancy | Erasure coding (k+m) | Lower storage cost, higher CPU + repair complexity vs. plain 3× replication |
| Metadata store | Sharded, quorum-replicated KV | Scales + strongly consistent, but range LIST needs sorted/range partitions |
| Data vs. control plane | Decoupled | Independent scaling, but extra coordination on the write path |
| Consistency | Strong read-after-write | Simpler client semantics, at some latency/coordination cost |
| Object model | Flat, immutable objects (no partial writes) | Simple + massively scalable, but no in-place edits (must re-PUT) |
| Small objects | Packed into large extents | Efficient disk/IOPS, but more bookkeeping in metadata |

---

## 16. Interview Talking-Point Cheat Sheet

- Lead with **requirements + the two hard problems**: 11-nines durability and indexing
  ~10^14 objects.
- **Separate the data plane from the metadata/control plane.**
- Justify **erasure coding across failure domains** + **proactive parallel repair** as
  the source of durability.
- Explain that **atomic metadata commit after durable data write** yields
  **read-after-write consistency**.
- Show you understand **metadata sharding** and why **LIST forces sorted range
  partitions**, not pure hashing.
- Call out **hot partitions, small-object packing, GC/lifecycle, and multipart uploads**
  as the operational realities that separate a toy design from a real one.
