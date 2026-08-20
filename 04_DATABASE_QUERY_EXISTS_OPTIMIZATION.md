# PHANTOM SERVICE — EXISTS KILLS LEFT JOIN
### Nhật Ký 2 Ngày Debug Xuyên PHP → Nginx LB → .NET:
### Câu Chuyện Của Assumption, Rabbit Hole Và Một SQL Pattern Nguy Hiểm

> *Disclaimer: This engineering post-mortem document has been sanitized for confidentiality and NDA compliance. All proprietary business names, internal domains, and server IPs have been generalized. The architectural diagrams, query execution plans, code diffs, and root-cause investigations reflect authentic production experience.*

> *"Kẻ thù không phải là bug. Kẻ thù là cái assumption được tin tưởng quá sớm — rồi dẫn cả đội vào rừng. Bug chỉ là thứ chờ ở cuối rừng."*

| | |
|---|---|
| **Hệ thống** | Enterprise Legacy CRM (PHP) + ReportService (.NET) |
| **Ngày** | 30–31/03/2026 |
| **Triệu chứng** | Stock report lọc theo 4 kho: trả về 13 sản phẩm thay vì 90 (category MÁY ĐIỆN) |
| **Thời gian thực tế** | ~2 ngày |
| **Root cause** | `EXISTS` filter trong `.NET` `StockReportRepository.cs` biến `LEFT JOIN` thành `INNER JOIN` ngầm |
| **Kết quả** | ✅ Fixed — xóa 2 dòng `EXISTS`, thêm `ILogger` |

---

## LỜI MỞ ĐẦU — KHI KHÔNG AI BIẾT HỆ THỐNG TRÔNG NHƯ THẾ NÀO

Tháng 3/2026. Một khách hàng báo cáo: báo cáo tồn kho khi lọc theo kho trả về ít sản phẩm hơn hẳn khi không lọc. Category "MÁY ĐIỆN" (id: 66927): không lọc → **90 sản phẩm**. Lọc theo 4 kho (3453, 3452, 3454, 3769) → **13 sản phẩm**. Mất 77 sản phẩm.

Về mặt lý thuyết, lọc theo kho chỉ nên thay đổi số liệu tồn kho, không phải số lượng sản phẩm. Người dùng muốn thấy tất cả sản phẩm với số tồn kho tương ứng ở từng kho — kể cả những sản phẩm đang có tồn kho bằng 0. Đây là yêu cầu hoàn toàn hợp lý: biết cái gì đang hết hàng cũng quan trọng như biết cái gì đang còn hàng.

Tài liệu này không phải câu chuyện về một bug khó. Đây là câu chuyện về **2 ngày debug đúng kỹ thuật nhưng sai địa điểm** — và những gì học được từ hành trình đó.

Đặc biệt, tài liệu này ghi lại cả những lần sai hướng, không phải để tự trách, mà vì **những lần đi sai đường dạy nhiều hơn những lần đi thẳng đến đích**.

---

## PHẦN I — BẢN ĐỒ HỆ THỐNG: CÁI BIẾT VÀ CÁI KHÔNG BIẾT

### 1.1 Kiến trúc thực tế (vẽ lại SAU KHI debug xong)

```mermaid
flowchart TD
    A[Client Browser/App]
    B[api-report.internal-crm.local<br/>public domain]
    C[Load Balancer Node<br/>⚠️ không phải upstream thật]

    D[app01<br/>10.0.0.64]
    E[app02<br/>10.0.0.65]

    F[port 443 → /crm_api_base<br/>api.internal-crm.local]
    G[port 8080 → /crm_api_service_v2<br/>PHP repo debug]
    H[port 8081]

    I[.NET ReportService]
    J[GET /api/stock-report]
    K[StockReportController]
    L[StockReportRepository<br/>🔥 BUG HERE]

    A --> B
    B --> C

    C --> D
    C --> E

    D --> F
    D --> G

    E --> H
    G -. internal call .-> I

    I --> J
    J --> K
    K --> L
```

**Điều quan trọng nhất của sơ đồ này:** `api-report.internal-crm.local/api/report/stock-report` **không** đi vào PHP codebase `/crm_api_service_v2`. Nó đi vào **.NET ReportService** — một service hoàn toàn khác, trên một codebase hoàn toàn khác.

### 1.2 Hai codebase trên cùng server — không ai document

| Codebase | Path | Domain phục vụ | Port |
|---|---|---|---|
| PHP Laravel | `/var/www/crm_api_service_v2` | `domain02.internal-crm.local`, `10.0.0.64` | 8080 |
| PHP Laravel (base) | `/var/www/crm_api_base` | `api.internal-crm.local` | 443 |
| **.NET ReportService** | *(trên infrastructure khác)* | **`api-report.internal-crm.local`** | — |

Không có tài liệu nào ghi điều này. Phải tự phát hiện qua 2 ngày debug.

### 1.3 Vendor-versioned API — hidden contract

PHP Laravel trong codebase này dùng **Dingo API**. Khi gọi không có header `Accept`:

```http
# Không có Accept header → Dingo trả về behavior mặc định
GET /api/report/pos/stock-report
```

```http
# Có đúng Accept header → Dingo route vào đúng API version
GET /api/report/pos/stock-report
Accept: application/vnd.app.v1+json
```

Đây là **hidden contract** — không document, không visible, chỉ biết khi gọi sai và nhận response lạ.

### 1.4 Câu hỏi đáng lẽ phải là Bước 0 (nhưng không ai hỏi)

> **"Domain `api-report.internal-crm.local` đang serve request từ codebase nào?"**

Nếu câu hỏi này được hỏi đầu tiên, toàn bộ 2 ngày debug có thể rút xuống còn 2 giờ.

---

## PHẦN II — HÀNH TRÌNH ĐIỀU TRA: ĐI ĐÚNG QUY TRÌNH, SAI ĐỊA ĐIỂM

### Giai đoạn 1 — AI đọc sai clue, chỉ sai function

**Điểm xuất phát:** AI nhận được response format từ log API thực tế:

```json
{
  "data": [
    {
      "stt": 1,
      "product_code": "KH-3801",
      "product_name": "Máy Xoa Vữa...",
      "warehouse_stock": ["2", "0", "0", "1"],
      "total_stock": "3"
    }
  ],
  "meta": {
    "attributes": [
      {"slug": "KHO PHẠM LÊ ĐỨC", "sort_order": 1},
      {"slug": "Kho GV", "sort_order": 2}
    ]
  }
}
```

AI phân tích format `warehouse_stock`, `attributes` → kết luận: đây là output của `getProductInStock` trong `PosReportService.php`.

**Tại sao AI sai:** AI đọc **output shape** thay vì đọc **route file**. `warehouse_stock` là format của **.NET ReportService** — không tồn tại trong PHP codebase. Nhưng lúc đó không ai biết điều này.

**Những gì đã sửa trong PHP (sai function):**

```php
// ❌ Sửa nhầm getProductInStock — không liên quan đến bug

// Đổi join → leftJoin
$query = $query->leftJoin(DB::raw('(select variation_id, sum(qty_available) qty_available...

// Thêm COALESCE
DB::raw('COALESCE(tb_all_stock.qty_available, 0) as all_quantity')

// Thêm guard
if (empty($stockIds)) $stockIds = [0];
```

Deploy lên server. PHP-FPM reload. Chờ log.

**Kết quả: Không có log `[STOCK_REPORT]` nào xuất hiện.**

> [!IMPORTANT]
> **Signal bị bỏ qua:** "Không có log sau deploy" là dấu hiệu mạnh rằng đang gọi sai function hoặc sai service. Signal này bị giải thích nhầm thành "có thể deploy chưa đúng" — dẫn đến giai đoạn tiếp theo.

---

### Giai đoạn 2 — Nghi ngờ deployment, xác minh hạ tầng

**Chuỗi điều tra trên server:**

```bash
# app01 — xác minh code đã deploy
grep -c "STOCK_REPORT" /var/www/crm_api_service_v2/app/Services/Report/PosReportService.php
# Output: 5 → code đúng chỗ

# Reload PHP-FPM lần nữa
systemctl reload php7.4-fpm

# Check log
tail -n 2000 laravel-2026-03-31.log | grep "STOCK_REPORT"
# Output: (trống)
```

Code đã deploy đúng. PHP-FPM đã reload. Nhưng không có log.

**Lúc này bắt đầu nghi ngờ về hạ tầng.** Phát hiện lần lượt:

1. Có Load Balancer phía trước — node test ban đầu chỉ là debug node, không phải upstream
2. app01 (`10.0.0.64`) và app02 (`10.0.0.65`) mới là nơi xử lý request thật
3. Nginx config trên app01 có **2 server block khác nhau** phục vụ 2 codebase
4. Domain `api-report.internal-crm.local` — không có trong bất kỳ nginx config nào trên app01/app02

```bash
# nginx config trên app01 (đã tìm thấy)
cat /etc/nginx/conf.d/crm_api_v2.conf
# → server_name: 10.0.0.64, port 8080, root: /crm_api_service_v2

cat /etc/nginx/conf.d/crm_api_base.conf
# → server_name: api.internal-crm.local, port 443, root: /crm_api_base
```

`api-report.internal-crm.local` — vắng mặt hoàn toàn trong mọi config đã tìm thấy.

**Phát hiện Dingo vendor-versioned API:**

```bash
# Test LOCAL với đúng headers
curl http://127.0.0.1:8080/api/report/pos/stock-report \
  -H "Host: 10.0.0.64" \
  -H "Accept: application/vnd.app.v1+json" \
  -H "Authorization: Bearer ..."

# → total: 4017, format có "summation", "stock_quantity" → getStockReport PHP ✓
```

```bash
# Test DOMAIN không có Accept header
curl https://api-report.internal-crm.local/api/report/stock-report \
  -H "Authorization: Bearer ..."

# → total: 13, format có "warehouse_stock", "attributes" → KHÁC HOÀN TOÀN
```

**Hai test, hai URL path khác nhau, hai response format hoàn toàn khác nhau.** Đây là clue quan trọng nhất — nhưng mất thêm thời gian để giải mã đúng.

---

### Giai đoạn 3 — Tìm lại đúng function PHP (nhưng vẫn sai codebase)

Sau khi dùng thêm một AI khác để cross-check, phát hiện:

```php
// routes/api/v1/report.php
$api->group(['prefix' => 'report/pos', ...], function($api) {
    $api->get('stock-report', 'PosReportController@getStockReport');  // line 48
    // ...
    $api->get('stock-product', 'PosReportController@getProductInStock');  // line 57
});
```

**AI đầu tiên đã sai từ bước 1.** `getProductInStock` là handler của `/api/report/stock-product` (endpoint khác). Handler của `/api/report/stock-report` (với prefix `pos`) là **`getStockReport`**.

**Bug trong `getStockReport` PHP (phân tích lại):**

```php
// LEFT JOIN đúng — nhưng bị triệt tiêu bởi WHERE bên dưới
->leftjoin('variation_branch_details as vld', 'variations.id', '=', 'vld.variation_id')

// ❌ WHERE này biến LEFT JOIN thành INNER JOIN ngầm
if (!empty($branches)) {
    $query->whereIn('vld.branch_id', $branches);
}
```

**Fix PHP (đúng):** Chuyển filter vào trong closure của `leftjoin`:

```php
// ✅ Sau fix: filter nằm trong ON condition, không phải WHERE
->leftjoin('variation_branch_details as vld', function ($join) use ($branches) {
    $join->on('variations.id', '=', 'vld.variation_id');
    if (!empty($branches)) {
        $join->whereIn('vld.branch_id', $branches);
    }
})
// WHERE whereIn đã được xóa
```

Deploy lại. Local test: **4017 sản phẩm** ✓. Domain test: **vẫn 13**.

---

### Giai đoạn 4 — Khoảnh khắc vỡ ra

**Câu hỏi cuối cùng được đặt ra:**

> "Tìm `warehouse_stock` trong toàn bộ PHP codebase."

```bash
grep -rn "warehouse_stock" /var/www/crm_api_service_v2/app --include="*.php"
# Output: (trống — không tìm thấy gì)
```

`warehouse_stock` không tồn tại trong PHP. Không có Presenter nào xây dựng format này. Không có Controller nào trả về format này.

**Kết luận duy nhất:** `api-report.internal-crm.local/api/report/stock-report` **không phải PHP**. Đây là một service khác — .NET ReportService.

2 ngày debug PHP là 2 ngày debug sai codebase.

---

## PHẦN III — GIẢI PHẪU BUG THẬT SỰ

### 3.1 StockReportRepository.cs — kiến trúc dynamic SQL pivot

```
Request: stock_id[] = [3453, 3452, 3454, 3769]
    │
    ▼
Bước 1: Query danh sách branches từ DB → [branch_3453, branch_3452, branch_3454, branch_3769]
    │
    ▼
Bước 2: Build CASE WHEN columns động cho mỗi branch
    SUM(CASE WHEN vbd.branch_id = 3453 THEN vbd.qty_available ELSE 0 END) AS 'branch_3453'
    SUM(CASE WHEN vbd.branch_id = 3452 THEN vbd.qty_available ELSE 0 END) AS 'branch_3452'
    ...
    │
    ▼
Bước 3: Build WHERE + GROUP BY → execute → transform → response
```

Kiến trúc này **về cơ bản là đúng**. `CASE WHEN` per branch là cách chuẩn để làm pivot trong SQL. Vấn đề chỉ nằm ở 2 dòng được thêm vào sau:

### 3.2 Hai dòng EXISTS — kẻ triệt tiêu im lặng

**SQL được sinh ra KHI CÓ branch filter (trước fix):**

```sql
SELECT
    v.id as variation_id,
    p.code AS product_code,
    p.name AS product_name,
    c.name AS category_name,
    u.actual_name AS unit_name,

    -- Đúng: chỉ tính tổng của các kho được chọn
    SUM(CASE WHEN vbd.branch_id IN (3453,3452,3454,3769)
        THEN COALESCE(vbd.qty_available, 0) ELSE 0
    END) AS total_stock,

    -- Đúng: pivot column per branch
    SUM(CASE WHEN vbd.branch_id = 3453 THEN vbd.qty_available ELSE 0 END) AS 'branch_3453',
    SUM(CASE WHEN vbd.branch_id = 3452 THEN vbd.qty_available ELSE 0 END) AS 'branch_3452',
    SUM(CASE WHEN vbd.branch_id = 3454 THEN vbd.qty_available ELSE 0 END) AS 'branch_3454',
    SUM(CASE WHEN vbd.branch_id = 3769 THEN vbd.qty_available ELSE 0 END) AS 'branch_3769'

FROM variations v
INNER JOIN products p ON p.id = v.product_id
LEFT JOIN variation_branch_details vbd ON vbd.variation_id = v.id  -- LEFT JOIN → đúng
LEFT JOIN units u ON u.id = p.unit_id
LEFT JOIN categories c ON c.id = p.category_id

WHERE p.tenant_id = @tenant_id
    AND p.is_inactive = 0
    AND p.category_id IN (66927)

    -- ❌ ĐÂY LÀ BUG: EXISTS loại bỏ sản phẩm không có record trong 4 kho
    AND EXISTS (
        SELECT 1 FROM variation_branch_details vbd2
        WHERE vbd2.variation_id = v.id
        AND vbd2.branch_id IN (3453, 3452, 3454, 3769)
    )

GROUP BY v.id, p.code, c.name, p.name, u.actual_name
ORDER BY p.code
```

**SQL được sinh ra SAU fix (2 dòng EXISTS bị xóa):**

```sql
-- Chỉ xóa dòng AND EXISTS (...) ở cả countQuery lẫn dataQuery
-- Không thay đổi gì khác

WHERE p.tenant_id = @tenant_id
    AND p.is_inactive = 0
    AND p.category_id IN (66927)
    -- ✅ Không còn EXISTS — LEFT JOIN hoạt động đúng
    -- Sản phẩm không có record trong vbd → vbd columns = NULL → CASE WHEN = 0
```

**Kết quả:**

| Trạng thái | Total sản phẩm | Cơ chế |
|---|---|---|
| Không filter kho | 90 | Không có EXISTS → LEFT JOIN giữ tất cả |
| Filter kho (trước fix) | **13** | EXISTS loại 77 sản phẩm không có record trong 4 kho |
| Filter kho (sau fix) | **90** | Không EXISTS → LEFT JOIN + CASE WHEN = 0 cho kho trống |

### 3.3 Tại sao 77 sản phẩm bị mất?

```
77 sản phẩm trong category MÁY ĐIỆN bị loại vì:
┌─────────────────────────────────────────────────────────┐
│ EXISTS yêu cầu: variation_branch_details phải có ít nhất│
│ 1 record với branch_id IN (3453, 3452, 3454, 3769)       │
│                                                          │
│ Sản phẩm bị loại khi:                                   │
│  - Chưa từng được nhập kho vào 4 kho này                │
│  - Chỉ có record ở kho khác (không trong danh sách)     │
│  - qty_available = 0 nhưng không có record trong vbd    │
│                                                          │
│ LEFT JOIN đã được viết đúng → sản phẩm không có record  │
│ sẽ ra NULL → CASE WHEN = 0 (đúng nghiệp vụ)            │
│ Nhưng EXISTS phủ nhận hoàn toàn tác dụng của LEFT JOIN  │
└─────────────────────────────────────────────────────────┘
```

### 3.4 Tại sao dev trước viết vậy?

Đây không phải lỗi kỹ thuật — là lỗi **mental model về nghiệp vụ**.

**Câu hỏi A (dev trước nghĩ):** *"Chỉ hiển thị sản phẩm có hàng trong kho được chọn"*  
→ `EXISTS` là đúng cho câu hỏi này

**Câu hỏi B (yêu cầu thực tế):** *"Hiển thị tất cả sản phẩm, tính số tồn theo kho được chọn"*  
→ `EXISTS` là sai cho câu hỏi này — `CASE WHEN` đủ rồi

Ngoài ra, `EXISTS` còn có thể được thêm vào vì **performance**: giảm số hàng JOIN trước khi GROUP BY. Đây là premature optimization đổi **correctness** lấy **speed** — sai hoàn toàn về ưu tiên.

---

## PHẦN IV — PATTERN NGUY HIỂM: LEFT JOIN BỊ TRIỆT TIÊU

### 4.1 Cơ chế

```sql
-- Bạn viết LEFT JOIN với ý định giữ lại NULL rows:
LEFT JOIN variation_branch_details vbd ON vbd.variation_id = v.id

-- Nhưng WHERE/EXISTS sau đó hủy bỏ hoàn toàn ý định đó:
WHERE vbd.branch_id IN (...)           -- Cách 1: WHERE trực tiếp
AND EXISTS (SELECT 1 FROM vbd WHERE branch_id IN (...))  -- Cách 2: EXISTS

-- Kết quả: sản phẩm không có record trong vbd → bị loại
-- LEFT JOIN hành xử như INNER JOIN
```

**Rule nhớ mãi:**

> Nếu muốn giữ NULL rows từ LEFT JOIN, mọi filter liên quan đến bảng đó
> phải nằm trong **ON condition**, không phải **WHERE clause**.

```sql
-- ✅ Đúng: filter trong ON — NULL rows được giữ lại
LEFT JOIN variation_branch_details vbd
    ON vbd.variation_id = v.id
    AND vbd.branch_id IN (3453, 3452, 3454, 3769)

-- ❌ Sai: filter trong WHERE — NULL rows bị loại
LEFT JOIN variation_branch_details vbd ON vbd.variation_id = v.id
WHERE vbd.branch_id IN (3453, 3452, 3454, 3769)
```

### 4.2 Pattern tái diễn 2 lần trong 1 tuần, 2 ngôn ngữ khác nhau

**PHP — `getStockReport` trong `PosReportService.php`:**
```php
// LEFT JOIN đúng
->leftjoin('variation_branch_details as vld', 'variations.id', '=', 'vld.variation_id')

// WHERE triệt tiêu LEFT JOIN
$query->whereIn('vld.branch_id', $branches);  // ❌
```

**.NET — `StockReportRepository.cs`:**
```csharp
// LEFT JOIN đúng (line 94)
LEFT JOIN variation_branch_details vbd ON vbd.variation_id = v.id

// EXISTS triệt tiêu LEFT JOIN (line 111 và 141)
AND EXISTS (SELECT 1 FROM variation_branch_details vbd2
    WHERE vbd2.variation_id = v.id AND vbd2.branch_id IN @branch_ids)  // ❌
```

**Hai developer khác nhau. Hai ngôn ngữ khác nhau. Cùng một sai lầm tư duy.**

Điều này chứng minh: đây không phải lỗi ngẫu nhiên — đây là **pattern sai tư duy phổ biến** mà bất kỳ developer nào cũng có thể mắc phải khi làm report query với filter động.

### 4.3 Dấu hiệu nhận biết nhanh

> **Nếu thêm filter mà số hàng kết quả giảm đột ngột → nghi ngờ ngay LEFT JOIN đang bị triệt tiêu.**

Trong case này: 90 → 13 khi thêm filter kho = giảm 86% số hàng. Đây không phải behavior bình thường của một "column filter".

---

## PHẦN V — KIỂM KÊ SAI LẦM (KHÔNG PHỤ TRÁCH, CHỈ GHI NHẬN)

| # | Sai lầm | Ai | Thời điểm | Hậu quả | Bài học |
|---|---------|-----|-----------|---------|---------|
| 1 | Đọc output format thay vì đọc route file | AI | Ngay từ đầu | Fix sai function `getProductInStock`, mất ~1 ngày | Route file là source of truth duy nhất cho "function nào xử lý endpoint này" |
| 2 | Không verify domain → codebase nào trước khi code | Tôi | Trước khi bắt đầu | 2 ngày debug sai codebase hoàn toàn | "Domain này serve từ codebase nào?" = câu hỏi bắt buộc |
| 3 | Assume "PHP system = bug trong PHP" | Cả hai | Trước khi bắt đầu | Không nghĩ đến .NET service | Hybrid system cần map trước, assume sau |
| 4 | Bỏ qua signal "không có log" quá lâu | Cả hai | Sau deploy lần 1 | Mất thêm thời gian loop deployment | "Không có log" = đang gọi sai function/service, không phải bug deploy |
| 5 | Commit fix sai (`getProductInStock`) lên branch `develop` | Tôi | Sau deploy lần 1 | PHP codebase có rác commit | Verify root cause trước khi commit bất cứ thứ gì |

---

## PHẦN VI — GIÁ TRỊ LẤY ĐƯỢC: MENTAL MODELS LÂU DÀI

### 6.1 SQL — LEFT JOIN + WHERE/EXISTS = INNER JOIN ngầm

**Rule:**
```
Muốn giữ NULL rows từ LEFT JOIN?
→ Mọi filter của bảng đó phải nằm trong ON condition
→ Không được nằm trong WHERE clause hoặc EXISTS subquery
```

**Checklist khi viết report query với LEFT JOIN:**
- [ ] Có filter nào sau LEFT JOIN không?
- [ ] Filter đó nằm ở ON hay WHERE?
- [ ] Nếu WHERE: có muốn giữ NULL rows không? Nếu có → chuyển vào ON

### 6.2 SQL — "Filter" trong pivot report ≠ `WHERE`

```
Filter theo dimension (warehouse, branch, date range)
trong một pivot report có 2 ý nghĩa hoàn toàn khác nhau:

┌──────────────────────────────────────────────────────────┐
│ ROW filter (WHERE)      │ COLUMN filter (CASE WHEN)      │
│─────────────────────────│────────────────────────────────│
│ Giảm số hàng kết quả    │ Giữ nguyên số hàng kết quả    │
│ "Chỉ hiển thị SP có hàng│ "Hiển thị tất cả SP,           │
│  trong kho này"         │  tính số lượng theo kho này"   │
│                         │                                │
│ Dùng khi: user muốn     │ Dùng khi: response có dạng     │
│ filter bỏ data          │ array/pivot per column         │
└──────────────────────────────────────────────────────────┘
```

**Dấu hiệu response cần COLUMN filter (không phải ROW filter):**
Response format có `warehouse_stock: [x, x, x, x]` → đây là pivot → filter chỉ được ảnh hưởng đến **giá trị trong array**, không phải số lượng hàng.

### 6.3 Debug hybrid system — "Map before touch"

**5 câu hỏi bắt buộc trước khi đọc dòng code đầu tiên:**

```
1. Domain này (api-xxx.example.com) đang serve từ codebase nào?
2. Request đi qua LB không? LB route đến upstream nào?
3. Có bao nhiêu service/codebase liên quan đến feature này?
4. Endpoint URL này có trong route file của codebase đang xem không?
   (Grep route file trước, không assume)
5. Response format này được build ở đâu?
   (Grep distinctive field như "warehouse_stock" — nếu không thấy → sai codebase)
```

### 6.4 "Không có log sau deploy" là signal mạnh nhất

```
Sau khi thêm log và deploy:
  - Có log xuất hiện → đang gọi đúng function ✓
  - Không có log    → đang gọi SAI function hoặc SAI service

Không có log KHÔNG CÓ NGHĨA là:
  - Deploy sai chỗ (đã grep xác nhận)
  - PHP-FPM chưa reload (đã reload rồi)
  - Log level sai (các log khác vẫn ra)

Có log KHÔNG CÓ NGHĨA là bug đã được fix — chỉ có nghĩa là đang gọi đúng chỗ.
```

### 6.5 AI orchestration — assumption contamination chain

```
[Tôi] "Bug trong PHP"  ← assumption không được kiểm chứng
    │
    ▼
[AI]  nhận context "PHP" → phân tích PHP log → tìm PHP function → kết luận PHP function
    │
    ▼
[Tôi] tin AI → fix PHP → deploy → không có kết quả
    │
    ▼
[Loop] tiếp tục trong context PHP... cho đến khi tự đặt câu hỏi khác
```

**Rule dùng AI trong debug đa tầng:**
> AI tối ưu trong **hướng bạn chỉ**. Nếu bạn chỉ sai hướng, AI sẽ tối ưu rất giỏi trong hướng sai đó.
>
> Trước khi delegate cho AI: tự hỏi *"Context tôi đang cho AI có được verify chưa, hay chỉ là assumption?"*

**Dấu hiệu cần reset context và re-evaluate:**
- Deploy + reload nhiều lần → không có thay đổi gì
- Đã sửa theo đề xuất → vẫn giống triệu chứng ban đầu
- Đang fix ở một layer nhưng symptom đến từ layer khác

---

## PHẦN VII — NỢ KỸ THUẬT GHI NHẬN

*(Không xử lý — hệ thống EOL. Ghi nhận để biết rủi ro.)*

| Item | Rủi ro | Ghi chú |
|---|---|---|
| Không có system map cho hybrid PHP/.NET | 🔴 HIGH | Mỗi bug mới phải rediscover toàn bộ infrastructure |
| Hidden contract: `Accept` header + `Host` header không document | 🟡 MEDIUM | Developer mới debug mất nhiều giờ chỉ để biết cách gọi API |
| PHP commit rác: `getProductInStock` bị sửa nhầm | 🟡 MEDIUM | Nên revert về original trước khi EOL migration |
| 2 codebase trên cùng server (`crm_api_base` + `crm_api_service_v2`) | 🟡 MEDIUM | Dễ nhầm khi deploy, khi đọc log |
| `api-report.internal-crm.local` không xuất hiện trong nginx config app01/app02 | 🟡 MEDIUM | LB routing config ở đâu không rõ — rủi ro khi LB thay đổi |

---

## PHỤ LỤC — BẰNG CHỨNG KỸ THUẬT

### A. Response format so sánh — PHP vs .NET

```json
// PHP getStockReport (/api/report/pos/stock-report + Accept header)
// → 4017 kết quả khi lọc 4 kho
{
  "data": [{"id": 652967, "stock_quantity": "19.0000", "total_sold": 20, ...}],
  "meta": {
    "summation": {"total_sold": 691662, "stock_price": 4049741239, ...},
    "pagination": {"total": 4017}
  }
}

// .NET StockReportRepository (/api/report/stock-report, không cần Accept header)
// → 13 kết quả khi lọc 4 kho (BUG), 90 kết quả sau fix
{
  "data": [{"stt": 1, "product_code": "KH-3801", "warehouse_stock": ["2","0","0","1"], ...}],
  "meta": {
    "attributes": [{"slug": "KHO PHẠM LÊ ĐỨC", "sort_order": 1}, ...],
    "pagination": {"total": 13}  // → 90 sau fix
  }
}
```

### B. Code diff .NET — 2 dòng bị xóa

```csharp
// StockReportRepository.cs — ExportStockReportAsync()

// ❌ TRƯỚC (line ~111): EXISTS trong countQuery
if (request.branch_ids != null && request.branch_ids.Any())
{
    queryParams.Add("@branch_ids", request.branch_ids);
    dataQuery = dataQuery.Replace("SUM(COALESCE(...))",
        "SUM(CASE WHEN vbd.branch_id IN @branch_ids ...)");

    // ❌ DÒNG NÀY BỊ XÓA:
    countQueryBuilder.Append(" AND EXISTS (SELECT 1 FROM variation_branch_details vbd2 WHERE vbd2.variation_id = v.id AND vbd2.branch_id IN @branch_ids)");
}

// ❌ TRƯỚC (line ~141): EXISTS trong dataQuery
if (request.branch_ids != null && request.branch_ids.Any())
{
    // ❌ DÒNG NÀY BỊ XÓA:
    dataQuery.Append(" AND EXISTS (SELECT 1 FROM variation_branch_details vbd2 WHERE vbd2.variation_id = v.id AND vbd2.branch_id IN @branch_ids)");
}
```

### C. PHP fix — getStockReport (đúng về logic, không phải service của production URL này)

```php
// PosReportService.php — getStockReport()
// Fix này đúng về mặt kỹ thuật cho PHP endpoint /api/report/pos/stock-report

// ❌ Trước: WHERE triệt tiêu LEFT JOIN
->leftjoin('variation_branch_details as vld', 'variations.id', '=', 'vld.variation_id')
// ...
if (!empty($branches)) {
    $query->whereIn('vld.branch_id', $branches);
}

// ✅ Sau: filter trong closure ON condition
->leftjoin('variation_branch_details as vld', function ($join) use ($branches) {
    $join->on('variations.id', '=', 'vld.variation_id');
    if (!empty($branches)) {
        $join->whereIn('vld.branch_id', $branches);
    }
})
```

### D. File references

| File | Nội dung |
|------|---------|
| `logs/log_goods/log_api_1.txt` | Response format ban đầu — dẫn AI vào giả thuyết sai |
| `logs/log_goods/log_server_3.txt` | SSH session app02: git log, curl test, grep STOCK_REPORT |
| `logs/log_goods/log_server_4.txt` | Nginx config app01 và app02 |
| `logs/log_goods/log_server_6.txt` | Git pull cả 2 server, local test vs domain test — clue quyết định |
| `logs/log_goods/log_chatgpt_1.txt` | Debug session với AI khác — phát hiện vendor-versioned API, Host routing |
| `scripts/patch_stock_report.py` | Python script vá PHP — đúng logic, sai codebase |
| `ReportService.Infrastructure/Persistence/Repositories/PosSystem/StockReportRepository.cs` | File .NET chứa bug thật sự |

---

*Tài liệu này được viết không phải để trình bày những gì đúng ngay từ đầu — mà để ghi lại cả những lần đi sai đường. Vì trong engineering, biết mình đã sai ở đâu và tại sao có giá trị hơn nhiều so với chỉ biết đáp án đúng là gì.*

*Những lần đi sai đường trong case này — assume PHP, không map infrastructure, bỏ qua signal "không có log" — đều là những sai lầm có thể xảy ra với bất kỳ developer nào trong bất kỳ hệ thống phức tạp nào. Ghi lại chúng là cách duy nhất để đảm bảo không lặp lại.*
