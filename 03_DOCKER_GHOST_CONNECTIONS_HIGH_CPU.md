# GHOST CONNECTIONS — 9 CÁI BÓNG MA VÀ 900% CPU
### Nhật Ký Giải Phẫu Một Con Bug Không Có Bug

> *Disclaimer: This engineering post-mortem document has been sanitized for confidentiality and NDA compliance. All proprietary business names, external IP addresses, and specific customer tags have been generalized. The architectural diagrams, runtime logs, kernel metrics, and root-cause investigations reflect authentic production experience.*

> *"Đây không phải là bug. Mọi thứ hoạt động đúng như thiết kế. Cái chết của hệ thống đến từ sự giao thoa giữa những quyết định đúng đắn."*

**Ngày thực hiện:** 08/05/2026  
**Hệ thống:** Infrastructure & DevOps — Sandbox Worker VPS (`10.0.0.130:2224`)  
**Stack:** Docker 24 / dockerd (Go runtime) / Linux process model / SSH Automation  
**Kết quả:** ✅ CPU giảm từ **900% → 0.2%** bằng cách kill 14 PIDs — 0 dòng code thay đổi, 0 service restart  

---

## LỜI MỞ ĐẦU: KHI BỆNH NHÂN LÀ MỘT BÓNG MA

Tháng 5/2026. Sandbox Worker VPS bắt đầu bị CPU cao bất thường — load average 9.17 trên 16 cores, kéo dài nhiều ngày. RAM thoải mái (2.8GB/31GB). Không có deploy gì mới. Không có service nào crash. Mọi container đều chạy bình thường.

`ps aux` trả về một gợi ý: `dockerd` — 64.2% CPU (thực ra đây là average lịch sử; đo real-time bằng `pidstat` mới ra 899%).

Con bug này sẽ dạy một bài học không thể học từ sách: **emergent behavior** — khi sự giao thoa của những thứ đúng đắn tạo ra hành vi không ai thiết kế.

---

## PHẦN I: KHÁM NGHIỆM HIỆN TRƯỜNG

### 1.1 Bản đồ hệ thống lúc tiếp nhận

```
VPS 10.0.0.130
├── sandbox_php (port 2222, hostname: app)
│   └── PHP backend, 27 supervisor workers → Load: 0.09 ✅
└── sandbox_dotnet (port 2224, hostname: worker)
    ├── 20 containers running (.NET services + Client Prod)
    ├── 18 containers exited
    └── dockerd PID 1314 → CPU: ??? ← chưa biết thực
```

**Điều đầu tiên sai:** Tôi dùng `ps aux` để đánh giá CPU của dockerd, thấy **64.2%** và nghĩ "khá cao". Sai. `ps aux` hiển thị average CPU **từ lúc process khởi động** — dockerd đã chạy từ 2025, nên con số này bị pha loãng bởi hàng trăm ngày bình thường.

**Bài học #1:** Để đo CPU real-time của một process, dùng `pidstat -u -p <pid> 1 5` — 5 sample, mỗi 1 giây. Không phải `ps aux`.

```
# ps aux:  dockerd 64.2%  ← trung bình lịch sử, vô nghĩa
# pidstat: dockerd 899%   ← real-time, đây mới là thực tế
             ^usr: 418%   ^sys: 481%
```

**Dấu hiệu quan trọng nhất:** `%system (481%) > %user (418%)`. Điều này có nghĩa: không phải CPU đang tính toán gì — CPU đang bị cuốn vào kernel syscalls. Đây là dấu hiệu của scheduler overhead, lock contention, hoặc I/O wait được mask.

### 1.2 Loại bỏ những nghi can sai

Trước khi tìm ra thủ phạm thực sự, đã đi qua 3 nghi can sai:

```mermaid
flowchart TD
    START["🚨 dockerd 899% CPU\n%sys > %usr"] --> H1 & H2 & H3

    H1["Nghi can 1: Docker build cache\n12.43GB, 170 entries reclaimable"] -->|"Build cache GC chỉ chạy khi\ncó build mới hoặc daemon idle prune\nKHÔNG phải continuous spin"| WRONG1["❌ Không phải"]

    H2["Nghi can 2: DNS error loop\nsystemd-resolved DEAD\nDocker query 127.0.0.53 → refused"] -->|"Mỗi 5 phút, 20 containers × 2-10 errors\n= ~80 errors/phút → có gây log noise\nNHƯNG không đủ để tạo 899% CPU"| WRONG2["⚠️ Secondary, không phải chính"]

    H3["Nghi can 3: Container logs spam\nchatservices, client_dotnet_app"] -->|"chatservices: 92 lines/min → bình thường\nCác container khác: near 0"| WRONG3["❌ Không phải"]

    WRONG1 --> NEXT["Điều tra sâu hơn"]
    WRONG2 --> NEXT
    WRONG3 --> NEXT

    NEXT --> TRUTH["🔍 ss -xp | grep docker.sock\n→ 8+ persistent connections\n→ Tất cả là 'docker logs' CLI"]

    style TRUTH fill:#ffa94d,color:#fff
    style WRONG1 fill:#868e96,color:#fff
    style WRONG2 fill:#868e96,color:#fff
    style WRONG3 fill:#868e96,color:#fff
```

**Quan sát quan trọng:** Nghi can 1 (build cache) chỉ là phân tích bề mặt — không đủ hiểu cơ chế. Phải đào sâu hơn bằng công cụ đo lường socket thực tế.

---

## PHẦN II: GIẢI PHẪU — 5 LỚP HIỂU BIẾT

Để hiểu root cause, cần hiểu 5 khái niệm độc lập. Mỗi cái đúng hoàn toàn. Sự giao thoa của chúng tạo ra disaster.

### Lớp 1: Unix Process Groups — Khi Con Sống Sau Khi Cha Chết

Khi bạn SSH vào server và chạy `docker logs callservice-api-1 --tail 500`:

```
[Laptop] --SSH--> bash (parent) --fork--> docker logs (child)
```

Khi SSH connection đóng (timeout, network drop, Ctrl+C), `bash` nhận SIGHUP và chết. Nhưng `docker logs` đã được fork thành một process riêng. Nếu nó không nhận SIGHUP, nó sống tiếp.

**Câu hỏi:** Tại sao `docker logs` không nhận SIGHUP?

**Trả lời:** SIGHUP chỉ được broadcast tới process group khi terminal (PTY) đóng. SSH non-interactive (`exec_command()` trong Paramiko, hoặc `ssh host "command"`) **không tạo PTY** — nó chỉ tạo pipe cho stdin/stdout/stderr. Không có PTY → không có controlling terminal → không có SIGHUP khi SSH đóng.

```
SSH với PTY (ssh host, ssh -t):
  SSH close → kernel send SIGHUP → bash SIGHUP → docker logs SIGHUP → chết

SSH không có PTY (exec_command, ssh host "cmd"):
  SSH close → pipe stdin đóng → bash chết
           → docker logs: stdin là /dev/null, KHÔNG phải pipe → không nhận tín hiệu gì
           → docker logs tiếp tục chạy, orphaned, adopt bởi PID 1
```

**`ssh_multi.py` dùng `exec_command()` — không có PTY.** Đây là thiết kế hợp lý cho automation. Nhưng nó có hệ quả: mọi long-running command chạy qua `ssh_multi.py` sẽ trở thành zombie nếu kết nối bị đóng.

### Lớp 2: Pipe vs Socket — Stdout Đi Đâu?

`docker logs` kết nối tới dockerd qua Unix socket, nhận log stream, rồi **ghi ra stdout**. Khi SSH đóng, stdout của `docker logs` là một pipe dẫn đến SSH process đã chết.

```
dockerd ──[socket]──> docker logs ──[pipe/stdout]──> SSH ──[TCP]──> Laptop (đã đóng)
                                            ↑
                                     Pipe buffer: đầy và không drain được nữa
```

**Câu hỏi:** Khi pipe buffer đầy và receiver (SSH) chết, `docker logs` có nhận được EPIPE (broken pipe) không?

**Trả lời:** Thường thì có — nhưng Go runtime thay đổi điều này.

### Lớp 3: Go SIGPIPE Suppression — Quyết Định Thiết Kế Làm Thay Đổi Tất Cả

Go runtime (từ Go 1.x) **chủ động block SIGPIPE** và convert thành EPIPE error return từ `write()`. Đây là quyết định đúng đắn cho server applications — không muốn server process chết khi một client disconnect.

Nhưng `docker logs` CLI cũng là một Go program. Và nó có một goroutine writer đang block trên **Go channel** (chờ data từ upstream), không phải trực tiếp gọi `write()`:

```go
// Pseudo-code của docker logs goroutine:
for {
    data := <-logChannel     // Block ở đây (Go channel)
    err := stdout.Write(data) // Chỉ gọi write() khi có data
    // Nếu pipe đầy, goroutine sẽ block ở Write() và cuối cùng nhận EPIPE
    // Nhưng: nếu upstream (dockerd) không gửi data mới, goroutine MÃI MÃI block ở <-logChannel
}
```

Với containers không log nhiều (gym services, call service...), **dockerd không gửi data mới liên tục**. Goroutine writer của `docker logs` park trên Go channel, chờ data không bao giờ đến, không bao giờ gọi `write()`, không bao giờ nhận EPIPE.

**Bằng chứng:** `/proc/<pid>/wchan = futex_wait_queue_me` — goroutine đang park trên Go internal futex/channel, KHÔNG phải trên `write()`. Đây là dấu hiệu chắc chắn của goroutine bị stuck trong Go scheduler.

### Lớp 4: Backpressure Chain — Tại Sao dockerd Bị Ảnh Hưởng?

`docker logs` CLI giữ một socket connection đến dockerd. Mỗi connection tạo goroutines trong dockerd để:
- Đọc log từ container log file
- Gửi qua socket đến CLI
- Theo dõi connection state

Khi `docker logs` CLI bị stuck (stdout pipe đầy, goroutine park), **socket buffer giữa dockerd và CLI** cũng đầy. dockerd goroutines cố ghi vào socket, block, tạo backpressure:

```
Container log file
       ↓
dockerd goroutine đọc log ──[socket buffer, ĐẦY]──> docker logs CLI
       ↑ block ở đây                                       ↑ stuck
       |                                              goroutine park trên channel
       |
     Tiếp tục block, không release, chiếm slot trong Go scheduler
```

### Lớp 5: Go Scheduler Overhead — Từ 1 Zombie Thành 900% CPU

Go dùng M:N threading: N goroutines chạy trên M OS threads (M << N). Go scheduler phân phối goroutines theo round-robin, preempt mỗi ~10ms bằng signal SIGURG.

Với 9 zombie connections (từ 14 PIDs trùng với 9 unique connections), dockerd tích lũy **~27+ goroutines bị stuck** (3 goroutines/connection):

```
Bình thường:    37 goroutines active
Sau zombie:     37 + 27 = 64 goroutines
Trong đó:       27 goroutines STUCK — không bao giờ progress

Go scheduler behavior:
- Mỗi 10ms: preempt goroutine đang chạy, schedule goroutine tiếp theo
- Round-robin qua 64 goroutines, kể cả 27 cái stuck
- Mỗi lần schedule stuck goroutine: futex() syscall → park → wake → park lại
- 27 stuck goroutines × scheduler loop × 10ms interval = massive futex() volume
- %sys >> %usr ← đây là lý do
```

**Tổng hợp:** Không có bug nào. Mọi thứ hoạt động đúng thiết kế:
- Unix không broadcast SIGHUP qua non-PTY SSH → **đúng**
- Go suppress SIGPIPE, block trên channel → **đúng cho server apps**
- dockerd tạo goroutines per connection → **đúng**
- Go scheduler preempt tất cả goroutines kể cả stuck → **đúng, không phân biệt được**

Sự giao thoa tạo ra: **9 zombie connections → 27 stuck goroutines → 900% CPU scheduler overhead**.

---

## PHẦN III: FORENSIC EVIDENCE — TRƯỚC KHI KILL

Quy tắc phẫu thuật: **không kill khi chưa có bằng chứng**. Thu thập forensic trước:

```bash
# 1. Xác nhận zombie processes (wchan = stuck trong Go runtime)
for pid in <list>; do
    echo "PID $pid | wchan=$(cat /proc/$pid/wchan) | cmd=$(cat /proc/$pid/cmdline | tr '\0' ' ')"
done

# Output:
# PID 160317 | wchan=futex_wait_queue_me | cmd=docker logs --tail 500 ef2e40af91e2
# PID 233165 | wchan=futex_wait_queue_me | cmd=docker logs --tail 300 callservice-api-1
# ... (14 PIDs, tất cả wchan=futex_wait_queue_me)
```

```bash
# 2. Xác nhận stdout là broken pipe (không drain được)
ls -la /proc/160317/fd/ | grep pipe
# fd 1 -> pipe:[123456]   ← stdout là pipe
# Pair pipe không còn reader (SSH đã chết)
```

```bash
# 3. Baseline CPU trước kill
pidstat -u -p 1314 1 5
# Average: %usr=418, %sys=481 → TOTAL 899%
```

**Timeline zombie tích lũy** (từ process start time):

| Ngày tạo zombie | Số lượng | Source |
|---|---|---|
| 14/04/2026 | 2 PIDs | `docker logs callservice-api-1` — điều tra cũ |
| 27/04/2026 | 4 PIDs | `docker logs callservice-api-1` — điều tra mới |
| 06/05/2026 | 2 PIDs | `docker logs client_dotnet_app` — check service |
| 07/05/2026 | 1 PID | `docker logs identity-api-1` — check nhanh |
| **Tổng** | **9 connections** (14 PIDs) | Tất cả: điều tra SSH không dùng timeout |

**24 ngày tích lũy.** Không ai nhận ra vì CPU tăng dần, không có spike đột ngột.

---

## PHẦN IV: PHẪU THUẬT — KILL VÀ ĐO

```bash
kill 160317 160487 160546 233165 233166 2223948 2224251 \
     3449721 3449722 3449899 3449900 3450648 3452487 3452488
```

Kết quả đo lường sau 5 giây:

| Metric | Trước | Sau | Thay đổi |
|---|---|---|---|
| dockerd CPU | **899%** | **0.2%** | ÷ 450 |
| Load avg (1m) | **9.17** | **2.35** | giảm 74% |
| Load avg (5m) | 9.11 | 6.87 | đang giảm |
| docker socket connections | 14+ | 1 | ÷ 14 |

Sau 15 phút: load avg 0.01. 16 cores của server về trạng thái idle hoàn toàn.

**Không một dòng code nào thay đổi. Không một service nào restart. Không một container nào bị ảnh hưởng.**

---

## PHẦN V: ĐỐI CHIẾU VỚI CÁC CASE CÙNG HỆ THỐNG

| Case | Root Cause | Silent Accumulation | Fix |
|---|---|---|---|
| **20260414 — Clock Skew JWT** | NTP drift 1 giây tích lũy 295 ngày | 295 ngày, từng từng ms | Sync NTP |
| **20260330 — EXISTS kills LEFT JOIN** | SQL pattern, wrong codebase | 2 ngày debug sai hướng | Fix SQL |
| **20260320 — Thumbor Surgery** | Double-call PHP + 1 process GIL | Ảnh slow từ đầu | Migrate container |
| **20260508 — Ghost Connections** | SSH orphan + Go SIGPIPE + goroutine scheduler | 24 ngày, 9 zombie | Kill PIDs |

**Điểm tương đồng với Clock Skew case:** Cả hai đều là *accumulation bugs* — không có trigger event cụ thể, không có spike đột ngột, chỉ có sự tích lũy im lặng cho đến khi vượt ngưỡng.

**Điểm khác biệt:** Clock Skew có một cơ chế rõ ràng và linear. Ghost Connections có **emergent behavior** — không có cơ chế đơn lẻ nào "sai", chỉ có sự giao thoa của 5 cơ chế đúng.

---

## PHẦN VI: BÀI HỌC KỸ THUẬT

### 6.1 Đọc `%sys` trước khi đọc `%cpu`

`%sys > %usr` = CPU đang phục vụ kernel, không phải đang tính toán. Khi thấy pattern này:
- Không phải CPU-bound workload
- Nghi ngờ: syscall storm, scheduler overhead, lock contention, I/O wait bị mask
- Tool: `pidstat -u` (phân biệt usr/sys), `strace -cp <pid>` (đếm syscall types)

### 6.2 `ps aux %CPU` là con số vô nghĩa với long-running process

```bash
# ❌ Misleading với process chạy lâu:
ps aux | grep dockerd  → 64.2%

# ✅ Real-time measurement:
pidstat -u -p 1314 1 5  → 899%
```

### 6.3 `/proc/<pid>/wchan` — X-quang của process đang block

```bash
cat /proc/<pid>/wchan
```

| Giá trị | Nghĩa |
|---|---|
| `futex_wait_queue_me` | Block trên Go channel / mutex |
| `do_sys_poll` / `ep_poll` | Block trên epoll (I/O wait bình thường) |
| `pipe_wait` | Block trên pipe read/write |
| `0` | Process đang running (không block) |

`futex_wait_queue_me` với một `docker logs` process không có task gì đang làm = **zombie goroutine** với 99% xác suất.

### 6.4 Non-PTY SSH + Long-Running Command = Tiềm năng zombie

```
Có PTY (ssh -t, interactive):  process chết khi SSH đóng
Không PTY (exec_command):       process sống như orphan
```

**Quy tắc:** Mọi command có thể chạy lâu hơn SSH connection đều phải có `timeout N` prefix khi chạy qua non-PTY SSH.

```bash
# ❌ Zombie risk:
python tools/ssh_multi.py worker "docker logs service-api-1 --tail 500"

# ✅ Safe:
python tools/ssh_multi.py worker "timeout 30 docker logs service-api-1 --tail 200"
```

### 6.5 Emergent Behavior — Khi Không Có Gì Sai Nhưng Tất Cả Đều Hỏng

Đây là loại bug khó nhất vì không có "kẻ phạm tội":
- Hệ điều hành hoạt động đúng
- Go runtime hoạt động đúng
- dockerd hoạt động đúng
- SSH hoạt động đúng
- `ssh_multi.py` hoạt động đúng cho use case thiết kế của nó

**Khi tìm root cause của emergent behavior**, đừng hỏi "cái gì sai?" — hỏi "cái giao thoa nào giữa những thứ đúng tạo ra hành vi ngoài dự kiến?"

---

## PHẦN VII: PHÒNG NGỪA

### Quy tắc mới (đã bổ sung vào quy chuẩn vận hành)

1. **Luôn dùng `timeout N docker logs`** khi chạy qua `ssh_multi.py`
2. **Kiểm tra zombie định kỳ** nếu CPU server cao không rõ nguyên nhân:
   ```bash
   ps aux | grep "docker logs" | grep -v grep
   ss -xp | grep docker.sock | grep -oP 'pid=\K[0-9]+' | sort -u | wc -l
   ```
3. **Triệu chứng để nhận diện:** `dockerd CPU cao` + `%sys > %usr` + `nhiều docker logs processes` = zombie accumulation

### Khả năng tái phát

**Tái phát từ cùng nguyên nhân:** Xác suất cao nếu không thêm `timeout`. `ssh_multi.py` không thay đổi behavior → mọi `docker logs` không có timeout đều có nguy cơ.

**Tái phát từ nguyên nhân tương tự:** Bất kỳ long-running command nào chạy qua `ssh_multi.py` có thể orphan. `docker logs --follow` là nguy hiểm nhất. `tail -f` cũng tương tự.

---

## KẾT LUẬN

Một VPS 16-core, 31GB RAM bị tê liệt bởi 9 process zombie chiếm tổng cộng ~10MB RAM và 0% computational work. 900% CPU đến từ Go scheduler cố preempt 27 goroutines không bao giờ có việc để làm.

Fix: `kill` 14 PIDs. 5 giây. CPU 899% → 0.2%.

Bài học không phải là "kill zombie processes". Bài học là:

1. **Đọc `%sys/%usr` ratio trước** — nó nói cho bạn biết *loại* vấn đề trước khi bạn biết *nguồn gốc* vấn đề
2. **Thu thập forensic (`wchan`, `fd`) trước khi action** — kill mù là anti-pattern, dù context có vẻ rõ ràng
3. **Non-PTY SSH + long-running command = zombie risk** — biết điều này một lần, dùng `timeout` suốt đời
4. **Khi không có bug rõ ràng, tìm emergent behavior** — giao thoa của những thứ đúng thường khó debug hơn bug rõ ràng

> *"Khó nhất không phải là tìm bug trong code sai. Khó nhất là chứng minh rằng code đúng có thể giết server."*

---

*Điều tra và fix bởi DevOps team — 08/05/2026*  
*Tools: Paramiko SSH scripts (tools/archive/investigate_worker_cpu*.py), pidstat, ss, /proc filesystem*  
*Servers verified clean sau fix: sandbox_dotnet, cluster1_dotnet, cluster2_dotnet, app_service*
