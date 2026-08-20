# THUMBOR CDN — SURGERY ON A BEATING HEART
### Nhật Ký Phẫu Thuật Hệ Thống Image Delivery Đang Chạy Production

> *Disclaimer: This engineering post-mortem document has been sanitized for confidentiality and NDA compliance. All proprietary business names, internal domains, and system paths have been generalized. The architectural analysis, queueing models, benchmarks, and root-cause investigations reflect authentic production experience.*

> *"Khó nhất không phải là sửa một hệ thống hỏng. Khó nhất là sửa một hệ thống đang chạy — mà không được phép tắt nó."*

**Ngày thực hiện:** 20/03/2026  
**Hệ thống:** Enterprise Fitness CRM / Member Management System — PHP Legacy (EOL)  
**Stack:** PHP 8 / Laravel + Thumbor 7.7.4 + nginx proxy-cache + Docker Compose  
**Kết quả:** ✅ Go/No-Go APPROVED — **176× speedup** (warm cache), **4.3× cold cache**, 200/200 URL parity  

---

## LỜI MỞ ĐẦU: KHI BỆNH NHÂN KHÔNG THỂ GÂY MÊ

Tháng 3/2026. Hệ thống CRM quản lý hội viên — một hệ thống legacy PHP đang trong giai đoạn EOL (End-of-Life) — bắt đầu nhận được báo cáo: ảnh load chậm, đôi khi timeout 20-30 giây. Người dùng cuối (nhân viên vận hành, huấn luyện viên) phàn nàn. Ban quản lý hỏi.

Phẫu thuật viên trong trường hợp này không có quyền lựa chọn sang trọng của một bệnh viện bình thường: gây mê toàn thân, mổ xẻ thoải mái, vá lại, thức dậy là xong. Hệ thống này đang phục vụ request thật, từ người dùng thật, mỗi phút mỗi giờ.

**Surgery on a beating heart.** Không tắt production. Không có maintenance window. Không có staging environment hoàn chỉnh. Chỉ có một bộ công cụ chẩn đoán, một mớ log, và kỷ luật không được làm hỏng thứ đang chạy được.

Document này ghi lại toàn bộ quá trình — từ điểm xuất phát không biết vấn đề ở đâu, qua từng lớp điều tra, đến quyết định dừng tay đúng lúc. Mục tiêu không chỉ là fix. Mục tiêu là **học cách tư duy khi fix**.

---

## PHẦN I: KHÁM NGHIỆM HIỆN TRƯỜNG

### 1.1 Bản đồ hệ thống lúc tiếp nhận

```
Internet → nginx (CDN proxy, port 80/443)
         → PHP Laravel (CdnImageController)
         → file_get_contents(thumbor_url)
         → Thumbor container (port 8000)
         → fetch source image from Storage
         → PIL resize
         → return to PHP
         → return to browser
```

Nghe có vẻ đơn giản. Nhưng thực tế là:

```mermaid
graph TD
    A["Browser request /cdn/image?w=400&h=300"] --> B["nginx reverse proxy"]
    B --> C["PHP CdnImageController::index()"]
    C --> D["file_get_contents(thumbor_url)"]
    C --> E["get_headers(thumbor_url, 1) ← BUG"]
    D --> F["Thumbor :8000"]
    E --> F
    F --> G["fetch source from Storage S3/MinIO/Local"]
    G --> H["PIL decode + resize"]
    H --> F
    F --> D
    F --> E
    D --> C
    E --> C
    C --> B
    B --> A

    style E fill:#ff6b6b,color:#fff
    style D fill:#ffa94d,color:#fff
```

**Phát hiện ngay lập tức:** PHP gọi Thumbor **hai lần** cho mỗi request ảnh — một lần `file_get_contents()` để lấy nội dung, một lần `get_headers()` để lấy Content-Type. Đây là double-call bug.

### 1.2 Tình trạng container lúc tiếp nhận

| Container | Image | Port | Processes | RAM | Trạng thái |
|-----------|-------|------|-----------|-----|-----------|
| `romantic_mayer` | Python 2 Thumbor (unknown) | 8000:? | 1 | 2.0 GiB (no limit) | Serving traffic |
| `thumbor_thumbor_1` | `minimalcompact/thumbor:latest` | **NONE** | 16 | 1.9 GiB / 8 GiB | **Idle — port chưa publish** |
| `thumbor_nginx-proxy_1` | nginx | 8888:80 | 32 | 153 MiB | Idle (chờ thumbor_1) |

> [!CAUTION]
> **`romantic_mayer` không có memory limit.** Container này chạy Python 2, 1 process, không cache. Nếu traffic tăng hoặc memory leak xảy ra, nó có thể nuốt hết 15.61 GiB RAM server mà Docker không có cơ chế dừng. Đây là quả bom hẹn giờ, không phải cảnh báo lý thuyết.

**Câu hỏi đầu tiên mà bất kỳ senior nào cũng sẽ hỏi:**

*"Tại sao `thumbor_thumbor_1` với 16 processes và nginx proxy-cache đã được setup sẵn, nhưng lại không có port binding? Ai setup cái này và tại sao không bật?"*

Câu trả lời: không rõ. File `docker-compose.yml` gốc có cấu hình `8000:80`, conflict với `romantic_mayer`. Người deploy trước đó có thể đã nhận ra conflict, đổi port thành `8888:80` trong compose file, nhưng quên (hoặc sợ) restart container.

**Bài học #1:** Legacy system thường chứa những thứ *gần đúng nhưng không hoàn toàn đúng* — setup đúng 80%, còn 20% bị bỏ dở vì sợ rủi ro. Nhiệm vụ của maintainer là tìm ra 20% đó.

---

## PHẦN II: ĐIỀU TRA TẦNG 1 — LỖI PHP VÀ NHỮNG GIẢ THUYẾT SAI

### 2.1 Double-Call Bug — Root Cause

Code gốc trong tất cả method của `CdnImageController`:

```php
// ❌ CODE GỐC — GỌI THUMBOR 2 LẦN CHO 1 REQUEST
$body = file_get_contents($url);                    // Gọi lần 1: lấy body
$headers = get_headers($url, 1);                    // Gọi lần 2: lấy header
$contentType = $headers['Content-Type'] ?? 'application/octet-stream';
return response()->make($body, 200)->header('Content-Type', $contentType);
```

**Tại sao người viết code làm vậy?** Không phải họ dở. Họ không biết rằng PHP stream wrapper (`file_get_contents` với HTTP) tự động populate biến magic `$http_response_header` trong local scope. Với PHP developer không có background về stream wrapper, cách "tự nhiên" nhất để lấy header là gọi `get_headers()` riêng.

**Hậu quả:** Mỗi request ảnh = 2 round-trips HTTP đến Thumbor. Với latency trung bình 2.245s/request, tức là người dùng chịu tổng 4.49s cho một ảnh, dù chỉ nhận được 2.245s của work thực sự.

### 2.2 Những Giả Thuyết Sai — Bản Đồ Các Con Đường Không Dẫn Đến Đích

Đây là phần quan trọng nhất trong toàn bộ case study này, vì nó phản ánh **tư duy điều tra thực tế** — không phải tư duy hồi tưởng sau khi đã biết đáp án.

```mermaid
flowchart TD
    START["🚨 Triệu chứng: ảnh load 10-20s, timeout"] --> H1
    START --> H2
    START --> H3

    H1["Giả thuyết 1: Thumbor bị overload\nchưa đủ processes"] -->|"Kiểm tra: docker stats"| R1["thumbor_thumbor_1: 0% CPU\nIDLE hoàn toàn"]
    R1 -->|"❌ Bác bỏ"| NEXT1["Không phải overload"]

    H2["Giả thuyết 2: Network issue\ngiữa PHP và Thumbor"] -->|"Kiểm tra: curl localhost:8888"| R2["Connection refused\nPort chưa publish!"]
    R2 -->|"⚠️ Gần đúng nhưng sai hướng"| NEXT2["Port issue → dẫn đến\nnhầm lẫn container"]

    H3["Giả thuyết 3: Cache bị đầy\nThumbor disk full"] -->|"Kiểm tra: du -xhd1 /cache"| R3["411MB / cấu hình 10GB\nChỉ 4% đầy"]
    R3 -->|"❌ Bác bỏ"| NEXT3["Không phải disk"]

    NEXT2 --> H4["Giả thuyết 4: thumbor_thumbor_1\nbị lỗi config, cần rebuild"]
    H4 -->|"Kiểm tra: docker exec curl localhost:80"| R4["HTTP 200 OK\nContainer hoàn toàn HEALTHY"]
    R4 -->|"💡 AHA! Port binding, không phải config"| TRUTH

    TRUTH["✅ Root Cause thực sự:\nPort 8888 không được bind\nPortBindings = {}\nTraffic đang đi vào romantic_mayer\n(Python 2, 1 process, no cache)"]

    style TRUTH fill:#51cf66,color:#fff
    style H4 fill:#ffd43b,color:#333
    style R2 fill:#ffa94d,color:#fff
```

**Khoảnh khắc "curl falsification":** Khi `curl localhost:8888` trả về Connection refused, giả thuyết đầu tiên là container bị lỗi. Nhưng kiểm tra bằng `docker exec thumbor_thumbor_1 curl localhost:80` — container phản hồi hoàn hảo. Container không hỏng. Chỉ là port chưa được bind ra ngoài.

**Bài học #2:** Khi gặp "Connection Refused", đừng nhảy ngay vào kết luận "service hỏng". Hỏi: *"Tôi đang connect từ đâu vào đâu? Transport layer hay Application layer đang fail?"* `PortBindings: {}` là config issue, không phải application issue.

### 2.3 Chiến lược AI Orchestration — Dẫn AI hay bị AI dẫn?

Trong suốt quá trình điều tra này, có một meta-lesson quan trọng về cách sử dụng AI để hỗ trợ troubleshooting:

**Sai lầm phổ biến:** Dump toàn bộ log vào AI và hỏi "cái này bị sao?". AI sẽ trả lời — nhưng câu trả lời sẽ chạy theo narrative của log, không phải theo logic của problem space.

**Cách đúng:** Dùng AI như một đối tác phân tích có kiến thức rộng nhưng không có context về hệ thống của bạn. Bạn phải là người:
1. Đặt hypothesis trước khi hỏi AI
2. Dùng AI để kiểm chứng hoặc bác bỏ hypothesis đó
3. Phân tích kết quả kiểm chứng và điều chỉnh hypothesis

Trong case này, lần đầu tiên khi AI phân tích double-call bug, phần quan trọng không phải là "AI tìm ra bug" — mà là việc AI giải thích *tại sao* `$http_response_header` tồn tại trong local scope, và *tại sao* người viết code cũ không biết điều đó. **Hiểu nguyên nhân gốc rễ quan trọng hơn biết cách sửa.**

---

## PHẦN III: ĐIỀU TRA TẦNG 2 — SINGLE-PROCESS ARCHITECTURE VÀ LÝ THUYẾT HÀNG ĐỢI

### 3.1 Tại Sao 1 Process Là Nút Thắt Cổ Chai Tuyệt Đối

`romantic_mayer` (Thumbor Python 2) chạy 1 process duy nhất. Thumbor dùng Tornado event loop — về mặt lý thuyết là async. Nhưng có một cái bẫy:

**PIL (Python Imaging Library) giữ GIL.**

Khi PIL đang decode/resize ảnh, nó giữ Global Interpreter Lock. Toàn bộ Tornado event loop bị block. Không có request nào khác được xử lý trong thời gian đó.

```
Timeline của 1 process Thumbor Python 2 khi xử lý ảnh 2MB:

t=0ms     : Request A arrive
t=0ms     : Tornado nhận request, bắt đầu xử lý
t=50ms    : Fetch source image từ Storage (network I/O, event loop rảnh)
t=50ms    : Request B, C, D arrive — được queue
t=50ms    : PIL bắt đầu decode ảnh → GIL acquired
t=1500ms  : PIL decode xong → GIL released
t=1500ms  : PIL resize bắt đầu → GIL acquired lại
t=2100ms  : PIL resize xong → Response gửi đi
t=2100ms  : Request B bắt đầu xử lý (đã chờ 2050ms!)
```

**Head-of-Line Blocking:** Ảnh to ở đầu hàng = tắc nghẽn toàn bộ hàng đợi phía sau.

### 3.2 Lý Thuyết M/G/1 — Tại Sao "Giảm Request 50% ≠ Giảm Latency 50%"

Hệ thống xử lý ảnh với 1 process là queue M/G/1:
- **M**: Request arrive theo Poisson distribution
- **G**: Service time phân phối tổng quát (resize time không đều — ảnh lớn/nhỏ khác nhau)
- **1**: Một server (1 process)

Công thức Pollaczek-Khinchine cho latency trung bình:

```
W = E[S] + (λ × E[S²]) / (2 × (1 - ρ))

Trong đó:
  E[S]  = service time trung bình
  E[S²] = moment bậc 2 của service time
  ρ     = λ/μ = utilization ratio
  λ     = arrival rate (request/giây)
```

**Điều nguy hiểm:** Khi `ρ → 1` (server gần bão hòa), hạng thứ hai `(λ × E[S²]) / (2 × (1 - ρ))` **tiến đến vô cực**. Giảm λ 50% khi ρ=0.9 không giảm W 50% — nó giảm không đáng kể vì hạng thứ hai vẫn rất lớn.

**Hệ quả thực tế:** Khi `romantic_mayer` đạt ngưỡng bão hòa (max_children=500 hit), thêm request không làm CPU tăng — latency tăng theo hàm bậc hai.

### 3.3 ENGINE_THREADPOOL_SIZE — Fix Kiến Trúc Thực Sự

Thumbor 7.x (Python 3) thêm `ENGINE_THREADPOOL_SIZE`. Khi set thành 4, PIL operations được offload sang thread pool riêng — Tornado event loop không bị block.

```
Timeline của thumbor_thumbor_1 với ENGINE_THREADPOOL_SIZE=4:

t=0ms  : Request A, B, C, D arrive đồng thời
t=0ms  : Tornado xử lý 4 request song song (async I/O)
t=50ms : Cả 4 ảnh fetch xong → enqueue vào thread pool
t=50ms : 4 PIL workers bắt đầu decode/resize song song
t=1500ms : Cả 4 xong → response đồng thời
```

16 Thumbor processes + 4 thread/process = 64 PIL workers đồng thời. So với 1 process single-thread của `romantic_mayer`.

---

## PHẦN IV: KẾ HOẠCH PHẪU THUẬT SONG SONG

### 4.1 Nguyên Tắc Zero-Downtime

> [!IMPORTANT]
> **Quy tắc vàng của surgery on a beating heart:** Luôn xây dựng xong cái mới và kiểm chứng nó hoạt động **trước khi** switch traffic. Không bao giờ tắt cái cũ trước.

Migration timeline:

```mermaid
sequenceDiagram
    participant OLD as romantic_mayer (8000)
    participant NEW as thumbor_thumbor_1 (8888)
    participant PHP as CdnImageController
    participant TEST as compare_performance.py

    Note over OLD,PHP: Phase 0: Current State
    PHP->>OLD: All traffic → port 8000

    Note over NEW,TEST: Phase 1: Bật song song, kiểm chứng
    TEST->>OLD: PASS 1 cold: 200 URLs
    TEST->>NEW: PASS 1 cold: 200 URLs
    TEST-->>TEST: So sánh status + content parity

    Note over TEST: PASS 2: Đo warm cache
    TEST->>OLD: 200 URLs lần 2
    TEST->>NEW: 200 URLs lần 2
    TEST-->>TEST: Speedup = OLD_avg / NEW_avg

    Note over PHP,NEW: Phase 2: Switch traffic
    PHP->>NEW: PRIMARY → port 8888 (timeout 10s)
    PHP->>OLD: FALLBACK → port 8000 (timeout 30s)

    Note over OLD: Phase 3: Decommission
    OLD-->>OLD: docker stop romantic_mayer
```

### 4.2 Docker Compose — Những Thay Đổi Quan Trọng

Diff giữa docker-compose.yml gốc và docker-compose.new.yml:

| Tham số | Cũ | Mới | Lý do |
|---------|-----|------|-------|
| Port | `8000:80` | `8888:80` | Tránh conflict với romantic_mayer |
| Image tag | `latest` | `7.7.4` | Pinned — tránh breaking change |
| ENGINE_THREADPOOL_SIZE | Không có | `4` | Fix GIL blocking |
| Memory limit | Không có | `8g` | Tránh OOM toàn server |
| PROXY_CACHE_INACTIVE | `300m` | `1440m` | Khoảng trống đêm của trung tâm (8h) |
| Log rotation | Không có | `50m × 3 files` | Tránh disk full |

**Tại sao `PROXY_CACHE_INACTIVE=1440m` quan trọng?**

Trung tâm dịch vụ hoạt động từ 6h sáng đến 10h tối — 16 giờ. Sau đó 8 giờ không có traffic. Với giá trị mặc định 300m (5 giờ), cache sẽ expired lúc 3h sáng. Đến 6h sáng khi traffic trở lại, **tất cả request đều là cache miss**.

Đây là **cold start stampede** — morning rush + cold cache = latency spike đúng lúc khách hàng bắt đầu ngày làm việc. Đổi sang 1440m (24h) giải quyết vấn đề này.

---

## PHẦN V: NGHIỆM THU BẰNG SỐ LIỆU

### 5.1 Script Kiểm Chứng — Design Philosophy

`compare_performance.py` được thiết kế theo nguyên tắc **falsification before celebration**: thay vì đo "NEW nhanh hơn bao nhiêu?", script hỏi "NEW có phá hỏng gì không?".

Two-pass structure:
- **PASS 1 (Cold cache):** So sánh HTTP status và content parity. Nếu NEW trả về nội dung khác OLD → dừng lại.
- **PASS 2 (Warm cache):** Đo speedup thực sự của nginx proxy-cache.

**Bug phát hiện trong quá trình test:**

Script ban đầu định nghĩa "failure" là bất kỳ sự không khớp nào:

```python
# ❌ Logic SAI — dừng khi OLD timeout nhưng NEW thành công
critical_fails = [r for r in results_pass1
                  if r["old_status"] != r["new_status"]
                  or (r["new_status"] != 200 and r["old_status"] == 200)]
```

Kết quả: script báo "⛔ 2 URL lỗi ở NEW" — nhưng thực ra OLD timeout (status=0), NEW trả 200. Đây là **cải thiện**, không phải lỗi. Logic đã đảo ngược nghĩa.

```python
# ✅ Logic ĐÚNG — chỉ dừng khi NEW fail những gì OLD làm được
critical_fails = [r for r in results_pass1
                  if r["new_status"] != 200 and r["old_status"] == 200]

old_regressions = [r for r in results_pass1
                   if r["old_status"] != 200 and r["new_status"] == 200]
if old_regressions:
    print(f"ℹ️ {len(old_regressions)} URL: OLD timeout/fail nhưng NEW thành công (đây là cải thiện).")
```

**Meta-lesson:** Khi viết validation script, luôn hỏi: "Điều kiện dừng của tôi có đúng chiều nhân quả không?" Sai chiều so sánh trong assertion = false positive = mất thời gian debug cái không cần debug.

### 5.2 Kết Quả Đo Lường

**PASS 1 — Cold Cache, Content Parity:**

```
Resize: 200x200 | URLs tested: 200/200
Status OK: 200/200 (100%)
Critical fails: 0
OLD regressions (OLD fail, NEW ok): 2 URLs (cải thiện)

OLD avg: 2.245s  |  NEW avg: 0.520s  |  Speedup: 4.3×
```

**PASS 2 — Warm Cache:**

```
OLD avg: 0.674s  |  NEW avg: 0.004s  |  Speedup: 176.1×
```

0.004 giây. Đây là thời gian nginx đọc từ disk cache và trả về qua kernel sendfile. Không có Python, không có PIL, không có HTTP đi ra ngoài. Thuần C code.

### 5.3 Stress Test — Giới Hạn Thực Sự

| Batch | Concurrent | Success Rate | RPS | Nhận xét |
|-------|-----------|-------------|-----|---------|
| 500 | 50 | 98.6% | 48 RPS | Stable |
| 1000 | 100 | 90% | 90 RPS | Cold cache torture test |

**Production peak load thực tế:** ~0.42 RPS (ước tính từ log).

**Headroom:** 48 / 0.42 = **114×**. Hệ thống có thể xử lý tải gấp 114 lần production hiện tại trước khi bắt đầu fail.

> [!TIP]
> 114× headroom không có nghĩa là "an toàn vĩnh viễn". Nó có nghĩa là: trong điều kiện EOL, với traffic hiện tại, đây là **đủ tốt**. Đừng tối ưu thêm khi ROI không còn.

---

## PHẦN VI: KIẾN TRÚC PHÒNG THỦ 3 TẦNG

### 6.1 Fallback Cascade

```mermaid
flowchart TD
    REQ["HTTP Request\nGET /cdn/image?w=400&h=300"] --> CTRL

    CTRL["CdnImageController\nfetchOnce()"] -->|"isImageFile() = true\nAND resize requested"| T1

    T1["🥇 Tier 1: nginx proxy-cache\nlocalhost:8888\ntimeout=10s"] -->|"Cache HIT\n~0.004s"| SUCCESS

    T1 -->|"Cache MISS → Thumbor processes\n~0.5s cold"| SUCCESS

    T1 -->|"Timeout / Connection refused\nRuntimeException"| LOG

    LOG["Log::warning()\n'Primary 8888 failed'"] --> T2

    T2["🥈 Tier 2: romantic_mayer\nlocalhost:8000\ntimeout=30s"] -->|"Python 2, no cache\n~2-3s"| SUCCESS

    T2 -->|"Cũng fail\nRuntimeException"| T3

    T3["🥉 Tier 3: Storage trực tiếp\nenv(STORAGE_DOMAIN)\nKhông qua Thumbor\ntimeout=30s"] -->|"Original image\nKhông resize"| SUCCESS

    CTRL -->|"isImageFile() = false\nOR no resize"| T3

    SUCCESS["✅ response()->make(body, 200)\n.header('Content-Type', $contentType)"]

    style T1 fill:#51cf66,color:#fff
    style T2 fill:#ffa94d,color:#fff
    style T3 fill:#ff6b6b,color:#fff
    style LOG fill:#868e96,color:#fff
```

### 6.2 PHP Implementation — Phân Tích Kiến Trúc

```php
// fetchOnce(): Orchestrator — biết về fallback logic
private function fetchOnce(string $url, string $filename): array
{
    if (strpos($url, self::DOMAIN_THUMBOR) === 0) {
        try {
            return $this->doFetch($url, $filename, 10);  // Timeout ngắn: fail-fast
        } catch (\RuntimeException $e) {
            $backupUrl = self::DOMAIN_THUMBOR_BACKUP
                       . substr($url, strlen(self::DOMAIN_THUMBOR));
            Log::warning('[Thumbor] Primary 8888 failed', [
                'url'    => $url,
                'reason' => $e->getMessage(),
            ]);
            return $this->doFetch($backupUrl, $filename, 30);  // Timeout dài: không có cache
        }
    }
    return $this->doFetch($url, $filename, 30);
}

// doFetch(): Worker — không biết về fallback, chỉ fetch một URL
private function doFetch(string $url, string $filename, int $timeout): array
{
    $ctx  = stream_context_create(['http' => [
        'ignore_errors' => true,
        'timeout'       => $timeout,
    ]]);
    $body = file_get_contents($url, false, $ctx);
    if ($body === false) {
        throw new \RuntimeException("Cannot fetch: {$url}");
    }
    // $http_response_header: PHP magic variable, chỉ tồn tại trong scope này
    $statusLine = $http_response_header[0] ?? '';
    if (preg_match('/HTTP\/\S+\s+(\d{3})/', $statusLine, $m) && $m[1][0] !== '2') {
        throw new \RuntimeException("HTTP {$m[1]} from: {$url}");
    }
    $contentType = $this->resolveContentType($http_response_header ?? [], $filename);
    return [$body, $contentType];
}
```

**Tại sao tách `fetchOnce` và `doFetch`?**

`$http_response_header` là PHP magic variable — nó chỉ tồn tại trong scope của function nơi `file_get_contents()` được gọi. Nếu gộp fallback logic vào một function và gọi `file_get_contents()` hai lần, lần gọi thứ hai sẽ ghi đè `$http_response_header` từ lần đầu. Bằng cách tách thành `doFetch()`, mỗi lần fetch có scope riêng biệt — `$http_response_header` không bao giờ bị contaminate.

**Timeout amplification risk:**

| Scenario | User wait time |
|---------|---------------|
| Primary OK | 0.004s (cache hit) → 0.5s (cache miss) |
| Primary timeout → Backup OK | 10s + 2-3s = **13s** |
| Primary + Backup timeout → Storage | 10s + 30s + ? = **>40s** |

> [!CAUTION]
> Nếu Tier 1 (8888) down liên tục, **mỗi image request** sẽ trigger `Log::warning()`. Với 100 images/trang × nhiều users = hàng nghìn warning/phút → log disk fill trong vài giờ. Monitor `/var/log` capacity khi 8888 có vấn đề.

### 6.3 Kiến Trúc Cache — Tại Sao nginx Chỉ Dùng 163MB Dù Phục Vụ 411MB Cache?

```mermaid
graph LR
    subgraph "Process Memory (docker stats)"
        NX["nginx process\n163 MiB RSS\n(keys_zone metadata\n+ buffers)"]
    end

    subgraph "Kernel Space (OS)"
        PC["OS Page Cache\n(transparent)\nFile data sau\nlần đọc đầu tiên"]
    end

    subgraph "Disk (bind mount)"
        DISK["nginx proxy_cache\n411 MB\n16 hex dirs\n/root/thumbor/cache/"]
    end

    REQ["Cache HIT request"] --> NX
    NX -->|"open() + sendfile()\nzero-copy"| FD["File Descriptor"]
    FD -->|"Lần đầu: disk read"| DISK
    DISK -->|"Kernel map vào page cache"| PC
    PC -->|"Lần sau: DMA transfer\nkhông qua CPU"| NET["Network socket"]
    NET --> RES["Response"]
```

**Zero-copy sendfile:** nginx không copy bytes ảnh vào process heap. Nó gọi `sendfile()` syscall, kernel transfer dữ liệu trực tiếp từ page cache → network socket qua DMA. Bytes ảnh **không bao giờ** đi qua nginx process memory.

**Vì vậy:**
- 163 MiB nginx RAM = metadata (keys_zone, hash table URL → file path) + kernel buffers
- 411 MB disk cache = image data thực sự
- OS page cache (invisible trong `docker stats`) = hot images được map vào RAM tự động bởi kernel

**keys_zone 500MB trong config nhưng actual RAM chỉ 163MB:** keys_zone là *maximum reservation*, không phải immediate allocation. nginx chỉ dùng memory thực sự cần cho số lượng keys hiện có.

### 6.4 RAM Thumbor — Xu Hướng Cần Theo Dõi

| Thời điểm | RAM | % Limit (8GB) |
|----------|-----|--------------|
| Startup (cold) | 1.955 GiB | 24.4% |
| Sau traffic production | 3.349 GiB | 41.9% |
| +N giờ sau | **4.5 GiB** | **56.3%** |

Đây là xu hướng tăng, chưa phải stable plateau. Hai khả năng:

**Khả năng A (Bình thường):** Python `pymalloc` giữ freed memory để reuse — không return về OS. Memory pool grow đến khi work set đủ lớn rồi plateau. Dự kiến stable ở 5-6GB.

**Khả năng B (Memory leak):** PIL buffer hoặc Tornado I/O buffer tích lũy theo thời gian. Không plateau, tiếp tục tăng đến 8GB → Docker SIGKILL → restart → cold cache 60 giây.

> [!CAUTION]
> **Hành động cần thiết:** Ghi lại timestamp và RAM value mỗi 6-12 giờ. Nếu growth rate duy trì > 0.3GB/day sau 72 giờ, đây là leak và cần lên kế hoạch restart định kỳ (ví dụ: weekly maintenance window lúc 3h sáng). Docker `restart: always` đảm bảo auto-recovery, nhưng **60 giây cold cache mỗi restart** ảnh hưởng morning rush nếu không lên kế hoạch trước.

---

## PHẦN VII: QUYẾT ĐỊNH DỪNG LẠI

### 7.1 ROI Analysis — Khi Nào Nên Dừng Tối Ưu

Sau khi benchmark xong với kết quả 176× warm cache, 4.3× cold cache, 114× headroom — quyết định quan trọng nhất trong case study này **không phải là tiếp tục tối ưu**. Mà là: **dừng lại**.

```mermaid
flowchart LR
    CURRENT["Trạng thái hiện tại\n• Warm cache: 176×\n• Headroom: 114×\n• 200/200 parity"] --> Q1

    Q1{"Production load\n0.42 RPS\nvs capacity 48 RPS\n= 114× headroom"} -->|"Tối ưu thêm\nđạt được gì?"| A1

    A1["Tăng từ 48 → 96 RPS?\n228× headroom?\nEOL system với\n0.42 RPS production?"] -->|"ROI = 0"| STOP

    Q1 -->|"Dừng và\ndecommission?"| A2["romantic_mayer down\nMonitor RAM\nDocument"] -->|"ROI cao"| STOP

    STOP["✅ STOP — Done is better\nthan perfect on EOL"]

    style STOP fill:#51cf66,color:#fff
```

**Tại sao 114× headroom là đủ, không phải 50× hay 200×?**

Rule of thumb: Với EOL system không có growth plan, headroom 10-20× là đủ an toàn. 114× cho thấy chúng ta đã vượt xa threshold "đủ" — mọi effort tối ưu thêm đều là **premature optimization trên một hệ thống sắp bị thay thế**.

### 7.2 Technical Debt Inventory — Những Gì Còn Lại

| Item | Mức độ rủi ro | Hành động |
|------|-------------|----------|
| `romantic_mayer` không có memory limit | 🔴 HIGH | `docker stop romantic_mayer` ngay |
| Disk 92% đầy (82GB còn lại) | 🟡 MEDIUM | Monitor; 10GB cache + 72GB buffer là đủ |
| Thumbor RAM growing (4.5GB, chưa plateau) | 🟡 MEDIUM | Monitor 72h; restart nếu > 6.5GB |
| `Log::warning` spam nếu 8888 down | 🟡 MEDIUM | Monitor `/var/log` size |
| `STORAGE_EXPIRATION_SECONDS` chưa set | 🟢 LOW | Source images không expire — acceptable for EOL |
| `compare_performance.py` server/local version drift | 🟢 LOW | Pin RESIZE=200x200 cố định |

> [!CAUTION]
> **`romantic_mayer` phải bị dừng.** Không phải "nên dừng". Phải dừng. Container này đang chiếm 2.073 GiB RAM với 0% CPU và static NET I/O — không phục vụ traffic, không làm gì có ích, và có khả năng grow tới 15.61 GiB (toàn bộ RAM server) nếu có bất kỳ lý do gì nó nhận được traffic trở lại. `docker stop romantic_mayer`.

---

## PHẦN VIII: TỔNG HỢP TƯ DUY HỆ THỐNG

### 8.1 Principle 1: Layered Thinking (Tư Duy Phân Tầng)

**Quy tắc:** Luôn ưu tiên fix ở tầng thấp nhất có thể trước khi leo lên tầng trên.

```
Tầng 5 — Application Code (PHP)         ← Can thiệp cuối cùng
Tầng 4 — Application Config (thumbor.conf)
Tầng 3 — Service Config (docker-compose)
Tầng 2 — Infrastructure (nginx, cache)  ← Can thiệp trước
Tầng 1 — OS / Hardware                  ← Can thiệp đầu tiên
```

Trong case này:
- Fix thực sự là ở **Tầng 3**: bật port binding `8888:80`, thêm `ENGINE_THREADPOOL_SIZE=4`
- Fix phụ trợ ở **Tầng 5**: double-call bug trong PHP
- Fix ở Tầng 3 mang lại 176× speedup. Fix ở Tầng 5 mang lại 2× (eliminated wasted request)

**Sai lầm phổ biến của junior/mid engineer:** Nhảy thẳng vào code khi vấn đề nằm ở infrastructure. Viết cache layer trong PHP trong khi nginx đã có proxy_cache sẵn nhưng chưa được bật.

### 8.2 Principle 2: Saturation Thinking (Tư Duy Bão Hòa)

**Quy tắc:** Trước khi tối ưu latency, xác định xem hệ thống có đang ở trạng thái bão hòa không.

Hệ thống trong trạng thái bão hòa (ρ ≥ 0.8) biểu hiện:
- Latency tăng phi tuyến khi thêm load nhỏ
- Request bị drop/timeout không có pattern rõ ràng
- Resource usage cao nhưng throughput không tăng

Khi hệ thống bão hòa, **tối ưu code application không có ý nghĩa** — bạn đang sơn tường trong một ngôi nhà đang cháy. Cần tăng capacity (thêm process, thêm server) hoặc giảm service time (cache).

Trong case này: romantic_mayer với 1 process + GIL = luôn ở ngưỡng bão hòa với bất kỳ load có ý nghĩa nào. Solution không phải là tối ưu PIL — mà là thêm 16 processes và bỏ GIL blocking bằng thread pool.

### 8.3 Principle 3: EOL Stopping Rule (Quy Tắc Dừng Cho EOL)

**Quy tắc:** Với hệ thống EOL, mục tiêu là **đủ tốt**, không phải **tốt nhất**.

Ba câu hỏi trước khi tối ưu thêm:
1. **"Headroom có đủ không?"** (≥ 10× → đủ)
2. **"Tối ưu này có value cho migration sang system mới không?"** (nếu không → dừng)
3. **"Chi phí implement có worth ROI trên hệ thống sắp bị retire không?"** (thường là không)

EOL system là nơi kỹ sư học được bài học quý giá nhất về **kỷ luật kỹ thuật**: biết khi nào dừng lại là khó hơn biết cách tiếp tục.

### 8.4 Anti-Pattern: "Giả Thuyết Nhảy Cóc"

Trong quá trình debug, có một pattern thường gặp với engineers ít kinh nghiệm:

```
Triệu chứng → Giải pháp (bỏ qua Root Cause)
```

Ví dụ trong case này, anti-pattern sẽ là:
- "Ảnh load chậm → thêm caching trong PHP" (bỏ qua: cache đã có nhưng chưa bật)
- "Connection refused → rebuild container" (bỏ qua: container healthy, chỉ port không bind)
- "Timeout → tăng PHP timeout" (bỏ qua: vấn đề là single-process GIL block)

**Pattern đúng:**
```
Triệu chứng → Hypothesis → Kiểm chứng → Root Cause → Fix
```

Mỗi "→" là một bước riêng biệt và không được bỏ qua. Đặc biệt bước "Kiểm chứng hypothesis" — đây là nơi phần lớn thời gian nên được đầu tư.

---

## PHẦN IX: KẾT LUẬN VÀ CHECKLIST

### 9.1 Tóm Tắt Kết Quả

| Metric | Trước | Sau | Delta |
|--------|-------|-----|-------|
| Latency (warm cache) | 0.674s | 0.004s | **−99.4%** |
| Latency (cold cache) | 2.245s | 0.520s | **−76.8%** |
| Concurrent processes | 1 | 16 | +16× |
| GIL blocking | Có (PIL) | Không (thread pool) | Fixed |
| PHP HTTP calls/image | 2 | 1 | −50% overhead |
| Fallback tiers | 0 | 3 | Resilience added |
| Headroom vs production | ~3× | **114×** | Safe zone |

### 9.2 Go/No-Go Final Checklist

```mermaid
flowchart TD
    C1{"thumbor_thumbor_1\nport 8888 hoạt động?"}
    C1 -->|"✅ docker exec curl localhost:80 → 200"| C2
    C1 -->|"❌"| BLOCK1["Kiểm tra docker-compose\nport binding"]

    C2{"compare_performance.py\n200/200 parity?"}
    C2 -->|"✅ 0 critical fails"| C3
    C2 -->|"❌"| BLOCK2["Debug URL pattern\nfailures trước khi switch"]

    C3{"PHP fallback\nhoạt động?"}
    C3 -->|"✅ Test manual: stop 8888, check log warning"| C4
    C3 -->|"❌"| BLOCK3["Kiểm tra Log::warning\nvà backup connection"]

    C4{"romantic_mayer\nđã stop?"}
    C4 -->|"✅ docker stop romantic_mayer"| C5
    C4 -->|"❌ Chưa stop"| WARN["⚠️ RISK: memory leak,\nport 8000 conflict tiềm ẩn"]
    WARN --> C5

    C5{"RAM monitoring\nset up?"}
    C5 -->|"✅ cron ghi RAM mỗi 6h"| DONE
    C5 -->|"❌"| WARN2["⚠️ Không biết khi\nRAM vượt 6.5GB"]
    WARN2 --> DONE

    DONE["✅ GO — Production Ready"]
    style DONE fill:#51cf66,color:#fff
    style BLOCK1 fill:#ff6b6b,color:#fff
    style BLOCK2 fill:#ff6b6b,color:#fff
    style BLOCK3 fill:#ff6b6b,color:#fff
```

### 9.3 Lệnh Monitoring Cần Thiết

```bash
# Monitor RAM Thumbor mỗi 6 giờ (thêm vào crontab)
0 */6 * * * docker stats --no-stream --format \
  "{{.Name}}\t{{.MemUsage}}" thumbor_thumbor_1 >> /var/log/thumbor_ram.log

# Alert khi RAM > 6.5GB
# Thêm vào script monitoring:
RAM_USED=$(docker stats --no-stream --format "{{.MemPerc}}" thumbor_thumbor_1 | sed 's/%//')
if (( $(echo "$RAM_USED > 81" | bc -l) )); then  # 81% of 8GB = 6.5GB
    echo "⚠️ Thumbor RAM > 6.5GB — schedule restart" | mail -s "Thumbor Alert" admin@example.com
fi

# Kiểm tra disk cache
du -xhd1 /root/thumbor/cache/

# Kiểm tra Log::warning rate (nếu 8888 đang fail)
grep "Thumbor.*Primary 8888 failed" /var/log/nginx/error.log | wc -l

# Stop romantic_mayer nếu chưa làm
docker stop romantic_mayer
```

### 9.4 Lời Kết

Case study này bắt đầu bằng một câu hỏi đơn giản: *"Tại sao ảnh load chậm?"*. Nhưng câu trả lời không đơn giản chút nào — nó đi qua PHP stream wrapper behavior, Docker port binding, GIL trong CPython, M/G/1 queueing theory, nginx zero-copy sendfile, và Python memory allocator behavior.

Không có single silver bullet. Không có một fix duy nhất giải quyết mọi thứ. Đây là **hội tụ của nhiều fix nhỏ đúng chỗ** — mỗi fix giải quyết một layer, mỗi layer cộng hưởng với nhau tạo ra kết quả cuối cùng là 176×.

**Điều quan trọng hơn kết quả số liệu:** Quá trình đi đến kết quả đó. Những giả thuyết sai. Những lúc phân tích log đi đúng hướng rồi lại sai. Khoảnh khắc `docker exec curl` phủ nhận hoàn toàn giả thuyết "container hỏng". Quyết định dừng lại khi headroom đã đủ.

**Đây là tư duy của người làm system maintenance thực sự.** Không phải người code giỏi nhất. Không phải người biết nhiều technology nhất. Mà là người biết: *hỏi đúng câu hỏi trước khi tìm câu trả lời.*

---

*Document này được viết như một nhật ký kỹ thuật — không phải để trình bày những gì đúng ngay từ đầu, mà để ghi lại cả những gì đã sai và tại sao. Vì trong engineering, **những lần đi sai đường** thường dạy nhiều hơn những lần đi thẳng đến đích.*

---

## PHẦN X: HẬU PHẪU — 47 NGÀY SAU VÀ NHỮNG GÌ BỊ BỎ SÓT

### Lời mở đầu cho phần này

> *"Phẫu thuật thành công không có nghĩa là bệnh nhân đã khỏe. Đôi khi vết mổ lành, nhưng có thứ gì đó bên trong vẫn đang âm thầm diễn tiến — và bạn chỉ biết khi quay lại kiểm tra."*

**Ngày:** 06/05/2026 — 47 ngày sau ca phẫu thuật tháng 3.

Disk proxy server Cluster 02 đầy trở lại. Báo cáo từ monitoring: **91% used, chỉ còn 91GB free** trên ổ 1006GB. Lần trước khi can thiệp, disk cũng ở mức tương tự. Câu hỏi không phải là *"Lỗi gì?"* mà là câu hỏi khó hơn: *"Tại sao ca phẫu thuật tháng 3 không ngăn được điều này?"*

Đây là phần ghi lại quá trình điều tra hậu phẫu — và những insight đến từ việc nhìn lại một hệ thống mà mình đã từng nghĩ đã xử lý xong.

---

### 10.1 Kiểm Kê Hiện Trường — Bức Tranh Đầy Đủ

Việc đầu tiên: không đoán mò. Kiểm kê từng thành phần, gán số liệu thật.

| Thành phần | Size | Trạng thái |
|---|---|---|
| `/var/www/storage_media_app` | ~600GB | File gốc của khách — bình thường |
| Docker volume `b273531b...` | **98GB** | ⚠️ Container `romantic_mayer` đã stop 6 tuần |
| Docker volume `227cdc65...` | **83GB** | `thumbor_thumbor_1` đang active |
| Docker volume `thumbor_cache` | 4KB | Gần rỗng |
| `/root/thumbor/cache` (nginx bind mount) | 459MB | nginx proxy-cache, giới hạn 10GB — OK |
| `/var/log/nginx/laravel-access.log*` | ~578MB | Rotated daily — OK |

**Phát hiện ngay lập tức:** Hai Docker volume cộng lại = **181GB**. Đây là phần bị bỏ sót hoàn toàn trong ca phẫu thuật tháng 3.

---

### 10.2 Anti-Pattern: "Stopped Container, Living Volume"

#### Romantic_mayer — Bóng Ma 98GB

`romantic_mayer` đã bị stop từ ngày 20/03 — ngay sau khi migrate sang `thumbor_thumbor_1`. Nhưng Docker không tự xóa volume khi container stop. Volume `b273531b...` vẫn tồn tại trên disk, âm thầm chiếm 98GB trong suốt 47 ngày.

```bash
# Xác nhận trước khi xóa:
docker inspect romantic_mayer --format 'Status: {{.State.Status}}  Pid: {{.State.Pid}}'
# → Status: exited  Pid: 0

ss -tlnp | grep ':8000'
# → (không có output) — PORT NOT LISTENING

du -sh /var/lib/docker/volumes/b273531b.../_data
# → 98G
```

**Tại sao bị bỏ sót trong tháng 3?**

Ca phẫu thuật tháng 3 focus vào mục tiêu rõ ràng: *giảm latency*. Disk lúc đó đã 92% nhưng vừa được dọn dẹp trước đó, nên không phải điểm nhức nhối. Khi traffic switch sang `thumbor_thumbor_1` thành công, checklist dừng tại đó.

Đây là một dạng **tunnel vision** rất phổ biến trong ops: khi fix xong vấn đề chính, năng lượng giảm và những thứ "chưa gây ra lỗi" bị bỏ qua. `romantic_mayer` chưa gây lỗi gì — nó chỉ nằm đó và tiêu disk.

> [!CAUTION]
> **Anti-pattern cần nhớ: "Stopped Container ≠ Cleaned Up"**
> Docker không tự xóa volume khi container stop. Sau bất kỳ migration nào (container A → container B), bắt buộc phải:
> 1. Verify container cũ đã stop hoàn toàn
> 2. Audit volume cũ còn dùng không
> 3. Nếu không dùng: `docker rm <container>` → `docker volume rm <volume>`
>
> `docker system df` và `docker volume ls` nên là bước bắt buộc trong post-migration checklist.

**Bài học #3:** *Checklist kết thúc khi tất cả rủi ro được giải quyết, không phải khi mục tiêu chính đạt được.*

---

### 10.3 Taxonomy Confusion: STORAGE vs RESULT_STORAGE

Đây là nơi tháng 3 đã làm đúng nhưng chưa đủ — và cũng là nơi có nhiều confusion nhất khi làm việc với Thumbor.

Thumbor có **hai tầng cache riêng biệt**, dễ bị nhầm lẫn vì tên gần giống nhau:

```
RESULT_STORAGE  ← lưu ảnh ĐÃ ĐƯỢC RESIZE (processed output)
STORAGE         ← lưu ảnh GỐC fetch về từ source (input cache)
```

Tháng 3 đã set đúng `RESULT_STORAGE = no_storage` — không lưu ảnh đã resize. Nhưng `STORAGE = file_storage` — lưu ảnh gốc fetch về local — được giữ nguyên mặc định và không có expiration.

```mermaid
graph TD
    REQ["Request: /cdn/image?url=photo.jpg&w=400"] --> NGINX
    NGINX["nginx proxy-cache\n(PROXY_CACHE_SIZE=10g)"] -->|"HIT → 0.004s"| RESP
    NGINX -->|"MISS"| THUMBOR

    THUMBOR["thumbor_thumbor_1"] --> CHECK_STORAGE
    CHECK_STORAGE{"STORAGE\nfile_storage\n(volume 227cdc)"}
    CHECK_STORAGE -->|"HIT → ảnh gốc đã có local"| RESIZE
    CHECK_STORAGE -->|"MISS → fetch từ source"| FETCH

    FETCH["fetch từ /var/www/storage_media_app/"] --> SAVE_STORAGE
    SAVE_STORAGE["lưu vào volume 227cdc\n(không bao giờ xóa)"] --> RESIZE

    RESIZE["PIL resize"] --> CHECK_RESULT
    CHECK_RESULT{"RESULT_STORAGE\n= no_storage"}
    CHECK_RESULT -->|"không lưu"| RESP

    RESP["Response → browser"]

    style CHECK_RESULT fill:#51cf66,color:#fff
    style SAVE_STORAGE fill:#ffa94d,color:#fff
```

**Tháng 3 đã fix tầng RESULT_STORAGE (xanh lá).** Tầng STORAGE (cam) bị bỏ qua — và đây là tầng đang tích lũy 83GB.

**Bài học #4:** *Khi một hệ thống có nhiều tầng tương tự nhau (STORAGE vs RESULT_STORAGE, cache vs result_cache, primary vs replica), luôn vẽ ra sơ đồ đầy đủ trước khi kết luận "đã fix". Tên gần giống nhau là dấu hiệu nguy hiểm — không phải sự an toàn.*

---

### 10.4 Cache Warmup Curve — Pattern Mà Ít Người Đặt Tên

Đây là insight quan trọng nhất của phần hậu phẫu này.

Khi phân tích volume `227cdc...` (83GB của `thumbor_thumbor_1`), câu hỏi đặt ra là: growth rate thật sự là bao nhiêu? Có đáng lo không?

**Kỹ thuật: Timestamp Forensics**

Thay vì cài monitoring từ đầu (không có), dùng metadata của chính filesystem để reconstruct lịch sử:

```bash
# Oldest file trong volume → khi nào bắt đầu tích lũy
find /var/lib/docker/volumes/227cdc.../_data/storage \
  -type f -printf '%TY-%Tm-%Td %p\n' 2>/dev/null | sort | head -5

# → 2026-03-20 ... (đúng ngày switch traffic sang thumbor mới)

# Files được tạo trong 7 ngày gần nhất
find /var/lib/docker/volumes/227cdc.../_data/storage \
  -type f -mtime -7 2>/dev/null | wc -l

# → 45
```

**Kết quả đo lường:**

| Giai đoạn | Thời gian | Size tích lũy | Tốc độ |
|---|---|---|---|
| Warmup (20/03 → 06/05) | 47 ngày | 83GB | **~1.77GB/ngày** |
| Steady state (tuần cuối) | 7 ngày | ~13MB | **~1.9MB/ngày** |
| **Delta** | | | **~930× chậm hơn** |

```
Cache Volume Growth Over Time (DỰ BÁO — SAU ĐƯỢC PHÁT HIỆN LÀ SAI, xem Phần XI)

Size (GB)
83 │                                      ████████████████ ← plateau ~83GB  ← KHÔNG CÓ PLATEAU
   │                              ████████
   │                      ████████
   │              ████████
   │      ████████
   │  █████
 0 └──────────────────────────────────────────────────────▶ Time
   Mar 20                Apr                    May 6
   [switch traffic]      [warmup phase]         [steady state ???]
   tốc độ: ~1.77GB/ngày                         tốc độ: ~13MB/tuần ???
```

> [!CAUTION]
> **⚠️ DỰ BÁO SAI — GIỮ LẠI ĐỂ TỰ KIỂM ĐIỂM**
>
> Biểu đồ trên và kết luận "steady state" ngày 06/05 đều sai. Hai lỗi:
>
> **Lỗi 1 — Số liệu "13MB/tuần" không thể tin được.**
> Growth pattern data thu thập sau đó cho thấy ngay cả trong ngày lễ (traffic thấp nhất), vẫn có ~3,000 files/ngày được thêm vào. 3,000 files × ~200KB = **~600MB/ngày**. Hoàn toàn mâu thuẫn với "13MB/tuần". Khả năng cao: lần đo ngày 06/05 dùng sai path hoặc sai command — đo nhầm folder con thay vì toàn bộ volume. Con số đó không có cơ sở.
>
> **Lỗi 2 — Không có "plateau" thật sự.**
> Lý luận "vũ trụ ảnh đã đầy đủ → growth → 0" chỉ đúng khi có một tập finite unique images và tất cả đã được request. Trên hệ thống có 600GB storage với long-tail content (ảnh lịch sử, hồ sơ cũ), người dùng không bao giờ request hết. Volume tăng mãi không plateau tự nhiên nếu không có expiration + cron.
>
> Đây là ảo giác thành công: tôi đo đúng kỹ thuật nhưng đo sai chỗ, kết luận đúng format nhưng sai nội dung, và dừng lại vì "đã xong" trong khi hệ thống vẫn đang tiếp tục vỡ.

**Tại sao có dạng đường cong này?** (Phần lý thuyết đúng — chỉ áp dụng sai context)

Đây là **Cache Warmup Curve** — pattern xuất hiện trong mọi hệ thống cache *có tập unique items hữu hạn và thường xuyên được truy cập*:

- **Ngày 1:** Cache rỗng, mọi request đều miss → mọi ảnh đều được fetch và lưu → growth cao nhất
- **Tuần 2-4:** Ảnh phổ biến đã cached, chỉ ảnh chưa từng được request mới thêm vào
- **Tháng 2+:** "Vũ trụ" ảnh thường xuyên được xem đã load xong → *nếu không có long-tail* → growth gần bằng 0

**Điều kiện để plateau thật sự xảy ra** (bị bỏ qua trong phân tích tháng 5):
1. Tập unique images phải finite và đủ nhỏ so với disk
2. Không có long-tail content (ảnh lịch sử hiếm được request)
3. Không có upload mới liên tục

Hệ thống này vi phạm cả 3 điều kiện. Warmup curve concept đúng về lý thuyết — nhưng áp dụng sai vào một hệ thống không có điều kiện để plateau.

> [!TIP]
> **Cache Warmup Curve là tín hiệu hệ thống ĐANG CHẠY ĐÚNG, không phải dấu hiệu rò rỉ** — *khi tập content có giới hạn tự nhiên.*
>
> Cách phân biệt plateau thật vs plateau giả:
> - Cross-check với access log: unique URLs đang giảm dần? → plateau thật
> - Size của source storage so với cache volume: 600GB source, 83GB cache → chưa plateau
> - Growth rate đo trong giai đoạn traffic representative → không phải holiday

**Bài học #5:** *Một metric đo sai thời điểm còn nguy hiểm hơn không đo. Và một lý thuyết đúng áp dụng sai điều kiện thực tế cũng nguy hiểm không kém. Luôn verify điều kiện trước khi áp dụng mô hình.*

---

### 10.5 Nghịch Lý: Không Đặt Giới Hạn Lại Tốt Hơn

Đây là điểm phản trực giác nhất trong case này, và cũng là điểm dễ gây tranh luận nhất trong team.

Câu hỏi ban đầu: *"Có nên thêm `STORAGE_EXPIRATION_SECONDS=604800` (7 ngày) để volume không tăng mãi không?"*

Câu trả lời sau khi phân tích: **Không. Với hệ thống đã đạt steady state, không đặt giới hạn là tốt hơn.**

> [!CAUTION]
> **⚠️ KẾT LUẬN SAI — GIỮ LẠI ĐỂ TỰ KIỂM ĐIỂM**
> Kết luận này sai vì premise sai: *hệ thống chưa bao giờ đạt steady state*. "Với hệ thống đã đạt steady state" là điều kiện không tồn tại trong thực tế của hệ thống này. Lý luận bên dưới đúng về logic — nhưng apply vào một tiền đề sai. Framework đúng, input sai → output sai. Xem Phần XI để biết kết quả thực tế: 7 ngày sau, user báo disk tăng 1GB/ngày.

```
Scenario A — Có STORAGE_EXPIRATION_SECONDS=604800:

  Ngày 1:   Ảnh X được fetch → lưu vào volume
  Ngày 7:   File expire → bị xóa
  Ngày 8:   Request ảnh X → MISS → fetch lại từ /var/www/storage_media_app/
             → thêm I/O disk, thêm latency không cần thiết
             → lưu lại vào volume (vòng lặp vô tận)

Scenario B — Không có expiration (hiện tại):

  Ngày 1:   Ảnh X được fetch → lưu vào volume
  Ngày 2+:  Request ảnh X → HIT → serve ngay, không đụng disk gốc
  Mãi mãi:  Volume không tăng thêm (vũ trụ đã đầy đủ)
```

Tradeoff là: **disk space vs I/O performance**.

| | Có expiration | Không expiration |
|---|---|---|
| Disk growth | Giới hạn ≤ 7 ngày fetch | Plateau tự nhiên sau warmup |
| I/O load | Cao (re-fetch định kỳ) | Thấp (fetch 1 lần duy nhất) |
| Cache hit rate | Thấp hơn | Cao hơn |
| Phù hợp khi | Disk đang cạn kiệt | Disk còn đủ dùng |

> [!IMPORTANT]
> **Nguyên tắc:** Expiration trên cache nguồn (source cache) chỉ có giá trị khi disk là bottleneck thật sự. Khi disk không phải bottleneck, expiration chỉ tạo ra I/O không cần thiết và giảm cache efficiency.
>
> Đây là lý do tại sao các hệ thống lớn (Varnish, Redis, CDN) luôn để người vận hành tự quyết định TTL dựa trên capacity planning — không có default "an toàn" nào cho mọi trường hợp.

---

### 10.6 EOL Decision Framework — Khi Nào Nên Dừng Tay

Ca hậu phẫu này xảy ra trong bối cảnh đặc biệt: hệ thống đang trong giai đoạn EOL, dự kiến thay thế trong 2-3 tháng.

Sau khi xóa orphan volume (98GB freed, disk về 81%), câu hỏi đặt ra: *"Có nên tiếp tục fix root cause (thêm expiration, restart thumbor) không?"*

**Framework ra quyết định:**

```
Trước khi can thiệp thêm vào EOL system, hỏi 3 câu:

1. HEADROOM đủ không?
   188GB free ÷ growth rate thật (~50GB/3 tháng) → đủ dùng đến EOL? → CÓ

2. RISK của việc không fix có thật không?
   Growth rate = 13MB/tuần → disk full trong 6+ tháng → EOL trước khi đó → KHÔNG

3. BENEFIT của việc fix có THỰC SỰ > RISK không?
   Restart thumbor ~30s, risk thấp, nhưng benefit = 0 trong timeframe EOL → KHÔNG
```

```mermaid
flowchart TD
    START["Phát hiện vấn đề\ntrên EOL system"] --> Q1

    Q1{"Hệ thống có nguy cơ\nfail trong timeframe EOL?"}
    Q1 -->|"Có"| FIX["Fix — bắt buộc"]
    Q1 -->|"Không"| Q2

    Q2{"Fix này có ROI thực sự\ntrong timeframe còn lại?"}
    Q2 -->|"Có"| Q3
    Q2 -->|"Không"| STOP

    Q3{"Risk của việc fix\ncó thấp không?"}
    Q3 -->|"Có"| FIX
    Q3 -->|"Không"| Q4

    Q4{"Có cách giảm risk\nmà vẫn đạt mục tiêu?"}
    Q4 -->|"Có"| FIX
    Q4 -->|"Không"| STOP

    STOP["Dừng lại\n'Done > Perfect on EOL'"]
    FIX["Thực hiện fix\nvới đầy đủ rollback plan"]

    style STOP fill:#51cf66,color:#fff
    style FIX fill:#ffa94d,color:#fff
```

**Kết quả áp dụng vào case này:**

- Xóa orphan volume (98GB): Q1 = Có (disk đang 91%, rủi ro thật) → Fix ✅
- Thêm STORAGE_EXPIRATION_SECONDS: Q1 = Không (growth 13MB/tuần, không fail trong 3 tháng) → Dừng ✅

**Bài học #6:** *EOL system không phải là nơi để tối ưu. Câu hỏi đúng không phải "làm thế nào để fix tốt nhất?" mà là "fix này có CẦN THIẾT trong timeframe còn lại không?"*

*Biết dừng đúng lúc trên EOL system là một kỹ năng — không phải sự lười biếng. Mỗi intervention trên production đều mang risk. Risk không có lợi ích thực tế = risk không nên chấp nhận.*

---

### 10.7 Kết Quả Ca Hậu Phẫu

| Metric | Trước can thiệp | Sau can thiệp |
|---|---|---|
| Disk used | 875GB (91%) | 777GB (**81%**) |
| Free space | 91GB | **188GB** |
| Orphan volume | 98GB (b273531b...) | Đã xóa ✅ |
| Thumbor volume | 83GB (đang tăng?) | 83GB (đã plateau) |
| Dự báo đến EOL | ⚠️ Có thể đầy | ✅ Đủ headroom |
| Containers running | romantic_mayer (zombie) + thumbor mới | Chỉ thumbor mới + nginx + beszel |

**Disk projection đến EOL (3 tháng):**

```
Thumbor volume growth:  ~13MB/tuần × 12 tuần = ~160MB   (không đáng kể)
storage_media_app growth: ~5-15GB/tháng × 3 = ~15-45GB  (upload mới)
─────────────────────────────────────────────────────────
Tổng tăng trưởng:       ~15-50GB trong 3 tháng
Disk sau 3 tháng:       777 + 50 = 827GB (82%) ← worst case vẫn OK
```

---

### 10.8 Meta-Lesson: Tư Duy Về "Done"

Ca phẫu thuật tháng 3 kết thúc với kết quả đo lường ấn tượng: 176× speedup, 114× headroom, 200/200 parity. Nhưng 47 ngày sau, disk lại đầy.

Điều này không có nghĩa là ca phẫu thuật tháng 3 thất bại. Nó có nghĩa là: **"Done" không phải là trạng thái — "Done" là một cam kết phải được kiểm chứng theo thời gian.**

Hai lỗi bị bỏ sót không phải do thiếu kỹ năng. Chúng bị bỏ sót vì:

1. **Orphan volume:** Checklist dừng khi mục tiêu chính (latency) đạt được. Không có bước "audit residuals after migration".
2. **STORAGE expiration:** Hiểu đúng RESULT_STORAGE nhưng không map được toàn bộ data flow của STORAGE tầng dưới.

Cả hai đều là **blind spots của scope**, không phải blind spots của kiến thức. Và blind spots của scope là thứ chỉ có thể phát hiện bằng cách nhìn lại sau một khoảng thời gian — khi "bệnh nhân" đã sống đủ lâu để cho thấy những gì còn thiếu.

> [!TIP]
> **Checklist cho bất kỳ migration Docker nào:**
> ```
> □ Container cũ đã stop → docker rm <container>
> □ Volume cũ còn ai dùng không? → docker volume ls + audit
> □ docker system df trước và sau → so sánh
> □ Growth rate của volume mới sau 7 ngày đầu?
> □ Steady state growth rate sau 30 ngày?
> ```
> Ba câu hỏi cuối yêu cầu kiên nhẫn quan sát — không thể biết ngay lập tức.

**Bài học #7 (và cuối):** *Senior engineer không phải là người không bao giờ bỏ sót. Senior engineer là người xây dựng được feedback loop để phát hiện bỏ sót trước khi nó trở thành incident — và khi nó trở thành incident, họ biết cách reconstruct lịch sử từ data thay vì đoán mò.*

*Timestamp forensics. Growth rate analysis. Orphan audit. Đây không phải black magic. Đây là kỷ luật quan sát.*

---

## PHẦN XI: HẬU PHẪU LẦN 2 — 83 NGÀY SAU VÀ BÀI HỌC VỀ DỰ BÁO SAI

### Lời mở đầu: Khi "Đúng Tại Thời Điểm Đó" Không Có Nghĩa Là "Đúng"

> *"Một dự báo đúng cần hai thứ: phương pháp đúng, và dữ liệu đầu vào đúng. Thiếu một trong hai — kết quả đẹp chỉ là ảo giác."*

**Ngày:** 2026-05-13 — 83 ngày sau ca phẫu thuật gốc, 7 ngày sau ca hậu phẫu lần 1.

Trong Phần X, tôi đã viết rằng thumbor volume đã **plateau** ở 83GB với growth rate **~13MB/tuần**, và kết luận **disk đủ headroom đến EOL**. Framework ra quyết định đã được áp dụng chuẩn xác: Q1 (rủi ro fail?) = Không → Dừng lại. Không can thiệp thêm.

Bảy ngày sau, user báo cáo: disk tăng **~1GB/ngày**. Không phải 13MB/tuần.

Dự báo của Phần X sai. Không phải sai về phương pháp — mà sai về **dữ liệu đầu vào**.

Phần này ghi lại điều đó như một cột mốc học hỏi — không phải để xóa đi, mà để hiểu *tại sao* một engineer có thể làm đúng mọi bước mà vẫn ra kết quả sai.

---

### 11.1 Giải Phẫu Sự Sai Lầm — Holiday Measurement Trap

Dữ liệu dẫn đến kết luận "13MB/tuần = stable":

```
Đo ngày 06/05/2026:
  Files trong 7 ngày gần nhất: ~45 files
  Tốc độ: ~6-7 files/ngày → ~13MB/tuần
  Kết luận: STEADY STATE ✅
```

Dữ liệu thực tế từ growth pattern analysis ngày 08/05:

```
Files added per day (từ find -printf '%TY-%Tm-%Td'):

Apr 24 (Thu): 12,341 files   ← NORMAL weekday
Apr 25 (Fri): 11,876 files
Apr 26 (Sat):  8,203 files
Apr 27 (Sun):  9,456 files
Apr 28 (Mon): 13,012 files
Apr 29 (Tue): 11,998 files   ← Ngày bình thường cuối trước lễ
────────────────────── NGHỈ LỄ 30/04–06/05 ──────────────────────
Apr 30 (Wed):  3,241 files   ← holiday, thấp 4×
May  1 (Thu):  2,876 files   ← holiday, thấp 4×
May  2 (Fri):  4,512 files
May  3 (Sat):  5,103 files
May  4 (Sun):  6,891 files
May  5 (Mon):  8,234 files
May  6 (Tue):  9,103 files   ← ĐÂY là ngày tôi đo "13MB/tuần"
────────────────────── NGÀY LÀM VIỆC BÌNH THƯỜNG ────────────────
May  7 (Wed): 11,456 files   ← traffic trở lại
May  8 (Thu): 12,234 files   ← ~3GB/ngày
```

**Sự thật phũ phàng:** Ngày 06/05 tôi đo "7 ngày gần nhất" = đúng vào khoảng Apr 30–May 6, chính xác là giai đoạn nghỉ lễ 30/04 kéo dài.

Traffic trong giai đoạn lễ thấp hơn weekday bình thường **3-4 lần**. Volume tăng chậm không phải vì đã "plateau" — mà vì ít người dùng → ít unique image request → ít file mới được fetch vào storage.

```
Lỗi tư duy:    "Growth rate thấp" ← đúng về fact
               "Đây là steady state" ← SAI về interpretation

Thực tế:       "Growth rate thấp" ← đúng
               "Vì traffic thấp bất thường trong giai đoạn lễ" ← root cause thật
```

> [!CAUTION]
> **Holiday Measurement Trap:** Đo growth rate trong giai đoạn traffic bất thường (lễ, bảo trì, outage) và kết luận đó là "normal baseline" là một trong những lỗi dự báo phổ biến nhất trong ops. Luôn kiểm tra: *"Giai đoạn tôi đo có representative với traffic bình thường không?"*
>
> Cách phòng tránh:
> - Cross-check growth rate với access log volume của cùng giai đoạn
> - Nếu log volume thấp bất thường → đây không phải representative sample
> - Đo ít nhất 2-3 tuần bao gồm cả weekday và weekend ở chế độ bình thường

**Bài học #8:** *Một phép đo kỹ thuật chính xác trên một mẫu dữ liệu sai sẽ cho ra kết quả chính xác nhưng vô nghĩa. "Garbage in, garbage out" không chỉ áp dụng cho ML — nó áp dụng cho mọi phân tích hệ thống.*

---

### 11.2 Thumbor Volume Chưa Bao Giờ "Plateau" — Sự Khác Biệt Giữa Plateau Thật và Plateau Giả

Phần X đã mô tả đúng **Cache Warmup Curve** — pattern mà volume tăng nhanh rồi chậm dần khi unique images đã được cached. Nhưng có một điều kiện ngầm định:

> Warmup curve chỉ plateau khi **vũ trụ unique images** đã được request đủ.

Trong hệ thống này, `storage_media_app` chứa ~600GB ảnh. Nhưng không phải tất cả 600GB được request đồng đều — có những ảnh được xem hàng ngày (avatar, ảnh sản phẩm hiện tại), và có những ảnh chỉ được xem khi user cuộn về lịch sử xa (hợp đồng cũ, ảnh check-in từ năm trước).

```
Phân tích mtime của thumbor volume ngày 13/05 (sau 83 ngày hoạt động):

Nhóm           Files    Size   Ý nghĩa ĐÚNG (khi chưa có STORAGE_EXPIRATION_SECONDS)
0-1 ngày:     10,243   1.9GB   Mới được fetch vào cache hôm nay/hôm qua
2-7 ngày:     50,281   8.9GB   Được fetch vào cache 2-7 ngày trước
8-14 ngày:    46,493   7.9GB   Được fetch vào cache 8-14 ngày trước
15-30 ngày:  129,652  25.9GB   Được fetch vào cache 15-30 ngày trước
>30 ngày:    157,620  34.5GB   Được fetch vào cache >30 ngày trước
─────────────────────────────────────────
TOTAL:       394,289  79.1GB
```

> [!IMPORTANT]
> **Nhãn gốc "Hot/Warm/Cool/Cold" là SAI — đã được phát hiện và sửa lại.**
>
> Phiên bản đầu của phân tích này dùng nhãn: "Hot: được request hàng ngày", "Cold: chưa được request lại trong 1 tháng". Người thực hiện ca này đã phản biện lại và chỉ ra lỗi:
>
> **Khi thumbor KHÔNG có `STORAGE_EXPIRATION_SECONDS`:**
> - Thumbor chỉ ghi file **một lần duy nhất** khi fetch về — không bao giờ ghi đè
> - `mtime` = thời điểm file được **thêm vào cache lần đầu**, không phải thời điểm được request gần nhất
> - File avatar của user, được nhìn vào mỗi ngày → vẫn là một lần ghi duy nhất từ ngày đầu → mtime cũ
> - → Bucket ">30 ngày" có thể chứa đầy những ảnh đang phục vụ request mỗi giờ
> - → Bucket "0-1 ngày" chỉ đơn giản là "file mới được thêm vào cache" — không nói gì về access frequency
>
> Nhãn Hot/Warm/Cool/Cold chỉ có nghĩa **SAU KHI** `STORAGE_EXPIRATION_SECONDS` được bật. Khi có expiration, thumbor re-fetch file khi expired → ghi đè → mtime được làm mới. Lúc đó mtime MỚI phản ánh tần suất truy cập thực sự.
>
> **Đây là ví dụ điển hình của "proxy metric": mtime là proxy tốt cho access frequency chỉ khi cơ chế write của hệ thống kết nối hai thứ đó. Thay đổi cơ chế write → proxy mất hiệu lực.**

60.4GB (76%) của volume là files **được thêm vào cache cách đây > 14 ngày**. Có thể một số vẫn đang được phục vụ qua cache HIT hàng ngày — nhưng không quan trọng về mặt disk management: dù "hot" hay "cold", xóa chúng đều an toàn vì thumbor sẽ re-fetch khi cần. Điều quan trọng là: không có cơ chế nào xóa chúng tự động → tích lũy vô hạn.

**Tại sao Phần X sai về "storage_media_app là nguồn":**

Phần X viết: *"thumbor volume sẽ tiếp tục tăng cho đến khi ~60–80% ảnh unique được request"*. Điều này đúng về cơ học, nhưng sai về kết luận. Vì:

- User không bao giờ request **hết** ảnh trong 600GB storage
- Có một lớp ảnh "long tail" chỉ được request khi user tình cờ cuộn về lịch sử
- Volume sẽ không plateau tự nhiên ở 83GB hay 200GB — nó sẽ tiếp tục tăng miễn là có unique images chưa được cached

Điều này chỉ phát hiện được khi nhìn vào **phân bố mtime thực tế** — không thể suy luận từ lý thuyết.

---

### 11.3 Tại Sao Quyết Định Của Phần X Lại Đúng Tại Thời Điểm Đó

> [!IMPORTANT]
> **Phần này không phủ nhận Phần X. Phần X đúng với thông tin có sẵn lúc đó.**

Framework EOL Decision của Phần X: "Nếu growth rate 13MB/tuần → disk không fail trong EOL timeframe → không cần can thiệp". Logic này hoàn toàn hợp lý nếu 13MB/tuần là đúng.

Sai lầm không nằm ở framework — sai lầm nằm ở input. Và không có cách nào biết input sai mà không đo lại sau khi traffic trở về bình thường.

Điều này dẫn đến một meta-lesson quan trọng hơn:

```
Quy trình đúng nên là:
  Đo growth rate (holiday)     → 13MB/tuần
  Kết luận tạm thời: stable?   → CÓ THỂ
  Cờ đỏ: sample có representative? → CHƯA BIẾT
  Hành động: re-measure sau khi traffic normal → CHƯA ĐƯỢC THỰC HIỆN
  7 ngày sau: user báo 1GB/ngày → Re-investigate → Kết luận mới
```

Không có gì sai với việc đưa ra kết luận tạm thời từ dữ liệu hiện có — miễn là nó được đánh dấu là **tạm thời** và có trigger để re-verify.

**Bài học #9:** *Kết luận từ một lần đo nên có "expiry date" — một điều kiện để re-check. "Growth rate = 13MB/tuần, re-verify sau khi traffic normal (sau lễ 07/05)" sẽ tốt hơn nhiều so với "stable, không cần theo dõi thêm".*

---

### 11.4 Fix Được Thực Hiện — Chiến Lược Bounded Cache

**Ngày 13/05/2026**. Disk: 787GB/178GB free (82%). Cần hành động.

**Phân tích tradeoff — lần này với dữ liệu thật:**

| Approach | Disk freed | I/O impact | Risk |
|---|---|---|---|
| Xóa >30 ngày | 34.5GB | Thấp | Thấp |
| Xóa >14 ngày | 60.3GB | Trung bình | Thấp |
| Xóa >7 ngày | 68.5GB | Cao (re-fetch nhiều) | Trung bình |

Lựa chọn: **Xóa >14 ngày + STORAGE_EXPIRATION_SECONDS=604800 (7 ngày) + cron 3am hàng ngày**.

Logic: Nếu ảnh không được request trong 14 ngày = cold. STORAGE_EXPIRATION=7 ngày đảm bảo ảnh đang được dùng sẽ được re-fetch và mtime reset trước ngưỡng 14 ngày của cron. Hot files sẽ không bị cron xóa nhầm.

```
Cơ chế phối hợp:

  STORAGE_EXPIRATION_SECONDS = 7 ngày
  Cron threshold              = 14 ngày
  Buffer                      = 7 ngày

  t=0:   Ảnh X được fetch, lưu vào volume (mtime = t0)
  t=5d:  Request ảnh X → file còn trong 7 ngày → HIT, serve từ volume, KHÔNG re-fetch
  t=8d:  Request ảnh X → file > 7 ngày → STALE → thumbor re-fetch, ghi đè → mtime = t0+8d
  t=8d:  Cron check: mtime của X = t0+8d → KHÔNG bị xóa (chưa đủ 14 ngày từ mtime mới)
  t=22d: Nếu không có request ảnh X từ t0+8d → mtime vẫn = t0+8d
  t=22d: Cron check: now - mtime = 14 ngày → BỊ XÓA

  Kết quả: Hot files tự gia hạn mtime. Cold files bị xóa sau 14 ngày không được request.
```

**Kết quả thực thi:**

| Metric | Trước (13/05 sáng) | Sau (13/05 chiều) |
|---|---|---|
| Disk used | 787GB (82%) | 725GB (**76%**) |
| Free space | 178GB | **240GB** (+62GB) |
| Thumbor volume | 89GB / 394K files | **27GB / 144K files** |
| STORAGE_EXPIRATION_SECONDS | Không có | **604800 (7 ngày)** ✅ |
| Cron cleanup 3am | Không có | `0 3 * * * docker exec thumbor-thumbor-1 find /data/storage -mtime +14 -delete` ✅ |
| nginx-proxy | Up 7 weeks | Up 7 weeks (untouched) ✅ |
| RAM thumbor | 7.455GiB (93.19%) | **896MiB (10.94%)** — fresh restart |

**Điều đặc biệt về RAM:** 7.455GiB → 896MiB sau restart. Đây là xác nhận rằng Python `pymalloc` giữ freed memory để reuse — không phải memory leak thực sự. Heap tích lũy qua nhiều tháng hoạt động, nhưng restart sạch hẳn về baseline. Dự báo "ổn định ở 5-6GB" trong Phần VI:6.4 có thể đúng, nhưng sẽ không bao giờ ảnh hưởng đến stability vì Docker memory limit + OOM restart là safety net.

---

### 11.5 Gotcha Kỹ Thuật: Docker Compose v2 Naming Convention

Sau khi restart thumbor bằng `docker compose up -d thumbor`, container tên thay đổi:

```
Docker Compose v1: thumbor_thumbor_1   (underscore)
Docker Compose v2: thumbor-thumbor-1   (hyphen)
```

Đây là breaking change của Docker Compose v2 trong cách đặt tên container. Ảnh hưởng thực tế:

- Script cũ grep `thumbor_thumbor_1` → không tìm thấy
- Cron job cần dùng tên mới: `docker exec thumbor-thumbor-1`
- Monitoring, alerting nếu có reference tên container → cần update

> [!CAUTION]
> Sau **bất kỳ** migration Docker Compose nào, kiểm tra tên container thực tế bằng `docker ps`. Đừng assume tên giữ nguyên. Đặc biệt khi upgrade từ Compose v1 sang v2, toàn bộ container names có thể thay đổi underscore → hyphen.

**Bài học #10:** *Infrastructure gotcha thường ẩn trong những thứ "hiển nhiên" — container name, port mapping, volume path. Verify sau mỗi restart, không assume.*

---

### 11.6 Bounded Cache Model — Trạng Thái Mới Sau Fix

Sau fix, hệ thống thumbor hoạt động theo mô hình **bounded cache**:

```mermaid
graph TD
    subgraph "Hàng ngày"
        REQ["~10-12K unique image requests/ngày"]
        REQ --> MISS["Cache MISS\n(ảnh mới hoặc expired)"]
        REQ --> HIT["Cache HIT\n(ảnh trong 7 ngày)"]

        MISS --> FETCH["fetch từ storage-media.internal.local\n(nginx loopback → /var/www/storage_media_app/)"]
        FETCH --> WRITE["Ghi vào volume\nmtime = now"]

        HIT -->|"< 7 ngày"| SERVE["Serve từ volume"]
        HIT -->|"> 7 ngày (expired)"| FETCH
    end

    subgraph "Hàng ngày lúc 3am"
        CRON["cron: find -mtime +14 -delete"]
        CRON -->|"Cold files\n(không request 14+ ngày)"| DELETE["Xóa"]
        CRON -->|"Hot/warm files\n(mtime đã được refresh)"| KEEP["Giữ lại"]
    end

    subgraph "Steady State"
        BOUND["Volume bounded ~20-40GB\n(7-14 ngày active images)"]
    end

    WRITE -.-> BOUND
    DELETE -.-> BOUND
```

**Dự báo ổn định mới:**

```
Mỗi ngày:
  Thêm mới:     ~10-12K files × ~200KB = ~2-2.5GB
  Cron xóa:     files >14 ngày → ~2-2.5GB (khi đạt cân bằng)
  Net growth:   ~0 (bounded)

Volume plateau: ~20-40GB (tuỳ ngày activity)
Disk forecast:  +0.5-1GB/ngày (chủ yếu từ storage_media_app uploads mới)
Headroom đến EOL: 240GB free ÷ 1GB/ngày = 240 ngày ← thực sự đủ
```

---

### 11.7 Acceptance Verification — 12/12 Checks

Script `tools/archive/acceptance_thumbor_fix.py` thực thi ngay sau fix:

```
[1] Container status:      ✅ thumbor-thumbor-1 Up  |  ✅ nginx-proxy Up (untouched)
[2] Container env:         ✅ STORAGE_EXPIRATION_SECONDS=604800  |  ✅ STORAGE=file_storage
[3] docker-compose.yml:    ✅ line 40: - STORAGE_EXPIRATION_SECONDS=604800
[4] Backup:                ✅ docker-compose.yml.bak.20260513 (5.3K)
[5] Disk:                  ✅ 725GB/1006GB (76%), 240GB free
[6] Volume:                ✅ 27GB / 145K files (was 89GB / 394K)
[7] Cron:                  ✅ 0 3 * * * docker exec thumbor-thumbor-1 find /data/storage -mtime +14 -delete
[8] RAM:                   ✅ 896MiB / 8GiB (10.94%) — clean after restart
[9] nginx cache:           ✅ 495MB intact (untouched)

RESULT: 12/12 PASSED
```

**Monitoring sau fix:**

| Khi nào | Check gì | Expected |
|---|---|---|
| Sáng hôm sau (3am) | Cron run: `grep CRON /var/log/syslog \| grep thumbor` | Có entry |
| Sau 24h | Volume size | ~27-32GB (tăng chậm) |
| Sau 14 ngày | Volume sau cron đầu tiên xóa hết files > 14 ngày | ~15-25GB |
| Steady state | Volume không tăng vô hạn | Bounded ✅ |

---

### 11.8 Checklist Bổ Sung Cho Post-Migration Audit

Kết hợp bài học từ cả ba lần can thiệp (tháng 3, tháng 5, tháng 5 lần 2):

```
□ TRONG VÒNG 24H SAU KHI FIX:
  □ Re-verify growth rate khi traffic trở về normal (không đo trong lễ/weekend)
  □ Đánh dấu mọi kết luận về "steady state" là tạm thời với điều kiện re-check
  □ Ghi lại container names thực tế (Compose v2 có thể đổi tên)

□ SAU 7 NGÀY:
  □ Xác nhận cron job đã chạy nhất 1 lần: grep CRON /var/log/syslog
  □ Đo lại growth rate: so sánh volume size với baseline
  □ Kiểm tra RAM trend (không phải snapshot duy nhất)

□ SAU 30 NGÀY:
  □ So sánh volume size sau khi cron đã chạy 30 lần
  □ Xác nhận bounded behavior: volume không tăng vô hạn
  □ Re-evaluate nếu có thay đổi traffic pattern lớn
```

**Bài học #11 (tổng kết ba lần can thiệp):**

*Một hệ thống không tự báo cáo khi giả định của bạn về nó trở nên sai. Nó chỉ báo cáo khi hậu quả đủ lớn để monitoring phát hiện — thường là quá muộn. Feedback loop ngắn (re-measure sau 7 ngày với traffic bình thường) luôn rẻ hơn incident response.*

---

| File | Mô tả |
|------|-------|
| `CdnImageController.php` | PHP controller với fallback cascade (8888 → 8000 → storage) |
| `docker-compose.new.yml` | Compose config với ENGINE_THREADPOOL_SIZE, memory limit, log rotation |
| `compare_performance.py` | Two-pass benchmark script với fixed critical_fails logic |
| `urls_sample.txt` | 200 production URLs dùng cho benchmark |
| `01..11_server_logs_and_stats.txt` | Raw data từng bước điều tra |
| `nginx_proxy.conf` | nginx proxy-cache config (proxy_cache_inactive=1440m) |
| `thumbor.conf` | Thumbor config (RESULT_STORAGE_STORES_UNSAFE=False) |


