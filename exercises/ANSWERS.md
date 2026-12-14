# Bài làm Ngày 27 · FinOps

Họ tên: Lê Thanh Hà
Mã sinh viên: 2A202603901

> Trả lời ngắn gọn, dẫn số liệu bạn chạy được. Câu hỏi đầy đủ nằm trong README của từng bài.

## Bài 1 · Unit economics

1. So sánh cấu hình B (Haiku) với A (Sonnet):
   - **Per call**: B = `$0.0005/call`, A = `$0.0100/call` → B rẻ hơn A **20 lần** per call.
   - **Per resolved ticket**: B = `$0.6486/resolved ticket` (`$45.40 / 70`), A = `$0.1652/resolved ticket` (`$15.20 / 92`) → B đắt hơn A **3.93 lần** (`0.6486 / 0.1652 ≈ 3.9256`).
   - **Term chiếm phần lớn cost của B**: **chi phí human escalation** — chiếm `$45.00 / $45.40 = 99.12%` tổng chi phí (30 ticket không giải quyết được × `$1.50`), trong khi tiền model chỉ `$0.20` (`0.44%`) và tiền tool `$0.20` (`0.44%`).
2. Gọi `h` là `human_cost_usd` mỗi ticket phải escalate. Trên 100 ticket:
   - A (Sonnet): `CPR_A = (100 × (3 × 0.01 + 0.002) + 8h) / 92 = (3.20 + 8h) / 92`
   - B (Haiku): `CPR_B = (100 × (4 × 0.0005 + 0.002) + 30h) / 70 = (0.40 + 30h) / 70`
   - Giải `CPR_A = CPR_B` ⇒ `70 × (3.20 + 8h) = 92 × (0.40 + 30h)` ⇒ `2200h = 187.2` ⇒ **`h ≈ $0.0851/ticket`** (chính xác `$0.085091`, khi đó cả hai đều có cost per resolved ticket là `$0.0422`). Vì chi phí xử lý của nhân viên thật trong thực tế cao hơn rất nhiều mức `~$0.085/ticket`, nên miễn escalation còn đáng kể thì A luôn rẻ hơn B tính theo ticket giải quyết được.
3. Đo theo "requests served" hay "per token" chỉ nhìn vào **đầu vào (input/activity)** mà bỏ qua **kết quả kinh doanh (outcome)** và **chi phí ẩn ngoài model**:
   - Một model rẻ hơn 20 lần per call như Haiku có thể cần nhiều vòng retry hơn (4 call thay vì 3 call), nhưng quan trọng hơn là tỷ lệ giải quyết thấp hơn (70% so với 92%), đẩy 30% ticket sang người xử lý và làm cost per resolved ticket tăng gần 4 lần (`$0.6486` vs `$0.1652`).
   - Nếu đội vận hành chỉ tối ưu `$/token` hoặc `$/request`, họ sẽ chọn cấu hình B và tưởng mình tiết kiệm 95% chi phí LLM, trong khi tổng chi phí vận hành thực tế (tính cả nhân sự và tool) lại tăng gần gấp 3 lần (`$45.40` vs `$15.20`) và sản lượng ticket giải quyết xong lại giảm.

## Bài 2 · Visibility & attribution

1. Theo bảng showback môi trường `prod` (tổng `$0.3237`, chính xác `$0.32375`):
   - Tenant ghi nhận tốn nhất hiện tại là **`acme` với `$0.1320` (`40.8%`)**, đứng thứ hai là **`lawfirm` với `$0.1160` (`35.8%`)**, thứ ba là `startup_x` với `$0.0487` (`15.1%`). Ngoài ra tỉ lệ spend prod thiếu tag bắt buộc (`user_id`, `feature`, `model`) là **`5.8%`** (`$0.01875 / $0.32375`, từ `req-007` và `req-008`).
   - **Ảnh hưởng của `(untagged)`**: Nhóm `(untagged)` theo tenant chiếm **`$0.0270` (`8.3%`**, từ `req-012`) — **lớn hơn khoảng cách `$0.0160`** giữa `acme` (`$0.1320`) và `lawfirm` (`$0.1160`). Nếu khoản `$0.0270` này thực chất thuộc về `lawfirm`, tổng của `lawfirm` sẽ lên `$0.1430` (`44.2%`) và **đảo ngược thứ hạng tenant tốn nhất**. Đồng thời ở bảng feature, `(untagged)` chiếm `$0.0180` (`5.6%`), làm méo bức tranh tính năng nào đang đốt tiền của `startup_x`.
2. **Luật ở gateway để đưa `untagged_share` về `0%` mà không chặn nhầm request hợp lệ**:
   - **Auto-enrichment từ xác thực + route trước khi validate**: Gateway (như LiteLLM) không phụ thuộc hoàn toàn vào client tự gửi `request_tags`, mà tự suy ra `user_id` (hoặc `service_account` cho batch/cron/anonymous bot như `req-007`) và `tenant` từ JWT / Virtual API Key đã xác thực, đồng thời gắn mặc định `feature` theo API key riêng của từng service hoặc endpoint route (tránh lỗi quên truyền `feature` như `req-008`).
   - **Enforce hard-check sau bước enrich (kèm rollout 2 pha)**: Chỉ từ chối `HTTP 400` khi sau khi đã fallback từ auth token / key metadata mà vẫn thiếu 1 trong 3 trường `user_id`, `feature`, `model`; trước khi bật hard-block trên prod, chạy pha **shadow/warn** vài ngày để cảnh báo và vá các caller còn gửi thiếu tag mà không làm đứt lưu lượng thật.
3. **Chọn bắt đầu bằng `showback`** thay vì `chargeback`:
   - Dữ liệu phân bổ hiện chưa sạch (`8.3%` spend prod chưa rõ tenant, `5.8%` thiếu tag bắt buộc, `req-010` phải fallback qua `team_id`). Nếu thu tiền/trừ ngân sách ngay (chargeback), các đội/tenant sẽ tranh cãi về độ chính xác của hoá đơn và phần chi phí vô chủ `(untagged)`.
   - **Rủi ro của showback**: **Thiếu động lực hành động ("tragedy of the commons")** — vì chỉ nhìn báo cáo mà chưa bị trừ vào ngân sách thật hay giới hạn quota, các đội sản phẩm/tenant có thể phớt lờ con số (ví dụ tiếp tục gọi `claude-opus-5-5` hoặc `summary` tốn kém) mà không chủ động tối ưu chi phí.

## Bài 3 · Routing & cascade theo Pareto

1. Với eval gate `resolution_rate >= 90%` (khi `human_cost_usd = 0.0`):
   - **Ngưỡng được chọn**: **`threshold = 0.6`** (đạt `resolution_rate = 90.5%`, `escalation_rate = 17.4%`, `cost_per_resolved = $0.00199/resolved`, tổng cost `$1.8048`).
   - So với baseline gọi thẳng `100% Sonnet` (`resolution_rate = 98.3%`, `cost_per_resolved = $0.00819/resolved`, tổng cost `$8.0470`), ngưỡng `0.6` **tiết kiệm `75.6%` cost per resolved ticket** (`1 - 0.001994 / 0.008186 = 75.64%`; tính theo tổng cost LLM thì tiết kiệm `77.6%`, từ `$8.0470` xuống `$1.8048`).
2. Khi chạy lại với **`human_cost_usd = 1.5`**:
   - **Thay đổi**: Ngưỡng tối ưu trong bảng quét nhảy vọt từ **`0.6` lên `1.0`** (`escalation_rate = 100.0%`, `resolution_rate = 98.3%`, `cost_per_resolved = $0.03454/resolved`), và mọi điểm `0.0 .. 0.9` đều bị `1.0` dominate hoàn toàn (ví dụ tại `0.6`, `cost_per_resolved` vọt lên `$0.15945/resolved`, tổng `$144.30`; tại `0.9` là `$0.03681/resolved`). Thậm chí `th = 1.0` (`$0.03454`) vẫn đắt hơn gọi thẳng `100% Sonnet` không qua cascade (`large_only = $0.03413/resolved`, tổng `$33.5470`).
   - **Vì sao**: Một lần gọi Sonnet chỉ tốn trung bình `~$0.008`, trong khi mỗi ticket trả lời sai phải chuyển người tốn `$1.50` — đắt gấp ~`186 lần` tiền gọi Sonnet. Ở `th = 0.6`, tiết kiệm được `$6.24` tiền model nhưng làm tăng thêm `78` ticket sai (`95` sai so với `17` sai của Sonnet) × `$1.50 = +$117.00` tiền nhân sự. Khi phạt sai số quá đắt so với giá model lớn, chiến lược kinh tế nhất là đẩy hết lên model mạnh nhất để tối đa hoá resolution rate.
3. **Ngưỡng cascade đắt hơn gọi thẳng Sonnet**:
   - Trên lưới quét bước `0.1`, tại **`threshold = 1.0`** cascade tốn **`$0.00860/resolved`** (tổng `$8.4493`), đắt hơn gọi thẳng Sonnet **`$0.00819/resolved`** (tổng `$8.0470`) đúng **5%** (nếu quét mịn bước `0.01`, điểm vượt bắt đầu từ `threshold = 0.98` với `escalation_rate = 96.0%`, `$0.00827/resolved`).
   - **Giải thích bằng cơ chế "trả cả hai lần call"**: Giá Haiku bằng `1/20` (`5%`) giá Sonnet. Mọi ticket đi vào cascade đều phải trả trước phí Haiku (`$0.4023` cho 1.000 ticket). Nếu tỉ lệ escalate là `e`, tổng tiền model xấp xỉ `(0.05 + e) × Cost(Sonnet)`. Khi `e > 95%` (như ở `th = 1.0`, `e = 100%` → trả `100%` Haiku + `100%` Sonnet = `105%` Sonnet), khoản tiết kiệm từ vài % ticket Haiku tự xử không bù nổi "thuế thử Haiku" 5% đánh lên toàn bộ các ticket đằng nào cũng phải gọi lại Sonnet.
4. **Những điều cần kiểm thêm trước khi đưa ngưỡng `0.6` lên production**:
   - **Độ hiệu chuẩn (calibration) của `confidence` trên dữ liệu thật**: LLM thật rất hay *tự tin sai* (overconfident) ở câu hỏi khó/lạ chứ không phân bố đẹp như tập giả lập; cần đo calibration curve / false-confident rate trên log thật hoặc dùng classifier/router độc lập.
   - **Độ trễ đuôi (p95/p99 latency & TTFT)**: `17.4%` ticket bị escalate phải chờ chạy tuần tự **2 lần gọi LLM** (Haiku chạy xong mới gọi Sonnet), dễ làm vỡ SLO về p95 latency/TTFT (liên hệ trực tiếp với gate ở Bài 7).
   - **Chi phí thực tế đầy đủ & phân phối lưu lượng thật**: Đưa `human_cost_usd` thật, tool cost, multi-turn retry và hiệu ứng prompt caching vào bài toán (như Câu 2 cho thấy, thêm chi phí người làm đổi hẳn ngưỡng tối ưu), đồng thời kiểm tra tỷ lệ khó/dễ theo từng tenant/feature và chạy shadow/canary để theo dõi drift.

## Bài 4 · Prompt caching

1. **Hit rate hoà vốn trên Sonnet 5.5** (`read_mult = 0.05`):
   - **TTL 5 phút** (`write_mult = 1.25`): `h = (1.25 - 1) / (1.25 - 0.05) = 0.25 / 1.20 = 20.83%` (**`20.8%`**; với Haiku là `21.7%`).
   - **TTL 1 giờ** (`write_mult = 2.00`): `h = (2.00 - 1) / (2.00 - 0.05) = 1.00 / 1.95 = 51.28%` (**`51.3%`**; với Haiku là `52.6%`).
   - **Khi nào nên trả thêm cho TTL 1 giờ**: Khi khoảng cách giữa các request dùng chung prefix **lớn hơn 5 phút nhưng nhỏ hơn 1 giờ** (ví dụ khách chat CSKH phản hồi ngắt quãng 10–30 phút/lượt, agent chạy workflow dài có bước chờ người duyệt, hoặc từng tenant có traffic thưa vài request/giờ). Khi đó TTL 5 phút bị hết hạn liên tục (`hit_rate ≈ 0%`, lỗ phí ghi `1.25×`), trong khi bật TTL 1 giờ giữ sống được KV cache để đẩy `hit_rate` vượt mốc hoà vốn **`51.3%`** (và thắng luôn chi phí của TTL 5 phút).
2. **Vì sao layout "order ID lên đầu" làm hit rate gần về `0` mà vẫn trả write premium**:
   - Prefix cache chỉ khớp chuỗi token **giống hệt nhau tính từ đầu prompt**. Khi đặt `order` (20 token biến thiên theo từng mã đơn) lên đầu trước `system + policy + tools` (8.000 token cố định), ngay token đầu đã khác nhau (`shared_prefix_tokens = 0` giữa hai đơn `A1` và `B2`). Trong mô phỏng 10 lượt, layout chuẩn đạt **`9 hit / 1 miss` (`90%`)**, còn "order ID lên đầu" tụt xuống **`2 hit / 8 miss` (`20%`)**, và trên production với hàng vạn mã đơn không lặp lại thì hit rate tiệm cận **`0%`**.
   - Tuy không đọc trúng cache, request vẫn gắn `cache_control` breakpoint ở cuối khối prefix (`8.020` token), nên mỗi mã đơn mới đều bắt provider **ghi mới (cache write)** toàn bộ `8.020` token vào bộ nhớ cache và thu **write premium `1.25×` (5m) hoặc `2.0×` (1h)** — làm chi phí thực tế còn **đắt hơn cả không bật cache** (ngay ở `20%` hit trong mô phỏng đã dưới ngưỡng hoà vốn `20.8%`).
3. **Tỷ trọng output sau khi cache & đòn bẩy tiếp theo**:
   - Với request mẫu Sonnet (`8.000` prefix + `200` suffix + `500` output, hit `80%`), tổng cost giảm từ `$0.02140/req` (`$64,200/tháng`) xuống **`$0.01004/req` (`$30,120/tháng`)**. Trong `$0.01004` đó, phần **output (`500` tok × `$10/MTok` = `$0.00500`) chiếm `49.8%` (~`50%` tổng cost request)** — tăng hơn gấp đôi tỷ trọng so với lúc chưa cache (`23.4%`), còn prefix chỉ còn `$0.00464` (`46.2%`) và suffix `$0.00040` (`4.0%`).
   - **Đòn bẩy tiếp theo**: Tập trung giảm chi phí chiều **output & model tier**: (a) **Routing / cascade** sang model nhỏ như Haiku (`$0.50/MTok` output, rẻ hơn 20 lần) cho ticket dễ; (b) **Rút gọn output & reasoning budget** (prompt yêu cầu trả lời súc tích, schema JSON gọn, giới hạn `max_tokens` và tắt/giới hạn thinking tokens khi không cần); (c) **Response/semantic cache có guard** (Bài 5) cho câu hỏi lặp lại để khỏi sinh output, hoặc **Batch API** (`-50%`) cho tác vụ không cần phản hồi tức thời.
4. (tuỳ chọn) Bỏ qua (bài tập chạy offline không cài `llama.cpp` server).

## Bài 5 · Semantic-cache trap

1. **Ở ngưỡng `0.85` (ngưỡng mặc định của `semantic_cache.py`, chưa có guard)**:
   - Có tổng cộng **`8 hits`**, trong đó **`7 false hits`** và chỉ **`1 true hit`** → **`false-hit rate = 87.5%` (in bảng: `88%`)**. Khi bật `entity_guard`, ở cùng ngưỡng `0.85` số `false hits` giảm về **`0`** (`1 hit, 0 false`).
   - **Hậu quả cho khách hàng**: (a) **Rò rỉ dữ liệu cá nhân (PII / cross-customer leak)** — khách hỏi đơn `#48291` (`sim = 0.892`) hoặc SĐT `0903123465` (`sim = 0.909`) lại nhận thông tin đơn hàng/lịch sử mua của người khác (`#48213`, `0903123456`); (b) **Trả lời sai nghiệp vụ gây thiệt hại trực tiếp** — báo sai tình trạng hoàn tiền (`#77102` vs `#77120`, `sim = 0.907`) hoặc hiệu lực mã giảm giá (`SALE20` vs `SALE50`, `sim = 0.930`), làm khách khiếu nại, mất uy tín và tốn chi phí nhân sự xử lý sự cố.
2. **Vì sao tăng ngưỡng lên `0.95` không phải lời giải tốt**:
   - Ở `0.95`, số hit rớt về **`0 hits`** (`0 true hits`, `hit_rate = 0%`): ngay cả cặp paraphrase sát nhau nhất (`"Shop có giao hàng vào chủ nhật không?"` vs `"Shop có giao hàng chủ nhật không?"`, `sim = 0.924`) cũng bị trượt, còn các paraphrase tự nhiên khác chỉ đạt `0.509–0.832` — cache coi như bị vô hiệu hoá hoàn toàn, không tiết kiệm được đồng nào.
   - Quan trọng hơn là hiện tượng **đảo thứ tự điểm tương đồng**: cặp near-miss khác đáp án (`SALE50` vs `SALE20`, `0.930`; `#30015` vs `#30051`, `0.915`) có điểm cosine **cao hơn** hầu hết các cặp paraphrase cùng đáp án (`0.509–0.924`). Với những câu dài chỉ khác 1 chữ số mã đơn, similarity có thể vượt cả `0.97`, nên **không có một ngưỡng cosine đơn lẻ nào** tách được hai nhóm nếu thiếu chốt chặn theo entity/metadata.
3. **Các loại khác biệt mà `entity_guard` (chỉ bắt từ có chữ số) sẽ bỏ sót**:
   - **Phủ định / đảo nghĩa (`có` vs `không`, `đã` vs `chưa`)**: ví dụ `"Đơn chưa giao có huỷ được không?"` vs `"Đơn đã giao có huỷ được không?"` (đều trả về `frozenset()`).
   - **Số đếm, ngày tháng, thời gian viết bằng chữ**: `"thứ hai"` vs `"thứ bảy"`, `"hôm nay"` vs `"tuần trước"`, `"một món"` vs `"hai món"`.
   - **Thực thể tên riêng không chứa chữ số (địa danh, sản phẩm, gói dịch vụ, màu/size)**: `"Phí ship đi Hà Nội?"` vs `"Phí ship đi Phú Quốc?"`, `"Gói Free"` vs `"Gói Enterprise"`.
   - **Câu hỏi phụ thuộc ngữ cảnh user hiện tại**: `"Đơn gần nhất của tôi ở đâu?"` từ hai tài khoản khác nhau có văn bản giống hệt 100% và không có chữ số — bắt buộc phải scope khoá cache theo `tenant_id` / `user_id` (hoặc không cache các câu truy vấn trạng thái cá nhân).
4. **Kết quả đo thực tế với `gemini-embedding-001` (`score_pairs(load_pairs(), embed_fn=get_embedding)`)**:
   - **Phân bố điểm similarity dịch chuyển lên cao ở CẢ hai nhóm**:
     - **Paraphrase (cùng đáp án)**: tăng mạnh từ `0.509–0.924` (mean `0.747`) ở trigram lên **`0.9296–0.9955` (mean `0.9634`)** → cả `8/8` cặp paraphrase đều vượt `0.90`.
     - **Near-miss (khác đáp án)**: cũng tăng từ `0.826–0.930` (mean `0.898`) lên **`0.8595–0.9500` (mean `0.9080`)** — cặp `"Hủy đơn #55501 giúp tôi"` vs `"#55510"` tăng vọt từ `0.826` lên `~0.9500` (`< 0.95`), `"Đơn #91234..."` vs `"#91243"` lên `0.9426`.
   - **Bảng quét ngưỡng trên `gemini-embedding-001`**:
     - `0.85` (ngưỡng `semantic_cache.py`): **`16 hits` (`8 true`, `8 false`), `false-hit rate = 50.0%`** → có `entity_guard`: **`8 hits` (`8 true`, `0 false`)**.
     - `0.90`: **`13 hits` (`8 true`, `5 false`), `false-hit rate = 38.5%`** → có `entity_guard`: **`8 hits` (`8 true`, `0 false`)**.
     - `0.95`: **`5 hits` (`5 true`, `0 false`), `false-hit rate = 0.0%`** (mất `3/8` paraphrase ở `0.9296`, `0.9461`, `0.9499`, trong khi cặp `#55501/#55510` mấp mé ngay sát `0.9500`).
   - **Kết luận — nhẹ đi hay nặng thêm?**: **Hai mặt đối lập**:
     - *Nhẹ đi về khả năng phân tách tương đối (`false-hit rate` %)*: nhờ paraphrase được đẩy vọt lên mean `0.9634` cao hơn mean near-miss (`0.9080`), tỉ lệ `false-hit rate` ở ngưỡng `0.85` giảm từ `87.5%` xuống `50.0%` (do bắt đủ `8/8` true hit thay vì `1/8`).
     - *Nhưng **nặng thêm về số ca dính bẫy tuyệt đối ở ngưỡng phổ biến `0.85`***: số cặp near-miss bị lọt lưới **tăng từ `7/8` lên `8/8` (`100%`)** vì toàn bộ near-miss đều `>= 0.8595`! Hai dải điểm vẫn chồng lấn ở vùng `0.9296–0.9500` nên chỉ chỉnh ngưỡng không giải quyết triệt để; ngược lại, khi ghép **`gemini-embedding-001` + `entity_guard` ở ngưỡng `0.85–0.90`**, ta đạt kết quả tối ưu tuyệt đối: **`8/8` paraphrase trúng cache (`100%`) và `0/8` false hit (`0%`)**.

## Bài 6 · Log sampling

1. **Mức giảm volume đo được & lý do thấp hơn mức `"10–100×"` trên slide**:
   - Kết quả chạy trên 5.000 trace (`50,000` log): giữ lại **`8,538` log** → **giảm `5.9×`** (`5.86×`), giữ trọn **`98/98` (`100%`) log `ERROR`**, kéo chi phí ở quy mô `1M log/ngày` (`4 KB/log`) từ **`$2.10/ngày` xuống `$0.36/ngày`** (tiết kiệm `83%`).
   - **Vì sao chỉ `5.9×` thay vì `10–100×`**: Trong `generate_traces()`, tỉ lệ trace bất thường rơi vào `must_keep_trace` rất cao — tới **`567 / 5,000` trace (`11.34%`)** (gồm ~`5%` WARN, ~`2%` ERROR, ~`3%` chậm `>10s`, ~`1%` đắt `>$1`). Riêng nhóm bắt buộc giữ 100% này đã chiếm cứng **`5,670` log (`11.34%` tổng volume)**, đặt trần toán học tối đa cho mức giảm chỉ là `50,000 / 5,670 ≈ 8.8×` dù bỏ sạch trace thường; cộng thêm `4,433` trace thường có tỉ lệ `6 INFO : 4 DEBUG` nên giữ thêm `2,868` log (`6.4%`). Trên production thực tế khi tỉ lệ lỗi/outlier `< 0.5%–1%` và đa số volume là log `DEBUG`/payload nặng (giữ `1%`), tổng giữ chỉ còn `1%–5%` nên mới đạt **`10–100×`**.
2. **Vì sao dùng chung `bucket(trace_id)` cho mọi log của một trace thay vì tung đồng xu riêng từng log**:
   - Một request của AI agent là chuỗi nhân quả ~10 bước nối tiếp (nhận câu hỏi → suy luận → gọi tool → đọc kết quả → trả lời). Nếu tung đồng xu `10%` độc lập cho từng dòng log, mỗi trace chỉ còn sót rải rác ~`1` dòng ngẫu nhiên (mất đầu mất đuôi), **không thể tái dựng hay debug được luồng chạy của agent**.
   - Dùng hàm băm tất định `bucket(trace_id)` đảm bảo **tính toàn vẹn theo phiên (trace-coherent)** xuyên suốt các service: nếu `bucket < 0.01` thì giữ trọn cả 10 bước (`INFO` + `DEBUG`) của cùng phiên đó, nếu `0.01 <= bucket < 0.10` thì giữ trọn cả 6 bước `INFO` của phiên đó.
3. **Vì sao `"chậm hơn 10s"` và `"cost > $1"` cần tail sampling, và head sampling bỏ sót gì**:
   - **Head sampling** quyết định giữ/bỏ ngay lúc request vừa bắt đầu (`t = 0`), khi chưa biết agent sẽ lặp bao nhiêu vòng, tool có treo quá `10s` hay retry/context có phình vượt `$1` hay không.
   - Nếu head-sample ở mức `10%`, hệ thống sẽ **vứt bỏ ngẫu nhiên ~`90%` số trace chậm `>10s` và ~`90%` số trace đội chi phí `>$1`** — đánh mất đúng những ca sự cố hiếm (`3%` chậm, `1%` đắt) cần điều tra nhất. **Tail sampling** đệm log tạm thời tới khi trace kết thúc, biết chắc `latency_s` và `cost_usd` rồi mới xét điều kiện nên giữ được `100%` các outlier này.
4. **Cách chỉnh policy khi đội debug cần xem pattern request bình thường mà không vỡ ngân sách log**:
   - (a) **Trích xuất metrics/histograms từ 100% trace tại collector** trước khi drop log (span-to-metrics: đếm tool call, latency, token theo `feature`/`tenant`/`model` với chi phí cố định rất rẻ);
   - (b) **Tách archive lạnh khỏi hot index**: trong `$2.10/ngày` của Datadog, phần **index (`$1.70/1M`) chiếm tới `81%`** còn ingest chỉ `$0.40` — có thể đẩy log thường ra object storage rẻ (S3/GCS) để khi cần mới rehydrate, chỉ index `1%–5%` trên Datadog;
   - (c) **Dynamic sampling có TTL & rate-limit**: bật tạm thời tỉ lệ cao hơn (ví dụ `50%` trong `15 phút`, kèm trần events/giây) chỉ cho riêng `feature`/`tenant` đang cần điều tra.

## Bài 7 · Cut-validation gate

1. **Ứng viên rẻ nhất và lý do bị loại**:
   - Rẻ nhất là **`100% Haiku 5.5` (`cut_haiku_only.json`)** với `cost_per_resolved = $0.00049` (**giảm `-94%`** so với baseline `$0.00819`, `p95 latency = 1900 ms`, `p95 TTFT = 300 ms`).
   - Bị loại (`exit=1`) vì trượt đồng thời **2 cửa chất lượng**: `eval_below_min` (`0.818 < 0.900`) và `eval_regression` (`0.920 - 0.818 = 0.102 > 0.020`).
   - Trong 4 ứng viên, chỉ duy nhất **`cascade Haiku → Sonnet, ngưỡng 0.6` (`cut_cascade_th06.json`) đạt `PASS` (`exit=0`)**: giảm **`-76%`** cost (`$0.00199` vs `$0.00819`), `eval = 0.905 >= 0.900` (giảm `0.015 <= 0.020`), `p95 latency = 3900 ms <= 4000 ms`, `p95 TTFT = 700 ms <= 800 ms`.
2. **Giải pháp cho `self-hosted, scale-to-zero ban đêm` (`cut_scale_to_zero.json`)**:
   - Hiện trạng: giữ nguyên `eval = 0.920` và giảm `-17%` cost (`$0.00680` vs `$0.00819`), nhưng `FAIL` ở `latency_p95` (`9400 > 4000 ms`) và `ttft_p95` (`8900 > 800 ms`) do 10% request ban đêm dính cold-start nạp model lên GPU (`8900–9300 ms` TTFT).
   - **Đề xuất**: **Hybrid cloud-burst fallback khi cold-start** — ban đêm vẫn scale GPU self-hosted về `0` để tiết kiệm tiền thuê GPU rảnh; khi có request đêm đến lúc replica = `0` (hoặc GPU đang warm-up), gateway **route tức thời sang API trả theo token (Sonnet 5.5)** đồng thời đánh thức GPU nếu lưu lượng tăng. Vì traffic đêm rất thưa, tiền API cho vài request lẻ không đáng kể (giữ gần trọn khoản tiết kiệm `-17%`), trong khi khách không phải chờ cold-start nên `p95 TTFT` giữ ở mức `<= 640 ms < 800 ms`.
3. **Vì sao gate phải FAIL cả khi cost không giảm (`no_savings` ở `cut_prefix_order_id_first.json`)**:
   - Ứng viên *"bật prompt cache nhưng đặt order ID lên đầu prompt"* đạt mọi SLO chất lượng và tốc độ (`eval = 0.920`, `p95 latency = 3350 ms`, `p95 TTFT = 560 ms`), nhưng làm **`cost_per_resolved` TĂNG `+11%`** (`$0.00910` vs `$0.00819`) vì trật prefix cache liên tục mà vẫn chịu phí ghi `1.25×` (Bài 4).
   - Mọi thay đổi nhân danh "cắt chi phí" đều thêm độ phức tạp và rủi ro vận hành; nếu không chặn `cost_per_resolved >= baseline`, các cấu hình tối ưu lỗi (đặt sai thứ tự prefix tăng `+11%` tiền, hoặc ngưỡng cascade `1.0` tăng `+5%` tiền ở Bài 3) sẽ lọt lên prod và âm thầm đốt thêm ngân sách.
4. **Vị trí gắn `gate.py` trong quy trình & quyền override**:
   - **Gắn vào đâu**: (a) **Required status check trong CI/CD** cho mọi PR sửa cấu hình router/cascade, model ID, prompt/cache breakpoint hoặc autoscaling — chạy bộ eval chuẩn + benchmark so với `baseline.json` và `slo.json`, chặn merge khi `exit != 0`; (b) **Automated canary gate** trước khi nâng lưu lượng từ `5%` canary lên `100%` prod.
   - **Ai được quyền override**: Tác giả PR không được tự override. Bypass gate phải có phê duyệt kèm audit log và thời hạn hiệu lực: **Product / AI Quality Lead** duyệt nếu nới `eval_*`, **SRE / Platform Lead** duyệt nếu nới `latency_p95`/`ttft_p95`, và **FinOps / Engineering Manager** duyệt nếu chủ đích nâng cấp chất lượng/tính năng chấp nhận tăng chi phí (`no_savings`).
