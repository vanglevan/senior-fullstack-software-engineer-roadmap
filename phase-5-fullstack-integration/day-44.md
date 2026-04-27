# Day 44 — File Upload & Download

## 🎯 Mục tiêu hôm nay

- Implement multipart file upload với Spring Boot 4
- Streaming download (large file, không load hết vào RAM)
- Validate file (size, MIME type, magic bytes)
- Resumable / chunked upload (TUS protocol intro)
- Storage abstraction: local filesystem vs S3-compatible (MinIO)
- Frontend upload UX: progress bar, drag-drop, preview

**Time budget**: 5-6 giờ

---

## 📚 Lý thuyết (45 min)

### Storage strategies

| Strategy | Pros | Cons | Khi nào dùng |
|---|---|---|---|
| **DB BLOB** | Transactional, backup chung DB | Chậm, DB size phình | File < 1MB, ít file |
| **Local filesystem** | Đơn giản, fast | Không scale (single node) | Dev, single-server |
| **Object Storage** (S3/MinIO) | Scale ∞, CDN-ready | Cần SDK, eventual consistency | **Production** |

**Khuyến nghị**: dev với local FS, production với S3-compatible. Dùng abstraction interface để switch dễ.

### Security checklist

1. ✅ **Validate MIME type** từ Content-Type **VÀ** magic bytes (Tika), không tin extension
2. ✅ **Size limit** (Spring: `spring.servlet.multipart.max-file-size`)
3. ✅ **Sanitize filename** (block `../`, control chars)
4. ✅ **Content-Disposition: attachment** cho download (tránh XSS qua HTML upload)
5. ✅ **Random filename khi lưu** (`UUID + ext`), giữ original name trong DB
6. ✅ **Anti-virus scan** (ClamAV) cho production
7. ✅ **Per-user quota** (DB column tracking)

---

## 🧪 Code-along Backend (90 min)

### 1. Storage abstraction

```java
public interface FileStorage {
    StoredFile store(InputStream in, String originalName, String contentType, long size);
    InputStream retrieve(String storageKey);
    void delete(String storageKey);
}

public record StoredFile(String storageKey, long size, String contentType, String checksumSha256) {}
```

### 2. Local FS implementation

```java
@Component
@ConditionalOnProperty(name = "app.storage.type", havingValue = "local", matchIfMissing = true)
public class LocalFileStorage implements FileStorage {

    private final Path root;

    public LocalFileStorage(@Value("${app.storage.local.path}") String path) throws IOException {
        this.root = Path.of(path);
        Files.createDirectories(root);
    }

    @Override
    public StoredFile store(InputStream in, String originalName, String contentType, long size) {
        String key = UUID.randomUUID().toString();
        Path target = root.resolve(key.substring(0, 2)).resolve(key); // shard 2 ký tự đầu
        try {
            Files.createDirectories(target.getParent());
            var digest = MessageDigest.getInstance("SHA-256");
            try (var dis = new DigestInputStream(in, digest);
                 var out = Files.newOutputStream(target)) {
                dis.transferTo(out);
            }
            String hash = HexFormat.of().formatHex(digest.digest());
            return new StoredFile(key, Files.size(target), contentType, hash);
        } catch (Exception e) {
            throw new StorageException("Failed to store file", e);
        }
    }

    @Override
    public InputStream retrieve(String key) {
        Path p = root.resolve(key.substring(0, 2)).resolve(key);
        try { return Files.newInputStream(p); }
        catch (IOException e) { throw new StorageException("Not found: " + key, e); }
    }

    @Override
    public void delete(String key) {
        try { Files.deleteIfExists(root.resolve(key.substring(0, 2)).resolve(key)); }
        catch (IOException ignored) {}
    }
}
```

### 3. S3 implementation (AWS SDK v2)

```java
@Component
@ConditionalOnProperty(name = "app.storage.type", havingValue = "s3")
@RequiredArgsConstructor
public class S3FileStorage implements FileStorage {
    private final S3Client s3;

    @Value("${app.storage.s3.bucket}") private String bucket;

    @Override
    public StoredFile store(InputStream in, String originalName, String contentType, long size) {
        String key = "uploads/" + UUID.randomUUID();
        s3.putObject(
            PutObjectRequest.builder()
                .bucket(bucket).key(key).contentType(contentType).contentLength(size)
                .build(),
            RequestBody.fromInputStream(in, size)
        );
        // Checksum: dùng head + ETag (md5) hoặc x-amz-checksum-sha256
        var head = s3.headObject(HeadObjectRequest.builder().bucket(bucket).key(key).build());
        return new StoredFile(key, head.contentLength(), contentType, head.checksumSHA256());
    }

    @Override
    public InputStream retrieve(String key) {
        return s3.getObject(GetObjectRequest.builder().bucket(bucket).key(key).build());
    }

    @Override
    public void delete(String key) {
        s3.deleteObject(DeleteObjectRequest.builder().bucket(bucket).key(key).build());
    }
}
```

### 4. Validator với Apache Tika

```java
@Component
public class FileValidator {
    private final Tika tika = new Tika();
    private static final Set<String> ALLOWED = Set.of(
        "image/png", "image/jpeg", "image/webp", "application/pdf"
    );

    public String detectAndValidate(InputStream in, String declaredType) throws IOException {
        // BufferedInputStream để mark/reset
        var bis = new BufferedInputStream(in);
        bis.mark(8192);
        String detected = tika.detect(bis);
        bis.reset();

        if (!ALLOWED.contains(detected)) {
            throw new InvalidFileException("Unsupported type: " + detected);
        }
        if (declaredType != null && !declaredType.equals(detected)) {
            // log mismatch (potential attack)
        }
        return detected;
    }
}
```

### 5. Controller

```java
@RestController
@RequestMapping("/api/files")
@RequiredArgsConstructor
public class FileController {

    private final FileStorage storage;
    private final FileValidator validator;
    private final FileMetadataRepository metaRepo;

    @PostMapping(consumes = MediaType.MULTIPART_FORM_DATA_VALUE)
    public ResponseEntity<FileResponse> upload(
        @RequestParam("file") MultipartFile file,
        @AuthenticationPrincipal Jwt jwt
    ) throws IOException {
        if (file.isEmpty()) throw new InvalidFileException("Empty file");
        if (file.getSize() > 50 * 1024 * 1024) throw new InvalidFileException("Max 50MB");

        try (var in = file.getInputStream()) {
            String mime = validator.detectAndValidate(in, file.getContentType());
            try (var in2 = file.getInputStream()) {
                var stored = storage.store(in2, file.getOriginalFilename(), mime, file.getSize());

                var meta = new FileMetadata();
                meta.setStorageKey(stored.storageKey());
                meta.setOriginalName(sanitize(file.getOriginalFilename()));
                meta.setContentType(mime);
                meta.setSize(stored.size());
                meta.setChecksum(stored.checksumSha256());
                meta.setUploadedBy(UUID.fromString(jwt.getSubject()));
                metaRepo.save(meta);

                return ResponseEntity
                    .created(URI.create("/api/files/" + meta.getId()))
                    .body(FileResponse.from(meta));
            }
        }
    }

    @GetMapping("/{id}")
    public ResponseEntity<StreamingResponseBody> download(@PathVariable UUID id) {
        var meta = metaRepo.findById(id).orElseThrow();
        StreamingResponseBody body = out -> {
            try (var in = storage.retrieve(meta.getStorageKey())) {
                in.transferTo(out);
            }
        };
        return ResponseEntity.ok()
            .contentType(MediaType.parseMediaType(meta.getContentType()))
            .header(HttpHeaders.CONTENT_DISPOSITION,
                "attachment; filename=\"" + encodeRfc5987(meta.getOriginalName()) + "\"")
            .header(HttpHeaders.ETAG, "\"" + meta.getChecksum() + "\"")
            .contentLength(meta.getSize())
            .body(body);
    }

    private static String sanitize(String name) {
        if (name == null) return "file";
        return name.replaceAll("[^a-zA-Z0-9._-]", "_").replaceAll("\\.\\.", "_");
    }

    private static String encodeRfc5987(String s) {
        return URLEncoder.encode(s, StandardCharsets.UTF_8).replace("+", "%20");
    }
}
```

### Application.yml

```yaml
spring:
  servlet:
    multipart:
      max-file-size: 50MB
      max-request-size: 60MB
      file-size-threshold: 2MB    # ghi vào disk khi vượt threshold

app:
  storage:
    type: local                   # hoặc s3
    local:
      path: /var/data/taskflow/uploads
    s3:
      bucket: taskflow-files
      region: ap-southeast-1
```

---

## 🧪 Code-along Frontend (60 min)

### Upload component với progress (Angular 21 Signals)

```typescript
@Component({
  selector: 'app-file-upload',
  template: `
    <div class="dropzone"
         [class.drag-over]="isDragging()"
         (dragover)="$event.preventDefault(); isDragging.set(true)"
         (dragleave)="isDragging.set(false)"
         (drop)="onDrop($event)">
      <input #input type="file" (change)="onSelect($event)" hidden />
      <button (click)="input.click()">Chọn file hoặc kéo thả</button>
    </div>

    @for (item of uploads(); track item.id) {
      <div class="upload-item">
        <span>{{ item.name }}</span>
        <progress [value]="item.progress" max="100"></progress>
        <span>{{ item.progress }}%</span>
        @if (item.status === 'error') {
          <button (click)="retry(item)">Retry</button>
        }
      </div>
    }
  `
})
export class FileUploadComponent {
  private http = inject(HttpClient);
  isDragging = signal(false);
  uploads = signal<UploadItem[]>([]);

  onDrop(e: DragEvent) {
    e.preventDefault();
    this.isDragging.set(false);
    if (e.dataTransfer?.files) this.uploadFiles(Array.from(e.dataTransfer.files));
  }

  onSelect(e: Event) {
    const input = e.target as HTMLInputElement;
    if (input.files) this.uploadFiles(Array.from(input.files));
  }

  private uploadFiles(files: File[]) {
    files.forEach(f => this.uploadOne(f));
  }

  private uploadOne(file: File) {
    const id = crypto.randomUUID();
    const item: UploadItem = { id, name: file.name, progress: 0, status: 'uploading' };
    this.uploads.update(u => [...u, item]);

    const form = new FormData();
    form.append('file', file);

    this.http.post<FileResponse>('/api/files', form, {
      reportProgress: true,
      observe: 'events'
    }).subscribe({
      next: ev => {
        if (ev.type === HttpEventType.UploadProgress && ev.total) {
          const pct = Math.round((ev.loaded / ev.total) * 100);
          this.uploads.update(u => u.map(x => x.id === id ? { ...x, progress: pct } : x));
        } else if (ev.type === HttpEventType.Response) {
          this.uploads.update(u => u.map(x =>
            x.id === id ? { ...x, status: 'done', progress: 100, response: ev.body! } : x));
        }
      },
      error: () => this.uploads.update(u => u.map(x =>
        x.id === id ? { ...x, status: 'error' } : x))
    });
  }
}
```

---

## 🟢 Bài tập cơ bản (45 min)

1. Upload PNG với extension đổi thành `.exe` → verify backend reject (Tika detect đúng image/png).
2. Upload file > 50MB → verify 413 Payload Too Large.
3. Download file có tên unicode (`báo cáo.pdf`) → kiểm tra browser save đúng tên.

## 🟡 Bài tập trung bình (75 min)

1. **Image thumbnail**: Khi upload image, generate thumbnail 200x200 (Thumbnailator lib) lưu cùng storage, return cả 2 URLs.
2. **Pre-signed URL** (nếu dùng S3): client upload trực tiếp lên S3 không qua Spring Boot:
   - BE generate presigned PUT URL (5 min TTL)
   - FE PUT trực tiếp lên S3
   - Sau khi xong gọi `POST /api/files/confirm` để BE save metadata

## 🔴 Bài tập nâng cao (90 min)

**Resumable upload (chunked)**:
- Chia file FE thành chunks 5MB
- BE endpoint `POST /api/files/init` → trả uploadId
- `PUT /api/files/{uploadId}/chunks/{n}` → upload từng chunk
- `POST /api/files/{uploadId}/complete` → ghép chunks lại (hoặc dùng S3 multipart upload)
- FE: nếu network fail giữa chừng → resume từ chunk cuối thành công

---

## 🤖 AI Pair Programming Task (mandatory)

**Prompt**:
> "Generate Spring Boot integration test cho FileController dùng Testcontainers + MinIO container.
> Cases:
> 1. Upload PNG hợp lệ → 201 + metadata in DB + object in MinIO
> 2. Upload file fake extension (PNG bytes nhưng tên `.exe`) → vẫn detect đúng image/png
> 3. Upload file > limit → 413
> 4. Download file → bytes match upload, ETag = SHA-256
> 5. Concurrent 10 uploads → all succeed, no race
>
> Dùng JUnit 5, AssertJ, MockMvc + multipart."

---

## ✅ Self-check

- [ ] Phân biệt được khi nào upload qua server (proxy) vs presigned URL (direct)
- [ ] Validate file dùng magic bytes thay vì chỉ extension
- [ ] Streaming download không load hết vào RAM
- [ ] Frontend hiển thị progress chính xác
- [ ] Hiểu trade-off giữa local FS, DB BLOB, và Object Storage

## 📎 References

- [Spring Multipart Docs](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-servlet/multipart.html)
- [Apache Tika File Detection](https://tika.apache.org/)
- [TUS Protocol — Resumable Uploads](https://tus.io/)
- [AWS S3 Multipart Upload](https://docs.aws.amazon.com/AmazonS3/latest/userguide/mpuoverview.html)

## 📝 Daily journal

> File handling là nơi dễ bị attack nhất (XSS, path traversal, DoS qua file lớn). List 5 attack vectors và mitigation tương ứng vào journal.
