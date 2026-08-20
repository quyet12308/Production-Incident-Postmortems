# THE ONE SECOND TRAITOR
### Clock Skew, JWT Validation, và Cái Bẫy Thời Gian Trong Distributed System

> *Disclaimer: This engineering post-mortem document has been sanitized for confidentiality and NDA compliance. All proprietary business names, internal domains, and system IDs have been generalized. The architectural diagrams, runtime logs, mathematical models, and root-cause investigations reflect authentic production experience.*

> *"Distributed system không có 'bây giờ' duy nhất. Mỗi node có đồng hồ riêng, và khoảng cách giữa các đồng hồ đó — dù chỉ một giây — có thể làm sụp đổ toàn bộ tầng authentication."*

| Trường | Thông tin |
|---|---|
| **Ngày viết** | 2026-04-14 |
| **Hệ thống** | Enterprise Distributed CRM — PHP Legacy + .NET Microservices (EOL) |
| **Stack** | PHP Laravel (JWT issuer) + YARP Gateway (.NET 8) + Docker |
| **Triệu chứng bề mặt** | User không login được — bị đá ra màn hình login ngay sau khi đăng nhập |
| **Triệu chứng thật** | API `getSalesbyday` trả về HTTP 401 liên tục |
| **Root cause bề mặt** | JWT token bị reject bởi Gateway |
| **Root cause thật sự** | System clock của server Gateway chậm hơn PHP server **5 phút 1 giây** — vượt ngưỡng `ClockSkew` tolerance của .NET JWT validation đúng **1 giây** |
| **Thời gian bug im lặng** | ~295 ngày (server boot 25/06/2025 → threshold exceeded ~04/2026) |
| **Fix** | Force sync system clock từ HTTP Date header: `sudo date -s "$(curl -sI https://google.com \| grep -i '^date:' \| sed 's/[Dd]ate: //;s/\r//')"` |
| **Tác giả** | Trần Đăng Quyết |
| **Mục tiêu tài liệu** | **KHÔNG phải về JWT, KHÔNG phải về .NET** — về một class lỗi kinh điển trong mọi distributed system khi assumption "tất cả server cùng nhận thức về thời gian" bị phá vỡ |

> **Lưu ý đọc:** Document này dùng bug clock skew như một kính lúp. Mọi khái niệm transfer 100% sang bất kỳ hệ thống nào dùng timestamp-based validation: certificate TLS, signed URL S3, API signature AWS, TOTP 2FA, và mọi JWT implementation trên mọi ngôn ngữ.

---

## Mục lục

1. [Framing — Đây là bug gì thật sự?](#1-framing)
2. [Crime Scene — Tái Hiện Hiện Trường](#2-crime-scene)
3. [JWT Anatomy — Giải Phẫu Tờ Giấy Thông Hành](#3-jwt-anatomy)
4. [ClockSkew — Cơ Chế Phòng Thủ Và Giới Hạn Của Nó](#4-clockskew)
5. [The Math of Slow Death — 295 Ngày Trước Khi Vỡ](#5-the-math-of-slow-death)
6. [Root Cause Chain — NTP, UDP 123, và Sự Im Lặng Của Firewall](#6-root-cause-chain)
7. [FE Antipattern — Nuclear Option Trên Non-Critical API](#7-fe-antipattern)
8. [Debugging Methodology — Tư Duy Điều Tra Thực Tế](#8-debugging-methodology)
9. [Senior Takeaway — Ba Mental Model Cần Giữ](#9-senior-takeaway)

---

## 1. Framing

### Câu chuyện bề mặt

Ngày 14/04/2026. Nhiều khách hàng báo cáo: không login được vào hệ thống. Bật F12 lên xem network — lạ thay, login hoạt động bình thường. Đóng F12 lại — lỗi quay lại. Test đi test lại, lúc được lúc không, không theo quy luật rõ ràng.

Ban đầu: "Heisenbug — bug biến mất khi quan sát nó."

Sau điều tra: **không phải Heisenbug**. Không có magic. Chỉ là một sự trùng hợp thời gian rất tinh tế mà mắt thường không nhìn ra được.

### Câu chuyện thật sự

Đây là câu chuyện về **assumption ngầm nguy hiểm nhất trong distributed system**: *tất cả các node đều có cùng nhận thức về thời gian.*

JWT token được PHP server ký lúc `T`. Gateway validator nhận token và hỏi: *"Token này hợp lệ từ khi nào?"* — câu trả lời là `T`. Gateway nhìn đồng hồ của mình thấy `T - 5m01s`. Kết luận: *"Token chưa đến giờ hiệu lực."* Từ chối.

Không ai sai. PHP làm đúng. Gateway làm đúng. .NET ClockSkew làm đúng. Nhưng hai server không cùng nhận thức về "bây giờ là mấy giờ" — và đó đủ để phá vỡ toàn bộ auth flow.

> **Cross-reference:** Trong các tài liệu sự cố phân tán khác, lỗi thường xảy ra do network timeout (failure ở tầng network transport) hoặc exception bị nuốt trong worker (failure ở tầng application logic). Bug này khác hoàn toàn: không có crash nào cả. Mọi component hoạt động đúng như thiết kế — chỉ có **assumption về shared state (thời gian)** bị phá vỡ ở tầng infrastructure.

---

## 2. Crime Scene

### 2.1 Kiến trúc hệ thống

```mermaid
graph TD
    A["Browser\nUser login"] --> B["PHP Auth Server\nclock: T+5m01s\nNTP: synced ✅"]
    B --> C["JWT Token\nnbf = T+5m01s\nexp = T+20m01s"]
    C --> D["YARP Gateway (.NET)\nclock: T\nNTP: NOT synced ❌"]
    D --> E{"Validate nbf\nT >= T+5m01s - 5m\nT >= T+01s\nFALSE"}
    E -->|401 Unauthorized| F["FE nhận 401"]
    F --> G["FE: clear session\nredirect login"]
    G --> A

    style B fill:#51cf66,color:#fff
    style D fill:#ff6b6b,color:#fff
    style E fill:#ff6b6b,color:#fff
    style G fill:#ffa94d,color:#fff
```

### 2.2 Bằng chứng không thể chối cãi từ Gateway log

5 lần lỗi liên tiếp, đo khoảng cách:

```
ValidFrom: 03:30:56  │  Gateway time: 03:25:55  │  Lệch: 5m 01s
ValidFrom: 03:31:03  │  Gateway time: 03:26:02  │  Lệch: 5m 01s
ValidFrom: 03:31:09  │  Gateway time: 03:26:08  │  Lệch: 5m 01s
ValidFrom: 03:31:21  │  Gateway time: 03:26:20  │  Lệch: 5m 01s
ValidFrom: 03:31:22  │  Gateway time: 03:26:21  │  Lệch: 5m 01s
```

**Lệch đúng 5 phút 1 giây, không thay đổi.** Đây không phải random drift — đây là fixed offset giữa hai server clock. Error message đầy đủ:

```
Microsoft.IdentityModel.Tokens.SecurityTokenNotYetValidException:
IDX10222: Lifetime validation failed. The token is not yet valid.
ValidFrom (UTC): '04/14/2026 03:30:56', Current time (UTC): '04/14/2026 03:25:55'.
```

### 2.3 Xác nhận clock skew bằng timedatectl

```bash
# PHP Server (app01)
Universal time: Tue 2026-04-14 04:34:50 UTC
System clock synchronized: yes    ← NTP đang hoạt động ✅

# PHP Server (app02)
Universal time: Tue 2026-04-14 04:34:52 UTC
System clock synchronized: no     ← NTP có vấn đề ⚠️
RTC time: Tue 2026-04-14 04:25:13 ← Hardware clock lệch 9 phút!

# Gateway (worker node)
Universal time: Tue 2026-04-14 04:30:01 UTC
System clock synchronized: no     ← NTP KHÔNG hoạt động ❌

# Kết quả: Gateway chậm hơn PHP ~4m49s tại thời điểm đo
# (Lúc lỗi ban đầu: 5m01s — NTP đã từ từ kéo lại một phần)
```

> [!CAUTION]
> **`System clock synchronized: no` với `NTP service: active` là dấu hiệu nguy hiểm.** NTP service đang chạy nhưng không sync được — giống như quạt có điện nhưng cánh quạt bị kẹt. Clock tự trôi mà không có cơ chế kéo về. Trên server worker: `journalctl -u systemd-timesyncd` trả về hoàn toàn trống — không một lần sync thành công trong 10 tháng kể từ khi boot.

---

## 3. JWT Anatomy

### 3.1 Ba cái "đồng hồ" trong một JWT token

JWT (JSON Web Token) là một tờ giấy thông hành kỹ thuật số. Bên trong nó có ba timestamp:

```json
{
  "iss": "http://auth-service.internal-api.local/api/auth/login",
  "iat": 1776141035,
  "nbf": 1776141035,
  "exp": 1776141935,
  "sub": 1001,
  "tenant_id": 101
}
```

| Claim | Tên đầy đủ | Ý nghĩa | Giá trị trong case này |
|---|---|---|---|
| `iat` | Issued At | Token được tạo lúc nào | `2026-04-14 04:30:35 UTC` |
| `nbf` | Not Before | Token hợp lệ từ khi nào | `2026-04-14 04:30:35 UTC` (= iat) |
| `exp` | Expires | Token hết hạn lúc nào | `2026-04-14 04:45:35 UTC` (+15 phút) |

**PHP đang làm đúng:** `nbf = iat` — token hợp lệ kể từ đúng lúc được ký. Không có bug trong PHP code.

### 3.2 Tại sao `nbf` tồn tại?

`nbf` sinh ra để giải quyết một vấn đề thực tế: trong hệ thống phân tán, đôi khi bạn muốn issue một token nhưng nó chỉ được phép dùng sau một khoảng thời gian (ví dụ: token để reset password chỉ có hiệu lực sau 5 phút để tránh replay attack tức thì). Trong hầu hết các hệ thống, `nbf = iat` — token có hiệu lực ngay lập tức.

---

## 4. ClockSkew

### 4.1 ClockSkew là gì?

ClockSkew là **vùng đệm dung sai thời gian** được build vào thư viện JWT validation để xử lý thực tế rằng các server trong distributed system không bao giờ có đồng hồ hoàn toàn đồng bộ.

Đây là feature của `Microsoft.IdentityModel.Tokens` — một thư viện .NET, không phải Linux, không phải OS. Nó implement khuyến nghị trong RFC 7519 (JWT spec) về clock tolerance.

```csharp
// Trong Gateway — Program.cs
options.TokenValidationParameters = new TokenValidationParameters
{
    ValidateLifetime = true,
    ValidateIssuerSigningKey = true,
    IssuerSigningKey = new SymmetricSecurityKey(...)
    // ClockSkew KHÔNG được set → dùng default = TimeSpan.FromMinutes(5)
};
```

### 4.2 Cơ chế toán học

```
Không có ClockSkew:
─────[nbf]──────────────[exp]─────────────▶ time
      ▲ valid from here   ▲ invalid after here

Có ClockSkew = 5 phút:
─[nbf-5m]──[nbf]────────[exp]──[exp+5m]──▶ time
  ▲ valid from here              ▲ invalid after here
```

Hai công thức kiểm tra:
```
nbf check: currentTime >= nbf - clockSkew
exp check: currentTime <= exp + clockSkew
```

### 4.3 Tại sao 5 phút default nhưng vẫn lỗi?

```
Clock drift thực tế:  5 phút 01 giây
ClockSkew tolerance:  5 phút 00 giây
                      ──────────────
Hụt:                          1 giây ← kẻ phản bội

Phép tính cụ thể:
  nbf          = 03:30:56
  clockSkew    = 00:05:00
  gatewayTime  = 03:25:55

  check: 03:25:55 >= 03:30:56 - 00:05:00
         03:25:55 >= 03:25:56
         FALSE ❌ — thiếu đúng 1 giây
```

> [!IMPORTANT]
> **5 phút default không phải số ngẫu nhiên.** Microsoft chọn 5 phút sau khi nghiên cứu drift rate thực tế của server hardware trong enterprise environments. Con số này đủ để bù cho hầu hết clock drift tự nhiên. Trong case này, nó đã bảo vệ hệ thống trong 295 ngày — chỉ thất bại khi infrastructure NTP bị broken hoàn toàn từ ngày đầu.

---

## 5. The Math of Slow Death

### 5.1 Tại sao không lỗi sớm hơn?

Đây là câu hỏi then chốt. Server boot ngày 25/06/2025 — tại sao mãi đến tháng 4/2026 mới lỗi?

```
Clock drift rate: ~1 giây/ngày (11.8 ppm — hoàn toàn bình thường
                                 cho hardware không có NTP)

Sau 30 ngày:  ~30 giây lệch  → ClockSkew 5 phút bù được ✅
Sau 90 ngày:  ~90 giây lệch  → ClockSkew 5 phút bù được ✅
Sau 150 ngày: ~150 giây lệch → ClockSkew 5 phút bù được ✅
Sau 290 ngày: ~290 giây lệch → ClockSkew 5 phút bù được ✅
Sau 295 ngày: ~295 giây lệch → ClockSkew 5 phút bù được ✅
Sau 301 ngày: ~301 giây lệch → VƯỢT ngưỡng 1 giây → LỖI ❌

301 ngày sau 25/06/2025 ≈ 22/04/2026
```

**ClockSkew đã làm đúng nhiệm vụ của nó trong 295 ngày.** Nó không phải bug. Người code Gateway không sai. 5 phút default là đủ cho mọi hệ thống có NTP hoạt động bình thường. Chỉ khi NTP broken hoàn toàn, drift tích lũy đủ lớn để vượt ngưỡng.

### 5.2 Tại sao intermittent (lúc được lúc không)?

```mermaid
graph LR
    A["NTP kéo clock về\n(từ từ, slew mode)"] --> B["Drift < 5m\nToken valid ✅"]
    B --> C["NTP không sync được\nDrift tăng lại"]
    C --> D["Drift > 5m01s\nToken invalid ❌"]
    D --> A
```

`systemd-timesyncd` khi có thể sync (dù UDP 123 thường bị chặn, đôi khi slip qua) sẽ *slew* — kéo clock về từ từ từng giây, không jump. Điều này tạo ra dao động xung quanh ngưỡng 5 phút: lúc dưới → OK, lúc trên → lỗi.

### 5.3 Tại sao F12 "fix" được?

```
Không có F12:
Login (T=0) → Dashboard load → getSalesbyday gọi ngay (T+0.5s)
                                Token 0.5 giây tuổi → LỖI ❌

Có F12 mở:
Login (T=0) → User nhìn Network tab, inspect... → getSalesbyday (T+5m30s)
                                                   Token 5.5 phút tuổi → OK ✅
```

Không phải Heisenbug. Không phải magic. **Người dùng vô tình chờ đủ 5 phút khi F12 mở** (do thao tác chậm hơn, do inspect network). Token đã đủ tuổi vượt ngưỡng `nbf - clockSkew`. Hoàn toàn deterministic, chỉ là timing coincidence.

> [!TIP]
> **Heisenbug thật sự** là bug thay đổi behavior do hành động quan sát (ví dụ: thêm log làm thay đổi timing của race condition). **Bug này không phải Heisenbug** — behavior không thay đổi, chỉ là timing của test vô tình rơi vào window thành công. Phân biệt hai loại này quan trọng vì chúng có debug methodology hoàn toàn khác nhau.

---

## 6. Root Cause Chain

### 6.1 Tại sao NTP không hoạt động?

```bash
# /etc/systemd/timesyncd.conf trên worker
[Time]
#NTP=0.debian.pool.ntp.org 1.debian.pool.ntp.org ...   ← COMMENT HẾT
#FallbackNTP=0.debian.pool.ntp.org ...                  ← COMMENT HẾT
```

Config mặc định của Debian dùng compiled-in NTP servers. Nhưng:

```
Internet NTP servers (pool.ntp.org)
              ↑
        UDP port 123
              ↑
      [FIREWALL / PROXY]  ← UDP 123 bị chặn
              ↑
     Worker server node
```

```bash
# Verify: ping được nhưng NTP không được
ping pool.ntp.org     → ✅ ICMP đi qua
ntpdate pool.ntp.org  → ❌ "ntpdig: no eligible servers" (UDP 123 blocked)
```

### 6.2 Full chain từ infrastructure đến UI

```
[Tháng 6/2025]
Server worker boot
NTP service start → cố sync → UDP 123 blocked → fail im lặng
journalctl -u systemd-timesyncd → TRỐNG RỖNG (0 lần sync thành công)

[Tháng 6/2025 → Tháng 4/2026]
Clock tự trôi ~1 giây/ngày
ClockSkew 5 phút bù được → hệ thống hoạt động bình thường
Không ai biết NTP broken

[~22/04/2026]
Drift vượt 5 phút 01 giây
JWT validation bắt đầu fail
FE nhận 401 → nuclear logout → user thấy "không login được"
Khách hàng báo cáo sự cố
```

> [!CAUTION]
> **NTP failure là silent failure loại nguy hiểm nhất.** `NTP service: active` nhưng `System clock synchronized: no` — service chạy, không crash, không alert, không log error rõ ràng. Bạn chỉ biết nó broken khi hậu quả xuất hiện — và hậu quả có thể xuất hiện sau nhiều tháng, dưới dạng một bug hoàn toàn khác (auth failure, không phải "NTP problem"). Đây là lý do monitoring phải bao gồm `timedatectl` check, không chỉ service health check.

---

## 7. FE Antipattern

### 7.1 Cái gì đã xảy ra ở FE?

API `getSalesbyday` là **report API trên dashboard** — API đầu tiên được gọi sau login, và hoàn toàn non-critical (chỉ hiển thị biểu đồ doanh thu).

FE xử lý 401 từ API này bằng cách: clear toàn bộ session, redirect về login. User thấy: "không login được."

### 7.2 Pattern sai và pattern đúng

```
Pattern FE hiện tại (SAI):
Bất kỳ API nào → 401 → xóa session + logout

Tại sao sai:
401 có thể xảy ra vì vô số lý do không liên quan đến session:
- Clock skew (case này)
- Service tạm thời restart
- Token vừa được issue (race condition)
- Network glitch
- Bug ở service đó
→ Treating tất cả như "session expired" là over-reaction
```

```
Pattern đúng (cho API non-critical như report):
401 → Thử refresh token 1 lần
    → Refresh OK → retry request → tiếp tục bình thường
    → Refresh fail → đây MỚI là dấu hiệu session thực sự hết hạn → logout

4xx (non-401)  → Hiện error toast, giữ session, cho user retry
5xx            → Retry với exponential backoff, hiện degraded state
Timeout        → Retry 1-2 lần, không động vào session
```

| API type | 401 behavior đúng |
|---|---|
| `/auth/login`, `/auth/refresh` | Logout ngay |
| `/auth/me`, `/user/profile` | Logout ngay |
| Bất kỳ business API nào (report, order, member...) | Thử refresh trước, chỉ logout nếu refresh fail |

> [!TIP]
> **Rule ngón tay cái:** Chỉ logout khi chính **auth endpoint** thất bại, không phải khi bất kỳ API nghiệp vụ nào nhận 401. Một API report lỗi không có nghĩa là session của bạn đã chết — nó có nghĩa là API đó đang có vấn đề.

---

## 8. Debugging Methodology

### 8.1 Quá trình điều tra thực tế

**Bước 1 — Hypothesis ban đầu (sai):**
F12 fix → Heisenbug hypothesis → nghĩ đến race condition, caching, screen size.

**Bước 2 — Thu hẹp bằng localStorage intercept:**
```javascript
// Inject vào console để intercept fetch calls
window._debugLog = [];
const _fetch = window.fetch;
window.fetch = function(...args) {
  return _fetch.apply(this, args).then(res => {
    window._debugLog.push({ url: args[0], status: res.status });
    localStorage.setItem('__debug', JSON.stringify(window._debugLog));
    return res;
  });
};
// Sau khi repro: JSON.parse(localStorage.getItem('__debug'))
```
*Không hoạt động* — FE clear localStorage khi logout. Nhưng kỹ thuật này vẫn valid cho các case khác.

**Bước 3 — Gateway log:**
```bash
docker logs --tail 500 -t <gateway_container_id>
```
→ Tìm thấy `SecurityTokenNotYetValidException` với timestamp cụ thể.

**Bước 4 — Đo clock skew:**
```bash
# Trên tất cả server, cùng thời điểm
timedatectl
date -u
```
→ Confirm gap ~5 phút giữa PHP server và Gateway.

**Bước 5 — Decode JWT:**
```bash
# Paste token vào jwt.io hoặc:
echo "<JWT_PAYLOAD_BASE64>" | base64 -d | python3 -m json.tool
```
→ Confirm `nbf = iat` — PHP không có bug.

**Bước 6 — Fix hạ tầng:**
```bash
sudo date -s "$(curl -sI https://google.com | grep -i '^date:' | sed 's/[Dd]ate: //;s/\r//')"
sudo hwclock --systohc
```

### 8.2 Checklist đầu tiên khi gặp auth failure trong microservices

```
□ 1. timedatectl trên TẤT CẢ nodes — TRƯỚC KHI đọc bất kỳ dòng code nào
□ 2. Gateway/proxy log: tìm SecurityTokenException, ValidationException
□ 3. Decode JWT: kiểm tra nbf, exp có bất thường không
□ 4. So sánh timestamp trong JWT với server time hiện tại
□ 5. Kiểm tra NTP status: System clock synchronized: yes/no
```

> [!IMPORTANT]
> **Thứ tự quan trọng.** Phần lớn auth bug trong distributed system bắt nguồn từ infrastructure (clock, network, certificate expiry), không phải application code. Kiểm tra infrastructure trước tiết kiệm nhiều giờ debug code vô ích.

---

## 9. Senior Takeaway

### Mental Model 1: Distributed Systems Không Có "Bây Giờ" Duy Nhất

Einstein đúng: time is relative. Trong software, mỗi server có đồng hồ riêng. JWT, TLS certificate, S3 presigned URL, AWS API signature, TOTP 2FA — tất cả dựa vào assumption *mọi node đồng thuận về thời gian*. Khi assumption đó vỡ, failure xuất hiện ở tầng nghiệp vụ (auth, security) dù root cause ở tầng infrastructure (clock).

**Practical rule:** Bất kỳ hệ thống nào có nhiều hơn 1 server, NTP không phải "nice to have" — nó là prerequisite của correctness.

### Mental Model 2: Silent Accumulation → Threshold Failure

Một số bug không xuất hiện ngay khi được introduce. Chúng tích lũy im lặng — drift 1 giây/ngày — cho đến khi vượt ngưỡng. Lúc đó "đột ngột" lỗi, dù không ai thay đổi gì.

```
Tháng 1-9: hệ thống chạy bình thường
Tháng 10:  lỗi "đột ngột" xuất hiện
Reality:   drift đã tích lũy từ ngày đầu, chỉ vừa vượt threshold
```

**Implication cho monitoring:** Monitor threshold proximity, không chỉ monitor failure. Ví dụ: alert khi `clock offset > 3 phút` (trước khi đến 5 phút ngưỡng fail), không đợi đến khi 401 xuất hiện.

### Mental Model 3: Symptom Distance From Root Cause

```
User thấy:        "Không login được"              ← 4 layer từ root cause
FE developer:     "API getSalesbyday lỗi 401"     ← 3 layer từ root cause
BE developer:     "JWT validation fail"           ← 2 layer từ root cause
DevOps:           "Clock skew 5m01s"              ← 1 layer từ root cause
Root cause:       "NTP blocked by firewall"       ← root cause thật
```

Mỗi layer nhìn thấy một symptom khác nhau. Junior developer dừng lại ở layer 3-4. Senior engineer trace ngược đến layer 1. Kỹ năng quan trọng không phải là biết nhiều — mà là biết cách đặt câu hỏi đúng để đi xuống layer tiếp theo.

---

*Tài liệu này là một phần trong chuỗi Troubleshooting Journals — ghi lại các case thực tế từ quá trình vận hành hệ thống phân tán. Mục tiêu: đúc kết tư duy debugging, không phải ghi nhớ lệnh.*
