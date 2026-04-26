# Part 22: Object Storage and Large File Handling

User uploads, generated reports, images, videos, backups — files don't fit comfortably in a database, are too big for memory, and need to be served at scale. The industry's answer: **object storage** (S3, GCS, Azure Blob, MinIO).

## What object storage is

An **object store** holds opaque binary blobs (objects) addressed by keys, in containers (buckets). Designed for durability, scale, and cost — not transactions or queries.

```
Bucket: my-app-uploads
└─ user-42/
   ├─ avatar.jpg          ← an object (5 MB)
   ├─ document.pdf        ← an object (12 MB)
   └─ video-2026.mp4      ← an object (1.2 GB)
```

Each object has a **key**, **content**, **metadata** (content type, cache control, custom headers), a **version** (if versioning is enabled), and a **storage class** (Standard, Infrequent Access, Glacier).

It's *not* a filesystem:

- No partial overwrites — you replace the whole object.
- No directory operations (slashes are conventional).
- No hard/symbolic links.
- No POSIX semantics — concurrent writes don't merge; rename is copy-then-delete.

What you get instead: effectively infinite scale (petabytes per bucket), 11 nines durability (S3, via replication and erasure coding), 99.9–99.99% availability, pay-as-you-go pricing (pennies per GB-month), HTTPS, access control, encryption, geographic replication, CDN integration.

Right home for: user uploads, image/video catalogs, backups, log archives, ML datasets, static assets, generated reports.

## When *not* to use it

Don't use object storage for:

- Small frequently-updated data (use a database).
- Data searched by content (use a search engine — [Part 14](./part-14-elasticsearch.md)).
- ACID transactions across multiple objects (use a database).
- Data queried by attributes (object storage is key-only).

The standard pattern: **metadata in your database, blobs in object storage.**

```sql
CREATE TABLE documents (
    id UUID PRIMARY KEY,
    user_id INT NOT NULL,
    filename TEXT NOT NULL,
    s3_key TEXT NOT NULL,
    size_bytes BIGINT NOT NULL,
    content_type TEXT,
    created_at TIMESTAMPTZ DEFAULT NOW()
);
```

Database holds the small queryable data. The file lives at `s3://my-bucket/{s3_key}`.

## Use cases

- **User uploads** — pipeline: user submits → server uploads to object storage → metadata in DB → serve via CDN. Refinement: **direct uploads** (user → S3, bypassing your server).
- **Generated content** — reports, exports, PDFs, transcoded videos. Background workers ([Part 13](./part-13-task-queues.md)) write; the user fetches the URL.
- **Backups and archives** — DB dumps, log archives, compliance retention. Cold tiers (Glacier, ~$1/TB/month) make multi-year affordable.
- **Static assets** — a bucket can serve a website or JS bundle directly. CDN in front.
- **Data lakes** — billions of rows of CSV/Parquet, queried by Athena, BigQuery, Snowflake, Spark.

## Working with object storage

The S3 API dominates; most other services (R2, B2, MinIO) are S3-compatible.

```python
import boto3
s3 = boto3.client("s3")

# Upload a small file
s3.upload_file("local.jpg", "my-bucket", "user-42/avatar.jpg",
               ExtraArgs={"ContentType": "image/jpeg",
                          "CacheControl": "public, max-age=86400"})

# Download
s3.download_file("my-bucket", "user-42/avatar.jpg", "local.jpg")

# Delete
s3.delete_object(Bucket="my-bucket", Key="user-42/avatar.jpg")

# List
resp = s3.list_objects_v2(Bucket="my-bucket", Prefix="user-42/")
for obj in resp.get("Contents", []):
    print(obj["Key"], obj["Size"])
```

That's most cases. Things get interesting when files are *large*.

## The problem with large files

A naive 2 GB upload:

```python
@app.post("/upload")
def upload():
    data = request.body  # 🚨 reads entire 2 GB into memory
    s3.put_object(Bucket="my-bucket", Key="x.mp4", Body=data)
    return {"ok": True}
```

What goes wrong: memory blowup (three concurrent uploads OOM the server), long blocking, no resumption (a network blip restarts everything), no progress feedback, reverse proxy timeouts (Nginx, CloudFront cut the connection).

Fixes: streaming, multipart uploads, direct uploads. Often all three.

## Streaming uploads

Process the body as it arrives, in chunks.

```python
@app.post("/upload")
def upload():
    upload_id = generate_id()
    with open(f"/tmp/{upload_id}", "wb") as f:
        for chunk in request.stream(chunk_size=64 * 1024):
            f.write(chunk)
    s3.upload_file(f"/tmp/{upload_id}", "my-bucket", f"uploads/{upload_id}")
    os.remove(f"/tmp/{upload_id}")
    return {"id": upload_id}
```

Better — stream straight to S3, no temp file:

```python
import boto3
s3 = boto3.client("s3")

@app.post("/upload")
def upload():
    upload_id = generate_id()
    s3.upload_fileobj(request.stream, "my-bucket", f"uploads/{upload_id}")
    return {"id": upload_id}
```

`upload_fileobj` reads incrementally and uses multipart under the hood. Constant memory regardless of file size.

Configure the proxy for large bodies. Nginx: `client_max_body_size 5G;`. FastAPI/Starlette stream by default; check platform limits (CloudFront, Cloudflare, ALB cap around 5–10 GB).

## Streaming downloads

Same idea reversed.

```python
@app.get("/download/<key>")
def download(key):
    obj = s3.get_object(Bucket="my-bucket", Key=key)
    def generate():
        for chunk in obj["Body"].iter_chunks(chunk_size=64 * 1024):
            yield chunk
    return Response(generate(), content_type=obj["ContentType"])
```

User starts receiving bytes immediately; server uses kilobytes of memory. In production, you usually wouldn't proxy downloads at all — see "Pre-signed URLs" below.

## Multipart uploads

For files above a few hundred MB, S3's **multipart upload** API splits the file into parts (5 MB to 5 GB each, max 10,000 per object), uploaded in parallel, reassembled by S3.

```python
import boto3
s3 = boto3.client("s3")

bucket = "my-bucket"
key = "big-video.mp4"

resp = s3.create_multipart_upload(Bucket=bucket, Key=key)
upload_id = resp["UploadId"]

parts = []
part_number = 1
chunk_size = 8 * 1024 * 1024  # 8 MB chunks

with open("big-video.mp4", "rb") as f:
    while True:
        data = f.read(chunk_size)
        if not data:
            break
        part = s3.upload_part(
            Bucket=bucket, Key=key,
            PartNumber=part_number, UploadId=upload_id,
            Body=data,
        )
        parts.append({"PartNumber": part_number, "ETag": part["ETag"]})
        part_number += 1

s3.complete_multipart_upload(
    Bucket=bucket, Key=key, UploadId=upload_id,
    MultipartUpload={"Parts": parts},
)
```

Why it matters: parallel parts saturate bandwidth; retry one failed part instead of the whole upload; bounded memory; multi-hour uploads survive network blips.

The high-level helpers (`upload_file`, `upload_fileobj`) auto-multipart above a threshold. Write the low-level code only for things like custom progress reporting or resumable client uploads.

### Cleanup

Failed multipart uploads leave **orphaned parts** you pay for. Set a lifecycle rule:

```json
{
  "Rules": [{
    "Status": "Enabled",
    "AbortIncompleteMultipartUpload": { "DaysAfterInitiation": 7 }
  }]
}
```

## Pre-signed URLs and direct uploads

Ideal at scale: **the user uploads directly to S3, never touching your server.**

1. Browser asks server: "I want to upload `video.mp4` (2 GB)."
2. Server generates a **pre-signed URL** — a temporary signed URL granting upload to a specific key.
3. Server returns the URL.
4. Browser uploads directly to S3.
5. Browser tells server: "done, here's the key."
6. Server records metadata.

```python
@app.post("/uploads/init")
def init_upload(req):
    user = req.user
    key = f"user-{user.id}/{uuid4()}"
    url = s3.generate_presigned_url(
        "put_object",
        Params={"Bucket": "my-bucket", "Key": key, "ContentType": "video/mp4"},
        ExpiresIn=3600,
    )
    return {"upload_url": url, "key": key}
```

Browser:

```javascript
const { upload_url, key } = await fetch("/uploads/init", { method: "POST" }).then(r => r.json());
await fetch(upload_url, { method: "PUT", body: file, headers: { "Content-Type": "video/mp4" }});
await fetch("/uploads/finalize", {
  method: "POST",
  body: JSON.stringify({ key, filename: file.name, size: file.size }),
});
```

No bytes through your server, no bandwidth/memory cost, arbitrarily large files, better latency (S3 has more edges than you), parallel uploads scale trivially.

For multipart from the browser, generate pre-signed URLs per part and let the client orchestrate. Libraries like Uppy and react-dropzone do this out of the box.

### Pre-signed download URLs

Same idea reversed: a temporary read URL for a private object.

```python
url = s3.generate_presigned_url(
    "get_object",
    Params={"Bucket": "my-bucket", "Key": "user-42/private.pdf"},
    ExpiresIn=600,  # 10 minutes
)
```

User clicks Download → server returns URL → browser fetches from S3. For public assets, just make the bucket/object public and front it with a CDN.

## Chunked uploads (browser-driven)

Independent of S3 multipart, you may want a **resumable** client protocol:

- Client computes a hash or unique upload ID.
- Client uploads numbered chunks.
- Server stores chunks; on failure, client asks "which do you have?" and re-uploads the missing ones.
- Server reassembles (or finalizes the multipart upload).

[tus](https://tus.io/) is a popular standard with client and server libraries. Worth implementing for any UX involving big uploads on flaky networks.

## Performance and cost

### Bandwidth

Egress is expensive. S3 charges nothing to upload, ~$0.09/GB to download to the internet. A 100 MB video served 1M times = 100 TB = $9,000. Use a CDN.

### Storage classes

- **Standard** — frequent access, ~$0.023/GB/month.
- **Standard-IA / One Zone-IA** — infrequent, lower per-GB but retrieval fee.
- **Glacier / Deep Archive** — archival, ~$0.004/$0.001 per GB/month, slow retrieval (minutes to hours).

Lifecycle policies auto-transition: "after 30 days → IA; after 90 days → Glacier."

### Multipart thresholds

boto3 defaults: 8 MB threshold and chunk size. Tunable:

```python
from boto3.s3.transfer import TransferConfig
config = TransferConfig(
    multipart_threshold=64 * 1024 * 1024,  # 64 MB
    multipart_chunksize=16 * 1024 * 1024,
    max_concurrency=10,
    use_threads=True,
)
s3.upload_file("big.mp4", "bucket", "key", Config=config)
```

Large files on fast networks: bigger parts, more concurrency. Mobile clients on flaky networks: smaller parts so retries are cheap.

### Request rate limits

S3 supports 3,500 PUT/COPY/POST/DELETE and 5,500 GET/HEAD per second per prefix. Above that: 503s. Modern S3 distributes across prefixes automatically; very high-traffic workloads may still need conscious key design.

## Security

### Bucket permissions

Default to private. *Public buckets cause data leaks.* Audit with S3 Block Public Access, AWS Config, GCP Security Health Analytics.

For per-object access: IAM policies (your app's role grants bucket access), bucket policies, pre-signed URLs (time-limited, scoped), CloudFront signed URLs/cookies for CDN-fronted content.

### Server-side encryption

- **SSE-S3** — S3 manages keys; transparent.
- **SSE-KMS** — keys in KMS; auditable, granular control.
- **SSE-C** — you provide the key per request.

Enable at the bucket level so all uploads are encrypted automatically.

### TLS

S3 traffic is HTTPS by default. Block plain HTTP at the bucket policy:

```json
{
  "Effect": "Deny",
  "Principal": "*",
  "Action": "s3:*",
  "Resource": "arn:aws:s3:::my-bucket/*",
  "Condition": { "Bool": { "aws:SecureTransport": "false" } }
}
```

### Validation of uploaded content

Pre-signed URLs upload whatever the client sends. Validate:

- **File type** by content sniffing, not extension. A `.jpg` can hold executable code.
- **File size** — pre-signed URLs can include `ContentLength` constraints.
- **Virus scanning** for files re-served to other users.
- **Image/video processing** in a sandboxed worker (malicious files crash decoders).

The pattern: upload to a quarantine bucket → worker validates and processes → on success, copy to production and update DB; on failure, delete.

## Common mistakes

- **Files in the database.** Postgres handles small `bytea` columns; at scale (or files >1 MB) it kills DB performance, backup time, replication lag. Files in object storage; pointers in the DB.
- **Reading entire uploads into memory.** Stream with `upload_fileobj`.
- **Proxying downloads through your server.** Wastes bandwidth, memory, connection slots. Use pre-signed URLs or a CDN.
- **Public buckets by accident.** Hundreds of breaches start here. Default to private; enable Block Public Access at the account level.
- **Trusting client filenames.** `avatar.exe.jpg` — preserve the original in metadata, generate your own key (UUID, content hash).
- **Not cleaning up incomplete multipart uploads.** They linger and you pay. Lifecycle rules.
- **No CDN in front of public assets.** Direct S3 egress is expensive at scale.
- **Synchronous post-processing in the upload handler.** A 2 GB upload finishes; transcoding runs 20 minutes; the request hangs. Push to a queue ([Part 13](./part-13-task-queues.md)).
- **No `Content-Type` on uploads.** S3 stores `application/octet-stream`; browsers download instead of displaying.
- **Trusting durability blindly.** "S3 has 11 nines, no need for backups." That covers data S3 has — not human deletes/overwrites. Enable versioning; consider cross-region replication for critical data.

## Exercises

1. Design the upload flow for a service that accepts videos up to 5 GB. List every component (browser, server, S3, queue, worker), where each lives, what HTTP requests are made, and how to handle a client whose internet drops 80% through.

2. Your S3 bill jumped 10× last month. List five possible causes (be specific) and the metric or console view to check for each.

3. A user reports: "I uploaded a profile picture but I see someone else's photo on my profile." Walk through possible causes in object storage and DB metadata. Which would you investigate first, and what would you check?

When you're ready, continue to [Part 23: Real-Time Backend Systems](./part-23-real-time.md).
