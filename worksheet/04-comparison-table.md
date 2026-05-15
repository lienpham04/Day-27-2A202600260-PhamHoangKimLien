# 04 · Comparison Table — Bảng so sánh đầy đủ

> **Mục tiêu**: Tổng hợp tất cả số đã tính ở `03-cost-calculation.md` thành 1 bảng so sánh duy nhất — đây là artifact chính nhóm sẽ present.
>
> **Thời gian**: 10 phút (đầu phần Final)

---

## Vì sao có bảng so sánh?

Khi sếp hỏi "Nên deploy config nào?", bạn cần đặt lên bàn **1 bảng** thay vì đọc 3 báo cáo riêng. Bảng so sánh đầy đủ cho phép so sánh thẳng từng dòng, dễ nhìn ra tradeoff.

---

## Bảng chính

| | Config 1 | Config 2 | Config 3 | Config 4 |
|---|---|---|---|---|
| **Tên** | Budget Bot | Premium Concierge | Smart Mix | Lean & Fresh |
| **① Model** | GPT-4o-mini (all intents) | Claude Sonnet 4.6 (all intents) | GPT-4o-mini (Guide/Weather) + Haiku 4.5 (Visa) | Gemini 2.5 Flash-Lite (all intents) |
| **② Web search** | OFF | ON selective (Visa + Weather) | ON selective (Visa + Weather) | ON selective (Visa + Weather) |
| **③ History** | Last 3 | Full | Last 5 | Last 5 |
| **Intent classifier** | Keyword | Keyword | Keyword | Keyword |
| **Cost / conv (Scenario A — 4 turns)** | $0.0015 | $0.0422 | $0.0120 | ~$0.0080 |
| **Cost / conv (Scenario B — 7 turns)** | $0.0018 | $0.0535 | $0.0147 | ~$0.0096 |
| **Monthly A** (300 conv/day × 30) | $13.49 | $379.66 | $108.23 | ~$72.23 |
| **Monthly B** (1,200 conv/day × 30) | $64.62 | $1,925.68 | $527.90 | ~$345.60 |
| **vs human $4,500/mo (A)** | rẻ **334×** | rẻ **11.8×** | rẻ **41.6×** | rẻ **~62×** |
| **vs human $18,000/mo (B)** | rẻ **279×** | rẻ **9.3×** | rẻ **34.1×** | rẻ **~52×** |
| **Savings % (A)** | **99.7%** | **91.6%** | **97.6%** | **~98.4%** |
| **Savings % (B)** | **99.6%** | **89.3%** | **97.1%** | **~98.1%** |
| **Quality estimate** | Low–Med | High | Med–High | Med |
| **Speed estimate** | High | Low–Med | Med | High |
| **Điểm yếu chính** | Visa info outdated (web OFF); context loss sau turn 3 | Cost spike Scenario B ($1,926/tháng); latency cao (~3–5s) | Routing phức tạp hơn — phải classify đúng để gọi đúng model | Gemini Flash-Lite quality thấp hơn Haiku cho visa accuracy |
| **Best for** | Mùa thấp điểm, khách hỏi FAQ đơn giản, budget bị siết | Khách VIP mùa cao điểm, tour đắt tiền cần tư vấn chính xác | Mọi mùa — balance tốt nhất giữa cost/quality/risk | Startup muốn thử provider Google, cost thấp + web search |

---

## Quan sát nhanh từ bảng

Trước khi sang file recommendation, trả lời 4 câu — đây là material để present:

### Câu 1 — Config rẻ nhất là gì? Đắt nhất là gì?

```text
Rẻ nhất: Budget Bot — monthly B = $64.62
Đắt nhất: Premium Concierge — monthly B = $1,925.68
Chênh: 29.8× lần (nhưng Quality gap chỉ Low-Med vs High → mỗi bậc quality cost gấp ~5.5×)

So sánh thú vị: Smart Mix đắt hơn Budget Bot 8.2× nhưng có web search cho visa/weather
→ giảm risk sai thông tin. Premium Concierge đắt hơn Smart Mix 3.6× nhưng quality
chỉ tăng 1 bậc (Med-High → High) → diminishing returns rõ ràng.
```

### Câu 2 — Knob nào ảnh hưởng cost nhiều nhất?

So sánh các config khác nhau ở knob nào, chênh bao nhiêu. Thường: model tier > history > web search.

```text
① Model tier là knob ảnh hưởng lớn nhất:
   - GPT-4o-mini vs Sonnet 4.6: input price chênh 20× ($0.15 vs $3.00/1M)
   - Config 1 vs Config 2 (cùng intent mix): Monthly B chênh $1,861 — phần lớn do model

② History là knob ảnh hưởng thứ 2:
   - Last 3 vs Full ở Scenario B (7 turns): Full thêm 3×260=780 tokens so với Last 3 (max 780)
     thực ra bằng nhau từ T4 trở đi → impact chủ yếu ở model mạnh (Sonnet × extra tokens)
   - Với Sonnet, mỗi 260 tokens thêm = $0.00078 input cost → 3 extra turns = $0.0023/turn

③ Web search ảnh hưởng vừa phải:
   - $0.005/call + 800 tokens extra context
   - Với Sonnet: 800 tokens × $3/1M = $0.0024 + $0.005 = ~$0.0074/turn bật web
   - Với GPT-4o-mini: 800 × $0.15/1M = $0.00012 + $0.005 = ~$0.0051/turn → web cost >> model cost
   - Kết luận: web search là knob quan trọng nhất với model rẻ (web cost chiếm ~90% của turn),
     nhưng với model mạnh thì model cost là chủ đạo
```

### Câu 3 — Tại sao Scenario B không đắt ×7 lần Scenario A?

Volume Scenario B = ×4 lần Scenario A. Turns dài hơn (7 vs 4 = ×1.75). Mong đợi monthly B ≈ A × 7. Thực tế có thể thấp hơn vì sao?

```text
Lý do chính: Intent mix Scenario B có Booking 35% + Complaint 10% = 45% handoff = $0 LLM.
Trong khi Scenario A chỉ có 15% handoff.

So sánh thực tế:
- Budget Bot: Monthly B / Monthly A = $64.62 / $13.49 = 4.79× (không phải 7×)
- Smart Mix: $527.90 / $108.23 = 4.88×

Tại sao chỉ ~4.8× thay vì 7×?
  → Turns tăng 1.75× nhưng chỉ áp dụng cho phần AI-served (55% vs 85%)
  → AI-served: Scenario A = 85% × 4 turns; Scenario B = 55% × 7 turns
  → Effective AI-turns per conv: A = 3.4 turns, B = 3.85 turns (chỉ tăng 1.13×!)
  → Volume tăng 4× × effective turns tăng 1.13× = 4.52× ≈ phù hợp với số thực (~4.8×)

Insight: Booking/Complaint cao ở Scenario B là "bộ giảm sốc" tự nhiên cho cost.
```

### Câu 4 — Có config nào AI đắt hơn human không?

So sánh monthly từng config với human baseline ($4,500 cho A, $18,000 cho B). Nếu AI rẻ hơn → savings %. Nếu đắt hơn → cần justify.

```text
Không có config nào đắt hơn human — tất cả 4 configs đều rẻ hơn đáng kể.
Rẻ nhất: Budget Bot (334× A, 279× B). Đắt nhất nhưng vẫn rẻ: Premium Concierge (11.8× A, 9.3× B).

Tuy nhiên có điểm cần lưu ý khi so sánh:
- Human $0.50/conv đã bao gồm booking và complaint handling — nhân viên làm tất cả
- AI $0/conv cho booking và complaint chỉ là handoff, không phải xử lý — vẫn cần nhân viên sales
- Tức là: AI chatbot thay thế được ~85% (Scenario A) / 55% (Scenario B) workload information query
- Vẫn cần ít nhất 1 nhân viên sales cho booking conversion và 1 manager cho escalation
- Tổng cost thực tế = AI monthly + fixed human cost → vẫn thấp hơn thuê đội support đầy đủ

Nếu sếp hỏi "justify Premium Concierge đắt hơn 29× Smart Mix?":
→ 24/7 availability + 10+ ngôn ngữ + không mệt mỏi sau peak season
→ Nếu mỗi khách VIP book tour trung bình $3,000 và Premium Concierge giúp convert thêm 2 khách/tháng
   → additional revenue = $6,000 >> extra cost $1,397 (1,925 − 527)
→ Nhưng cần đo conversion rate thực tế để confirm assumption này
```

---

## Bảng kiểm trước khi sang file tiếp theo

- [x] Bảng đầy đủ — không còn ô trống
- [x] Đã có 4 câu trả lời cho 4 quan sát ở trên
- [x] Nhóm đồng thuận về số trong bảng (đã sanity check)

Xong → mở `05-recommendation.md` để viết recommendation cuối + chuẩn bị present.
