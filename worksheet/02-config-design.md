# 02 · Configuration Design — Đặt tên + Chốt knobs cho ≥3 Configs

> **Mục tiêu**: Biến phác thảo ở `01-base-flow.md` thành ≥3 configurations chi tiết, mỗi config có tên + 3 knobs đã chốt + lý do chọn.
>
> **Thời gian**: 15 phút (đầu phần Main, trước khi tính cost)

---

## Tại sao đặt tên + viết lý do?

Khi present, nhóm sẽ nói "Config 1, Config 2, Config 3" → người nghe sẽ chán ngay. Đặt tên gợi mở (Budget Bot, Premium Concierge, Smart Mix...) giúp memorable + cho thấy nhóm hiểu rõ tradeoff. Viết lý do giúp nhóm tự kiểm tra: "Mình chọn config này vì lý do gì? Có justify được không?"

---

## Cách điền

Với mỗi config: đặt tên + chốt 3 knobs + viết 2–3 câu lý do chọn. Mỗi câu lý do phải gắn với 1 tình huống thực tế (volume thấp / khách hỏi visa nhiều / budget bị siết...).

Tham khảo bảng pricing chi tiết tại `cost-reference-card.md` mục **3. Decision Points**.

---

## Config 1

**Tên config**: "Budget Bot"

```text
Budget Bot
```

### 3 Knobs

**① Model tier**:

```text
Response model: GPT-4o-mini → giá $0.15 / $0.60 per 1M tokens (input/output)
Classifier model: keyword/regex → $0 (không dùng LLM cho classification)
```

**② Web search**:

```text
☑ OFF
□ ON selective — bật cho intent: __________________
□ ON broad
```

**③ History management**:

```text
☑ Last 3
□ Last 5
□ Full
□ Summarize every ___ turns
```

### Lý do nhóm chọn config này

Trước khi viết, tự hỏi:

- Config này phục vụ tình huống nào tốt nhất? (mùa thấp điểm? night-time? volume cao đột biến?)
- Trade-off chính là gì? (Rẻ nhưng kém chất lượng? Đắt nhưng chính xác?)
- Khách hàng nào sẽ hài lòng nhất với config này? Khách nào sẽ thất vọng?

```text
Budget Bot phù hợp nhất cho mùa thấp điểm (300 conv/ngày) khi cần kiểm soát chi phí tối đa
và phần lớn câu hỏi là Guide FAQ đơn giản — knowledge base tĩnh là đủ.
Khách hỏi "top things to do in Hoi An" hoặc "best street food in Hanoi" sẽ hài lòng vì
GPT-4o-mini trả lời tốt với RAG context. Tuy nhiên khách hỏi visa chi tiết hoặc yêu cầu
ngữ cảnh từ đầu conversation sẽ thấy câu trả lời kém chính xác hơn (web OFF = risk outdated
visa info; Last 3 = quên context turn 1–4 trong conv dài).
```

### Rủi ro lớn nhất của config này

```text
Visa info có thể outdated nếu policy đổi (web OFF) → chatbot trả lời sai → khách bị từ chối
nhập cảnh → bad review nghiêm trọng nhất cho travel agency.
```

---

## Config 2

**Tên config**: "Premium Concierge"

```text
Premium Concierge
```

### 3 Knobs

**① Model tier**:

```text
Response model: Claude Sonnet 4.6 → giá $3.00 / $15.00 per 1M tokens (input/output)
Classifier model: keyword/regex → $0
```

**② Web search**:

```text
□ OFF
☑ ON selective — bật cho intent: Visa/Policy và Weather/Event (mỗi turn của 2 intent này)
□ ON broad
```

**③ History management**:

```text
□ Last 3
□ Last 5
☑ Full
□ Summarize every ___ turns
```

### Lý do nhóm chọn config này

```text
Premium Concierge là "flagship" config cho mùa cao điểm khi khách VIP đặt tour đắt tiền —
1 bad experience do câu trả lời sai có thể mất booking $3,000–$5,000. Claude Sonnet 4.6
mạnh nhất trong nhóm "strong" tier, xử lý tốt câu hỏi phức tạp (visa multi-country,
itinerary 10 ngày, so sánh tour packages). Web ON selective đảm bảo visa + weather luôn
chính xác. Full history giữ toàn bộ context — khách không cần nhắc lại budget hay destination
đã nói từ turn 1.
```

### Rủi ro lớn nhất của config này

```text
Cost tăng phi tuyến khi conversation dài: Turn 7 Scenario B với Full history tốn ~4,190 input
tokens/turn → monthly Scenario B có thể vượt $1,900 — đắt gấp 30× Budget Bot, cần justify
bằng conversion rate cao hơn từ khách VIP.
```

---

## Config 3

**Tên config**: "Smart Mix"

```text
Smart Mix
```

### 3 Knobs

**① Model tier**:

```text
Response model (Guide + Weather): GPT-4o-mini → giá $0.15 / $0.60 per 1M tokens
Response model (Visa/Policy): Claude Haiku 4.5 → giá $1.00 / $5.00 per 1M tokens
(Lý do split: Visa cần độ chính xác cao + web context dài hơn, Guide/Weather thì KB/web search
đã làm hầu hết việc nặng — model chỉ cần format và trình bày)
Classifier model: keyword/regex → $0
```

**② Web search**:

```text
□ OFF
☑ ON selective — bật cho intent: Visa/Policy và Weather/Event
□ ON broad
```

**③ History management**:

```text
□ Last 3
☑ Last 5
□ Full
□ Summarize every ___ turns
```

### Lý do nhóm chọn config này

```text
Smart Mix áp dụng nguyên tắc "dùng đúng tool cho đúng job": Visa cần Haiku để xử lý chính xác
thông tin nhạy cảm có web context, còn Guide/Weather chỉ cần GPT-4o-mini để format output.
Last 5 là điểm ngọt giữa Last 3 (quên quá nhiều) và Full (quá đắt): Scenario A (4 turns) giữ
full context, Scenario B (7 turns) chỉ quên 2 turns đầu — thường là greeting/clarification
chứ không phải thông tin quan trọng. Web ON selective giữ nguyên nhưng cost thấp hơn Premium
nhiều vì model Haiku rẻ hơn Sonnet ~3×.
```

### Rủi ro lớn nhất của config này

```text
Routing logic phức tạp hơn — cần đúng intent detection để gọi đúng model (nếu classify sai
Visa → Guide → dùng GPT-4o-mini → trả lời visa không đủ chính xác). Phần classify cần được
test kỹ trước khi deploy.
```

---

## Config 4 (optional — nếu thời gian dư)

Nhóm có thể thiết kế thêm config thứ 4 để có thêm điểm so sánh. Không bắt buộc.

**Tên config**:

```text
Lean & Fresh (Gemini variant)
```

### 3 Knobs

```text
Model: Gemini 2.5 Flash-Lite ($0.10/$0.40) — rẻ nhất trong tất cả    
Web: ON selective (Visa + Weather)
History: Last 5
```

### Lý do

```text
Thử Google provider với giá thấp nhất ($0.10 input) + web search để so sánh với Budget Bot (GPT-4o-mini,
web OFF). Nếu Lean & Fresh rẻ hơn Budget Bot nhưng có web search → đây là config tốt hơn Budget Bot.
Mục đích là kiểm tra xem provider nào cho cost/quality ratio tốt nhất ở tier rẻ.
```

---

## Bảng kiểm trước khi tính cost

- [x] ≥3 configs đã đặt tên (không chỉ "Config 1/2/3")
- [x] Mỗi config đã chốt rõ 3 knobs (không còn ô trống)
- [x] Mỗi config có ≥2 câu lý do
- [x] 3 configs đủ khác biệt — Budget Bot (cheap/no web/short hist) vs Premium Concierge (strong/web/full hist) vs Smart Mix (mixed model/web/mid hist)
- [x] Nhóm đồng thuận đây là 3 configs đáng so sánh

**Nếu 3 configs quá giống nhau** (chỉ đổi model, knobs khác giống hệt) → quay lại tweak. Mục đích là thấy tradeoff — configs giống nhau quá → không thấy tradeoff.

Xong → mở `03-cost-calculation.md` để bắt đầu tính cost.
