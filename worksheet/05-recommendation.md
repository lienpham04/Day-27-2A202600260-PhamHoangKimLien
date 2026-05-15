# 05 · Recommendation + Justification — Kết luận & Chuẩn bị Present

> **Mục tiêu**: Chọn 1 config (hoặc combo) nhóm recommend deploy, viết justification ngắn gọn, và chuẩn bị 5 phút present.
>
> **Thời gian**: 10 phút (cuối phần Final) — Pens down lúc 12:00

---

## Bảng số ai cũng tính được. PM giỏi phải **recommend** và **justify**.

Đây là phần quan trọng nhất — phần phân biệt nhóm chỉ làm xong với nhóm thực sự hiểu sản phẩm.

---

## 4 câu hỏi nhóm phải trả lời

Mỗi câu trả lời 2–4 câu. Không lan man, không clichés. Mỗi câu phải justify được bằng số trong bảng so sánh.

### Câu 1 — Recommend config nào?

Trước khi viết, thảo luận 1 phút:

- Recommend 1 config duy nhất chạy quanh năm? Hay 2 configs khác nhau cho mùa thấp / mùa cao?
- Có nên recommend "Smart Mix model theo intent" thay vì pick 1 config cố định không?
- Nếu sếp nói "chỉ deploy 1 config thôi" — chọn cái nào?

```text
Nhóm recommend Smart Mix (Config 3) làm config chính chạy quanh năm, với option
upgrade thêm model Visa từ Haiku 4.5 lên Sonnet 4.6 trong mùa cao điểm nếu cần.

Lý do chọn Smart Mix thay vì Budget Bot: Budget Bot tắt web search hoàn toàn → visa info
có thể outdated → 1 lần trả lời sai về visa entry requirement có thể khiến khách bị từ
chối nhập cảnh → mất khách + bad review công khai → thiệt hại lớn hơn nhiều lần khoản
tiết kiệm $94.74/tháng so với Smart Mix ($108.23 - $13.49).

Lý do không chọn Premium Concierge làm config duy nhất: Premium đắt gấp 3.6× Smart Mix
($527.90 vs $1,925.68 ở Scenario B) nhưng chỉ tăng 1 bậc quality (Med-High → High) —
diminishing returns không justify về mặt kinh tế trừ khi đo được conversion rate tăng cụ thể.

Nếu sếp bắt buộc chọn 1 config duy nhất cho cả năm: Smart Mix.
```

### Câu 2 — So với human baseline $0.50/conv → tiết kiệm bao nhiêu? Có đắt hơn human ở chỗ nào không?

```text
Smart Mix tiết kiệm 97.6% ở Scenario A (tiết kiệm $4,391.77/tháng) và 97.1% ở Scenario B
(tiết kiệm $17,472.10/tháng). Tổng tiết kiệm tích lũy cả năm ước tính $130,000–$200,000
so với model pure human support.

AI không đắt hơn human ở bất kỳ config nào trong bảng so sánh. Tuy nhiên cần lưu ý:
AI chatbot chỉ thay thế được phần "information query" (~85% Scenario A, ~55% Scenario B) —
vẫn cần giữ lại ít nhất 1 nhân viên sales để xử lý booking conversion và 1 manager để
escalate complaint. Nên cost thực tế = AI monthly + fixed human cost (ước tính $1,500–$3,000/tháng
cho 1–2 người). Tổng vẫn thấp hơn đội support đầy đủ 5–10 người theo giờ ($7,500–$15,000/tháng).

Lợi thế AI ngoài tiết kiệm chi phí: hoạt động 24/7, phục vụ đồng thời nhiều khách,
không cần training lại khi có nhân viên mới, nhất quán về tone và accuracy.
```

### Câu 3 — Khi nào nên upgrade / downgrade config?

Trước khi viết, tự hỏi:

- Volume bao nhiêu thì cost AI scale lớn hơn benefit?
- Quality complaint rate bao nhiêu thì biết Budget Bot không đủ?
- Có signal nào báo nên chuyển sang Premium? (mùa cao điểm bắt đầu? customer feedback?)

```text
Nên UPGRADE từ Smart Mix → model Visa lên Sonnet 4.6 khi:
- Bắt đầu peak season (tháng 7–8, tháng 12–1) khi volume vượt 800 conv/ngày
- Customer feedback report visa answer accuracy dưới 90%
- Có thay đổi chính sách visa lớn (ví dụ: VN mở visa-on-arrival cho thêm 20 quốc gia)
  → Haiku có thể xử lý kém hơn với context mới nhiều

Nên DOWNGRADE hoặc cân nhắc Budget Bot cho specific use cases:
- Low-traffic night shift (12am–6am): volume thấp, khách hỏi đơn giản → có thể dùng
  GPT-4o-mini toàn bộ + web OFF để tiết kiệm thêm
- Nếu budget tháng bị cắt khẩn cấp và monthly < $50 target → fallback Budget Bot
  với cảnh báo nội bộ về visa risk

Monitor để quyết định: cost/tháng (alert nếu vượt $1,000 đột biến), visa complaint rate
(target < 2%), avg conversation rating (target ≥ 4.0/5).
```

### Câu 4 — Rủi ro lớn nhất của config được chọn?

Trước khi viết, tự hỏi:

- Rủi ro về quality? (visa info outdated? language mismatch?)
- Rủi ro về cost? (provider tăng giá? volume spike?)
- Rủi ro về business? (khách bị bot trả lời sai → bad review → mất khách?)
- Có mitigation plan không?

```text
Rủi ro #1 — Routing error (classify sai Visa → Guide):
Intent keyword classifier có thể nhận nhầm "how to enter Vietnam" là Guide thay vì Visa
→ dùng GPT-4o-mini thay vì Haiku → accuracy thấp hơn cho câu hỏi visa.
Mitigation: test classifier với ≥50 câu hỏi visa edge cases trước khi deploy; fallback
rule: nếu message chứa keywords "visa/passport/entry/document" → luôn route Visa.

Rủi ro #2 — Provider price increase:
Anthropic/OpenAI tăng giá API 30% → Smart Mix tăng ~$32/tháng ở Scenario B — acceptable.
Nhưng nếu tăng 2×: monthly B = ~$1,056 → vẫn ổn. Nếu tăng 5×: ~$2,640 → cần review.
Mitigation: monitor giá hàng quý, sẵn sàng swap Haiku 4.5 sang DeepSeek V4 Flash
(comparable quality, ~3× rẻ hơn) nếu Anthropic tăng giá >50%.

Rủi ro #3 — Web search latency spike:
Tavily có downtime hoặc slow response → Weather/Visa turns chậm 5–10s → bad UX.
Mitigation: timeout 3s cho web search → fallback về RAG nếu timeout, kèm disclaimer
"Information may not reflect latest updates. Please verify with official sources."
```

---

## Final answer — Recommendation in 1 paragraph

Tổng hợp 4 câu trên thành 1 paragraph 5–7 câu — đây là phần nhóm sẽ đọc / chiếu khi present.

```text
Nhóm recommend triển khai Smart Mix (Config 3) làm cấu hình chính cho chatbot travel agency:
GPT-4o-mini cho Guide/Weather, Claude Haiku 4.5 cho Visa, web search bật cho Visa và Weather,
lịch sử Last 5 turns. Config này tiết kiệm 97.6% so với human support ($108/tháng vs $4,500
mùa thấp điểm; $528/tháng vs $18,000 mùa cao điểm) trong khi vẫn đảm bảo visa information
chính xác — rủi ro quan trọng nhất cần tránh. Budget Bot rẻ hơn 8× nhưng web OFF tạo rủi ro
nghiêm trọng: 1 lần trả lời sai visa có thể gây bad review và mất khách, thiệt hại vượt xa
khoản tiết kiệm $94/tháng. Premium Concierge đắt gấp 3.6× Smart Mix ở mùa cao điểm nhưng chỉ
tăng 1 bậc quality — không justify trừ khi conversion rate tăng đo được ≥0.5 khách VIP
($3,000/booking) mỗi tháng. Trong mùa cao điểm, có thể nâng model Visa từ Haiku lên Sonnet
nếu feedback accuracy dưới 90%. Rủi ro chính cần monitor: intent routing accuracy cho Visa
và provider price changes theo quý.
```

---

## Chuẩn bị Present (5 phút)

Chia 5 phút thành 5 nhịp. 1 người trong nhóm chính phụ trách 1 nhịp. Người còn lại trả lời Q&A.

### Nhịp 0:00 – 0:30 — Base flow + 3 knobs đã chọn

Ai trình bày: **Lien**

Nói gì:

```text
"Chatbot travel agency xử lý 5 intents: Visa, Guide, Weather, Booking, Complaint.
Booking và Complaint handoff ngay sang nhân viên — $0 LLM cost. Nhóm tweak 3 knobs:
model tier, web search, và history length. 3 knobs này quyết định 90% cost và quality."
```

### Nhịp 0:30 – 1:00 — Config overview

Ai trình bày: **Minh**

Nói gì (đọc nhanh tên + knobs 3 configs):

```text
"Config 1 — Budget Bot: GPT-4o-mini, web OFF, Last 3 turns. Rẻ nhất.
Config 2 — Premium Concierge: Sonnet 4.6, web ON Visa+Weather, Full history. Mạnh nhất.
Config 3 — Smart Mix: Haiku cho Visa, GPT-4o-mini cho phần còn lại, web ON selective, Last 5."
```

### Nhịp 1:00 – 2:00 — Cost comparison

Ai trình bày: **Hung**

Nói gì (chiếu bảng so sánh, highlight rẻ nhất / đắt nhất):

```text
"Chiếu bảng. Budget Bot monthly B = $65, Premium Concierge = $1,926, Smart Mix = $528.
Tất cả đều rẻ hơn human baseline $18,000 từ 9× đến 279×.
Chênh giữa rẻ nhất và đắt nhất là 30× — nhưng quality gap chỉ Low-Med vs High.
Premium đắt hơn Smart Mix 3.6× nhưng quality chỉ tăng 1 bậc → diminishing returns rõ."
```

### Nhịp 2:00 – 3:00 — Key insight

Ai trình bày: **Lien**

Nói gì (knob nào ảnh hưởng cost nhiều nhất + tại sao):

```text
"Model tier là knob ảnh hưởng cost lớn nhất: GPT-4o-mini vs Sonnet chênh 20× về input price
→ Budget Bot vs Premium Concierge chênh 30× monthly cost.
Insight bất ngờ: Scenario B không đắt ×7 mà chỉ ×4.8 vì Booking 35% + Complaint 10% = $0 LLM —
mùa cao điểm có nhiều booking hơn nhưng booking = handoff = free → tự cân bằng cost."
```

### Nhịp 3:00 – 4:30 — Recommendation + justification

Ai trình bày: **Minh** (thường là người mạnh nhất trong nhóm)

Nói gì (đọc paragraph "Final answer" ở trên):

```text
"Nhóm recommend Smart Mix — $108/tháng mùa thấp, $528/tháng mùa cao, tiết kiệm 97%.
Budget Bot rẻ hơn 8× nhưng visa info outdated = rủi ro mất khách > tiết kiệm $94/tháng.
Premium đắt gấp 3.6× — không justify trừ khi đo được conversion rate tăng.
Smart Mix là điểm ngọt: đủ chính xác cho visa, đủ rẻ để scale, đủ linh hoạt để upgrade."
```

### Nhịp 4:30 – 5:00 — Hardest question prep

Ai trình bày: **Hung**

Nhóm dự đoán câu hỏi khó nhất sẽ bị hỏi là gì?

```text
"Nếu Haiku 4.5 trả lời visa sai và khách bị từ chối nhập cảnh — nhóm bạn chịu trách
nhiệm thế nào? Tại sao không dùng Sonnet cho visa để an toàn hơn?"
```

Câu trả lời sẵn:

```text
"Đây là rủi ro thật và nhóm đã tính đến. Haiku 4.5 với web search ON sẽ fetch thông tin
visa fresh mỗi turn — đây là mitigation chính cho outdated risk. Thêm vào đó, chatbot
nên hiển thị disclaimer trên mọi câu trả lời visa: 'Please verify with the official
Vietnam Immigration portal or contact our staff.' Nếu complaint rate về visa accuracy
vượt 2%, trigger upgrade Visa model lên Sonnet ngay — extra cost $150/tháng, nhỏ hơn
nhiều so với 1 bad review viral."
```

---

## Q&A — 2 phút sau khi present xong

Sẵn sàng cho 1 câu từ class + 1 câu từ instructor. Không cần lo lắng — nếu chưa biết câu trả lời, nói "đây là điểm nhóm chưa nghĩ đến — sẽ tính lại sau buổi".

**3 câu instructor thường hỏi**:

1. *"Knob nào ảnh hưởng cost nhiều nhất trong config của nhóm? Tại sao?"*
2. *"Nếu provider tăng giá API ×2 → config của nhóm còn sống được không?"*
3. *"So với nhóm X (vừa present trước) — tại sao nhóm bạn chọn khác?"*

Suy nghĩ trước câu trả lời ngắn:

```text
1. Model tier — GPT-4o-mini vs Sonnet chênh 20× về input price, chiếm phần lớn monthly cost.
   Web search là knob #2 nhưng chỉ quan trọng với model rẻ (web cost = ~90% of turn cost
   khi dùng GPT-4o-mini), còn với Sonnet thì model cost là chủ đạo.

2. Smart Mix nhân đôi API price: Haiku lên $2/$10, GPT-4o-mini lên $0.30/$1.20 →
   Smart Mix monthly B tăng từ $528 lên ~$1,056. Vẫn rẻ hơn human $18,000 khoảng 17×.
   Sống được. Nếu tăng ×5 (~$2,640) → cần review, có thể swap Haiku sang DeepSeek V4 Flash.

3. (Câu này phụ thuộc nhóm X present gì — có thể skip hoặc highlight 1 điểm khác biệt
   rõ nhất của Smart Mix: routing theo intent để dùng đúng model cho đúng loại câu hỏi.)
```

---

## Bảng kiểm cuối cùng — trước 12:00 Pens Down

- [x] Đã trả lời 4 câu PM (Recommend / Savings / Threshold / Risk)
- [x] Final answer paragraph viết gọn (5–7 câu)
- [x] Phân công 5 nhịp present cho mỗi thành viên
- [x] Có sẵn câu trả lời cho 3 câu Q&A dự đoán
- [x] Comparison table có sẵn để chiếu / chuyền tay khi present
- [ ] Repo đã commit + push (sẽ nộp link sau buổi học)

---

## Sau buổi học

1. **Commit + push repo** với tất cả file đã điền.
2. **Dán link repo** vào Discord `#day27-evidence-boards` trước 23:59.
3. **Chuẩn bị cho D28**: peer review giữa các nhóm — sẽ bị hỏi câu chất vấn khó hơn instructor. Polish thêm bảng + recommendation tối nay.

*Hôm nay bạn chứng minh bằng số. Ngày mai bạn bảo vệ bằng logic.*
