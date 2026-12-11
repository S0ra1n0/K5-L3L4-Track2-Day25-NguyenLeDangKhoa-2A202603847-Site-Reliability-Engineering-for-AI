# Báo cáo Day 25: SRE cho dịch vụ LLM

Họ tên: Nguyễn Lê Đăng Khoa · MSSV: 2A202603847 · Máy đo (CPU, số lõi, OS, Python): i7-11800H, 8 nhân / 16 luồng, Windows 11, Python 3.11.9.

Mọi số liệu dẫn kèm đường dẫn tệp trong `results/`.

## Phần A: SLI, SLO và baseline

**A1.** SLI đã chọn và lý do tách TTFT/TPOT:

- __SLI latency:__ tỉ lệ request thành công có TTFT ≤ 800 ms là 100% (137 / 137 tổng số request), TTFT lớn nhất cũng chỉ đạt 312.0 ms. p95 = 172.0 ms (`results/baseline.json`, `results/baseline.requests.jsonl`)
- __SLI availability:__ số request 200 là 137 / 137 tổng số request, `success rate = 1.0` (`results/baseline.json`, `results/baseline.requests.jsonl`)

Vì sao tách TTFT và TPOT:

`{"correlation_id": "000100-fcb87ed2", "tenant": "shop", "status": 200, "reason": null, "model": "main-large", "fallback": false, "attempts": 1, "ttft_ms": 156.0, "tpot_ms": 8.58, "total_ms": 422.0, "input_tokens": 72, "output_tokens": 32}` (`results/baseline.requests.jsonl`)

Với streaming, người dùng cảm nhận độ trễ đến token đầu (TTFT); tốc độ sinh (TPOT) quyết định tổng thời gian. Hai số tối ưu theo hai hướng khác nhau, TPOT chỉ đổi khi đổi model (fallback), còn hàng đợi chỉ làm tăng TTFT, nên mỗi cái sửa ở một chỗ khác nhau -> tách SLI. (`vlab/provider.py`)

**A2.** p95 TTFT tự tính và so với `results/baseline.json`:

```python
import json, statistics
rs = [json.loads(l) for l in open("results/baseline.requests.jsonl", encoding="utf-8")]
ok = sorted(r["ttft_ms"] for r in rs if r["status"] == 200)
print(len(ok), ok[int(0.95 * len(ok))])
print(round(statistics.quantiles(ok, n=100)[94], 1))
```

| Cách tính | n (request 200) | p95 TTFT (ms) |
|---|---:|---:|
| Tự tính, nearest-rank `sorted[int(0.95·n)]` | 137 | 172.0 |
| Tự tính, có nội suy (tuỳ chọn, ví dụ `statistics.quantiles`) | 137 | 173.6 |
| `results/baseline.json` → `ttft_ms.p95` | 137 | 172.0 |

Kết luận khớp/lệch và vì sao: Chỉ số nearest-rank là int(0.95 × 137) = 130. Harness chỉ tính request status 200 và lấy nearest-rank không nội suy, nên số tự tính khớp đúng 172.0. Bản nội suy lấy giá trị giữa hai phần tử kề nhau, nên ra 173.6.

**A3.** Error budget 30 ngày (phút, số request lỗi ở 300 req/phút):

| Đại lượng | Phép tính | Kết quả |
|---|---|---:|
| Error budget (phút) | (1 − 0,99) × 30 × 24 × 60 | 432 |
| Tổng request trong 30 ngày ở 300 req/phút | 300 × 43 200 | 12 960 000 |
| Error budget (request lỗi) | 0.01 × 12 960 000 | 129 600 |

Nguồn: `submission/slo.json` (`availability`, `window_days`). Ý nghĩa: Lưu lượng đều thì 432 phút đúng bằng 129.600 request. Lưu lượng không đều thì hai con số tách nhau. Ban ngày 300 req/phút, ban đêm 80 req/phút (lab.py), nên một phút lỗi ban ngày tốn nhiều budget hơn một phút lỗi ban đêm.

## Phần B: Resilience dưới chaos

**B1.** Bảng trước/sau theo từng hook:

| Thay đổi | errors: success / p95 / amp | outage: success / p95 / amp | ratelimit: success / p95 / amp |
|---|---|---|---|
| starter (`results/before/chaos.json`) | _(điền)_ | _(điền)_ | _(điền)_ |
| _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ |

**B2.** Status được retry và lý do:

- 429: Không
- 500 / 502 / 503 / 504: Có
- Timeout / Connection error: Có
- 400: Không
- 401 / 403: Không

**B3.** Đánh đổi `retry-after` với TTFT ở `ratelimit`: _(điền)_

## Phần C: Công bằng giữa tenant và load shedding

**C1.** Cách chọn `tenant_rate_per_s`, `tenant_burst`: _(điền)_

**C2.** 503 sớm so với xếp hàng, số `shop`/`noisy` trước và sau: _(điền)_

**C3.** Token bucket khi có nhiều replica và bản production: _(điền)_

## Phần D: Capacity, đầu gối, Little's law

**D1.** Đầu gối trước và sau, goodput theo offered: _(điền)_

**D2.** Kiểm Little's law: _(điền)_

**D3.** Số replica cho 60 req/s và giả định: _(điền)_

## Phần E: Cảnh báo, runbook, postmortem

**E1.** Ngưỡng và % budget mỗi rule (`submission/alerts.json`):

| Rule | Severity | Cửa sổ dài (phút) | Cửa sổ ngắn (phút) | burn_rate | % budget tiêu trong cửa sổ dài | Nhắm sự cố nào |
|---|---|---:|---:|---:|---:|---|
| page-fast | page | 60 | 5 | 14.4 | 14,4 × 60 / 43 200 = 2% | `fast_burn` (25% lỗi, burn ≈ 25) |
| page-slow | page | 360 | 30 | 6 | 6 × 360 / 43 200 = 5% | `slow_burn` (8% lỗi, burn ≈ 8) |
| ticket-chronic | ticket | 4320 | 360 | 1 | 1 × 4320 / 43 200 = 10% | `chronic` (2% lỗi, burn ≈ 2) |

Kết quả phát lại 30 ngày (`results/alerts.json`):

| Sự cố | expected | budget_consumed | page_delay_min | ticket_delay_min |
|---|---|---:|---:|---:|
| fast_burn | page | 0.0466 | 34 | null |
| slow_burn | page | 0.024 | 273 | null |
| chronic | ticket | 0.1913 | null | 2200 |
| blip | none | 0.0029 | null | null |

`summary.noise_pages` = 0. Bản starter (`results/before/alerts.json`, mọi rule 5/5 phút burn 1) bắt được hết nhưng page cả `blip` lẫn `chronic` và có `noise_pages = 5`.

Giải thích: ngưỡng là các mức của SRE Workbook: page khi đang tiêu 2% budget/giờ hoặc 5%/6 giờ (với tốc độ đó budget 30 ngày cạn trong ~2 ngày hoặc ~5 ngày, đáng đánh thức người), ticket khi tiêu 10%/3 ngày (cạn đúng hạn 30 ngày, cần sửa trong giờ hành chính chứ không cần dậy giữa đêm). Cửa sổ dài chống nhiễu: spike 1 phút 5% (burn 5) hay `blip` 3 phút 30% chỉ đẩy burn 60 phút lên ≈ 30 × 3 / 60 + 0,1 ≈ 1,6 < 14,4, nên không page. Cửa sổ ngắn (≈ 1/12 cửa sổ dài) bắt buộc lỗi vẫn đang diễn ra, giúp cảnh báo tắt nhanh khi sự cố đã hết và không bắn lại vì "dư âm" trong cửa sổ dài. `chronic` có burn ≈ 2 nên không chạm 6 hay 14,4 → không page, chỉ ticket. Đánh đổi: độ trễ phát hiện (34 phút cho `fast_burn`, 273 phút cho `slow_burn`) là cái giá của việc không page nhầm; hạ ngưỡng `page-slow` sẽ page sớm hơn nhưng tăng rủi ro page `chronic`.

**E2.** Runbook cảnh báo `page-fast`:

- **Cảnh báo:** `page-fast` — burn rate lỗi > 14,4 ở cả cửa sổ 60 phút và 5 phút, tức đang tiêu ≥ 2% error budget 30 ngày mỗi giờ.
- **Triệu chứng:** tỉ lệ request không phải 200 tăng mạnh (≥ ~14% nếu SLO 99%); khách CSKH thấy lỗi hoặc chờ lâu; có thể kèm TTFT p95 > 800 ms.
- **Xem gì đầu tiên** (log JSON `results/*.requests.jsonl`, span `*.spans.jsonl`):
  1. Phân bố `status` và `reason` 15 phút gần nhất: `provider_503` / `provider_504` (provider lỗi), `breaker_open` (breaker đang mở), `shed` (quá tải gateway), `tenant_rate_limit` (bucket chặn), `provider_429` (hết quota ITPM).
  2. Nhóm theo `tenant` (span `app.tenant`): lỗi dồn vào một tenant hay mọi tenant? Tenant nào tăng lưu lượng đột biến?
  3. Nhóm theo `model` / `gen_ai.response.model` và `fallback`: model chính có còn trả 200 không, `fallback_share` bao nhiêu.
  4. `attempts` / `app.attempts` trung bình và tỉ lệ provider calls / request (amplification) để biết retry có đang khuếch đại tải không; `ttft_ms` p95 và `input_tokens` để biết có request lớn bất thường.
- **Giảm thiểu, theo thứ tự:**
  1. Nếu lỗi là `provider_5xx`/timeout trên `main-large`: xác nhận fallback đang bật (`CONFIG["fallback_model"] = "fallback-small"`) và breaker đã mở; nếu chưa, bật fallback / hạ `breaker_failure_threshold` để chuyển sang model nhỏ ngay. Báo cho product rằng chất lượng đang degrade.
  2. Nếu một tenant gây tải (`tenant` chiếm phần lớn request, `shed` hoặc `provider_429` tăng): siết `tenant_rate_per_s`/`tenant_burst` cho tenant đó hoặc tạm chặn tenant batch; giảm `max_tokens` cho tenant không ưu tiên.
  3. Nếu amplification > 1,6: giảm `max_attempts` về 1 để retry không đè thêm lên provider đang yếu.
  4. Nếu có deploy/thay đổi cấu hình gateway trong 1 giờ qua: rollback.
  5. Nếu do quota (`provider_429` trên mọi tenant): xin nâng ITPM, chia key, ngừng retry 429.
- **Escalate khi:** sau 15 phút giảm thiểu mà burn cửa sổ 5 phút vẫn > 14,4; fallback cũng lỗi (cả hai model trả 5xx); đã tiêu > 5% budget trong sự cố; hoặc nguyên nhân là provider bên ngoài → gọi incident commander và mở ticket với vendor.
- **Đóng cảnh báo khi:** burn cửa sổ 5 phút < 1 và cửa sổ 60 phút xuống dưới 14,4 liên tục ≥ 30 phút, `fallback_share` về ~0 (đã quay lại model chính), TTFT p95 < 800 ms. Ghi lại budget đã tiêu; nếu > 2% thì viết postmortem.

**E3.** Postmortem sự cố `fast_burn` (≤ 1 trang):

- **Tóm tắt:** Ngày 5 của chu kỳ 30 ngày, từ 10:00 đến 11:00, 25% request tới agent CSKH trả lỗi. Cảnh báo `page-fast` page on-call sau 34 phút. Sự cố tự hết sau 60 phút; không mất dữ liệu.
- **Tác động:** khoảng 1/4 khách hỏi agent CSKH trong một giờ cao điểm buổi sáng nhận lỗi; `budget_consumed = 0.0466` (`results/alerts.json`), tức 4,66% error budget 30 ngày, tương đương 0,0466 × 432 ≈ 20 phút trong 432 phút budget (A3). Tức là trong 1 giờ tiêu gấp 2,3 lần mức 2%/giờ mà rule `page-fast` coi là đáng đánh thức người.
- **Timeline:**

| Thời điểm | Sự kiện |
|---|---|
| Ngày 5, 10:00 (phút 7800) | Tỉ lệ lỗi nhảy từ 0,1% lên 25% (burn ≈ 25) |
| Ngày 5, 10:05 | Burn cửa sổ 5 phút đã > 14,4 nhưng cửa sổ 60 phút chưa: chưa page (đúng thiết kế chống nhiễu) |
| Ngày 5, 10:34 (`page_delay_min = 34`) | `page-fast` bắn, on-call nhận page |
| Ngày 5, 10:34–11:00 | On-call theo runbook E2: xem `reason`/`model`, xác nhận fallback và breaker (giả định) |
| Ngày 5, 11:00 | Tỉ lệ lỗi về mức nền; cảnh báo tắt khi cửa sổ 5 phút hết vượt ngưỡng |

- **Nguyên nhân gốc (giả định):** provider `main-large` trả 503 cho ~25% request do quá tải phía vendor, và gateway ở thời điểm đó chưa có fallback (giống `results/before/chaos.json`, `errors.success_rate = 0.7681`), nên lỗi tạm thời của provider đi thẳng tới người dùng.
- **Điều làm tốt:** cảnh báo nhiều cửa sổ page đúng sự cố này và không page cho `blip` hay 6 spike nhiễu (`noise_pages = 0`); log JSON có `reason`, `model`, `attempts`, `tenant` nên xác định nguồn lỗi nhanh.
- **Điều cần cải thiện:** 34 phút phát hiện là chậm với sự cố 60 phút: hơn một nửa thời gian sự cố trôi qua trước khi có người biết. Gateway không tự giảm thiểu được (không retry, không fallback). Chưa có dashboard theo `reason`/`model` để on-call nhìn ngay.
- **Action items:**

| Việc | Chủ sở hữu | Hạn |
|---|---|---|
| Triển khai retry 5xx có jitter + breaker + fallback `fallback-small` | SRE gateway (Khoa) | 1 tuần |
| Thêm rule page 5 phút/1 phút burn ≥ 14,4 cho lỗi rất lớn hoặc dashboard burn rate theo `reason`/`model` để rút thời gian phát hiện | SRE on-call lead | 2 tuần |
| Làm việc với vendor về SLA và cảnh báo sự cố phía provider; thêm probe tổng hợp gọi trực tiếp provider | Platform owner | 1 tháng |

## Ghi chú dùng AI

- __AI:__ Setup, chạy lệnh đo, sửa bug, format các file và hướng dẫn Human
- __Human:__ Đọc hiểu, điền dự đoán trước khi cho AI chạy lệnh đo, điền các report, double check AI's work, commit 
