# 03 · Cost Calculation — Tính chi phí từng Config × 2 Scenarios

> **Mục tiêu**: Với mỗi config đã thiết kế ở `02-config-design.md`, tính cost/turn → cost/conversation → monthly cho cả 2 scenarios (low season + high season).
>
> **Thời gian**: 55 phút (phần lớn của Main phase) — checkpoint 11:00 và 11:20

---

## Cách làm

**Đừng tính tay từng turn — đó là cách thừa thời gian.** Dùng AI để tính. Dán prompt template từ `prompts/01-cost-calc.md` vào ChatGPT/Claude/Gemini, thay parameters theo config của nhóm, AI sẽ tính cho.

Tuy nhiên nhóm phải **hiểu** kết quả AI trả về, không phải copy-paste mù. Mỗi lần AI trả số, nhóm phải tự kiểm 1 lần: con số này có hợp lý không? Có vẻ quá đắt hay quá rẻ?

---

## Trước khi gọi AI — Setup chung

**Các tham số cố định cho tất cả configs** (tham khảo `cost-reference-card.md` mục 4):

```text
System prompt:              500 tokens
User message:                80 tokens
Assistant response:         180 tokens (output)
1 prior turn (history):     260 tokens (80 user + 180 assistant)
RAG top-5 chunks:         1,250 tokens (cố định)
Web search results:         800 tokens (khi bật)
Web search API call:       $0.005 / call (Tavily)
LLM classifier:            ~170 tokens (150 in + 20 out) — nếu dùng
```

**Scenario A — mùa thấp điểm**:

```text
Volume:            300 conversations / ngày
Turns/conv:        avg 4 lượt
Intent mix:        Guide 50%, Visa 25%, Weather 10%, Booking 10%, Complaint 5%
AI-served ratio:   85% (15% là Booking + Complaint = handoff)
```

**Scenario B — mùa cao điểm**:

```text
Volume:           1,200 conversations / ngày (×4)
Turns/conv:        avg 7 lượt
Intent mix:        Guide 30%, Visa 15%, Weather 10%, Booking 35%, Complaint 10%
AI-served ratio:   55% (45% là handoff)
```

**Human baseline để so sánh**: $0.50 / conversation cố định.

---

## Quy trình tính cho 1 config (lặp lại cho từng config)

### Bước 1 — Cost per turn (4 mốc: Turn 1, 3, 5, 7)

Với mỗi mốc, tính:

1. **History tokens** = (T − 1) × 260 nếu Full · min(T−1, N) × 260 nếu Last N · ~150 cố định nếu Summarize.
2. **Input total** = 500 (sys) + history + 1,250 (RAG) + (800 nếu web ON cho intent này) + 80 (msg)
3. **Output** = 180 tokens
4. **Cost model** = (input × $/M_input + output × $/M_output) / 1,000,000
5. **Cost web API** = $0.005 nếu web ON cho intent này, ngược lại $0
6. **Cost classifier** = ~$0.000035 nếu dùng LLM classifier, ngược lại $0
7. **Total cost/turn** = cost model + cost web + cost classifier

→ Dùng prompt template, AI sẽ tự tính. Nhập config + intent + turn number, AI ra bảng kết quả.

### Bước 2 — Cost per conversation cho từng intent

Cost 1 conversation = sum(cost từng turn) trong conversation đó.

- Scenario A: cộng cost của Turn 1 → Turn 4 (4 turns)
- Scenario B: cộng cost của Turn 1 → Turn 7 (7 turns)

Tính riêng cho mỗi intent (vì web search có thể khác — Visa/Weather bật web, Guide không bật):

```text
cost_conv_guide   (4 turns) = ____
cost_conv_visa    (4 turns) = ____  (web search bật cho Visa)
cost_conv_weather (4 turns) = ____  (web search bật cho Weather)
cost_1_turn_only             = ____  (Booking + Complaint chỉ 1 turn rồi handoff,
                                       chỉ tốn classifier nếu dùng LLM)
```

### Bước 3 — Weighted average cost per conversation (toàn bộ intent)

Lấy % intent mix × cost từng intent:

**Scenario A** (Guide 50%, Visa 25%, Weather 10%, Booking 10%, Complaint 5%):

```text
avg_cost_A = 50% × cost_conv_guide_4t
          + 25% × cost_conv_visa_4t
          + 10% × cost_conv_weather_4t
          + 10% × cost_1_turn_only
          +  5% × cost_1_turn_only
```

**Scenario B** (Guide 30%, Visa 15%, Weather 10%, Booking 35%, Complaint 10%, 7 turns cho AI-served):

```text
avg_cost_B = 30% × cost_conv_guide_7t
          + 15% × cost_conv_visa_7t
          + 10% × cost_conv_weather_7t
          + 35% × cost_1_turn_only
          + 10% × cost_1_turn_only
```

### Bước 4 — Monthly cost

```text
monthly_A = avg_cost_A × 300 conv/ngày × 30 ngày
monthly_B = avg_cost_B × 1,200 conv/ngày × 30 ngày
```

### Bước 5 — So sánh với human baseline

```text
human_A = $0.50 × 300 × 30 = $4,500 / tháng
human_B = $0.50 × 1,200 × 30 = $18,000 / tháng

savings_A% = (4,500 − monthly_A) / 4,500 × 100
savings_B% = (18,000 − monthly_B) / 18,000 × 100
```

Nếu savings ÂM → AI đắt hơn human → cần justify (24/7? đa ngôn ngữ? scale?).

---

## Điền số cho từng config

### Config 1 — Budget Bot

**Config parameters:** GPT-4o-mini ($0.15/$0.60 per 1M) · Web OFF · History Last 3 · Classifier keyword ($0)

**Bảng cost per turn — Guide intent (web OFF, Last 3):**

| Turn | History tokens | Input total | Output | Cost model | Cost web | Total/turn |
|---|---|---|---|---|---|---|
| T1 | 0 | 1,830 | 180 | $0.000383 | $0 | $0.000383 |
| T2 | 260 | 2,090 | 180 | $0.000422 | $0 | $0.000422 |
| T3 | 520 | 2,350 | 180 | $0.000461 | $0 | $0.000461 |
| T4 | 780 | 2,610 | 180 | $0.000500 | $0 | $0.000500 |
| T5 | 780* | 2,610 | 180 | $0.000500 | $0 | $0.000500 |
| T6 | 780* | 2,610 | 180 | $0.000500 | $0 | $0.000500 |
| T7 | 780* | 2,610 | 180 | $0.000500 | $0 | $0.000500 |

*Last 3: history = min(T−1, 3) × 260. Từ T4 trở đi cố định 780 tokens.

Công thức minh họa T1: input = 500 + 0 + 1,250 + 80 = 1,830; cost = (1,830 × 0.15 + 180 × 0.60) / 1,000,000 = $0.000383
Công thức minh họa T4: input = 500 + 780 + 1,250 + 80 = 2,610; cost = (2,610 × 0.15 + 180 × 0.60) / 1,000,000 = $0.000500

**Cost per conversation — từng intent:**

| Intent | Scenario A (4 turns) | Scenario B (7 turns) | Ghi chú |
|---|---|---|---|
| Guide | $0.001764 | $0.003263 | Web OFF, GPT-4o-mini |
| Visa | $0.001764 | $0.003263 | Web OFF (Budget Bot tắt hết) |
| Weather | $0.001764 | $0.003263 | Web OFF |
| Booking/Complaint | $0 | $0 | Handoff — $0 LLM |

*Visa và Guide giống nhau vì Budget Bot tắt web search toàn bộ.*

**Weighted average cost per conversation:**

```text
Scenario A:
avg_cost_A = 50% × $0.001764 + 25% × $0.001764 + 10% × $0.001764 + 15% × $0
           = 85% × $0.001764
           = $0.001499 / conversation

Scenario B:
avg_cost_B = 30% × $0.003263 + 15% × $0.003263 + 10% × $0.003263 + 45% × $0
           = 55% × $0.003263
           = $0.001795 / conversation
```

| Item | Scenario A (4 turns) | Scenario B (7 turns) |
|---|---|---|
| Cost / conversation (avg) | $0.001499 | $0.001795 |
| Monthly cost | $13.49 | $64.62 |
| Human baseline | $4,500 | $18,000 |
| **Rẻ hơn human** | **334×** | **279×** |
| **Savings %** | **99.7%** | **99.6%** |

**Sanity check**:

```text
Cost/conv $0.0015–$0.0018 hợp lý cho cheap model + no web search — đây là mức "lý thuyết tối thiểu".
Monthly A $13.49 và Monthly B $64.62 — nhìn có vẻ quá rẻ nhưng đúng: GPT-4o-mini cực rẻ,
web OFF, history short → tổng token per turn thấp.
Scenario B đắt hơn Scenario A khoảng 4.8× (64.62/13.49) dù volume tăng 4× và turns dài hơn 1.75×
→ hợp lý vì Booking/Complaint 45% ở Scenario B = $0, kéo average down.
Cảnh báo: $0 risk không có nghĩa là rủi ro chất lượng bằng 0 — visa info outdated là real risk.
```

---

### Config 2 — Premium Concierge

**Config parameters:** Claude Sonnet 4.6 ($3.00/$15.00 per 1M) · Web ON selective (Visa + Weather, mọi turn) · History Full · Classifier keyword ($0)

**Bảng cost per turn — Visa intent (web ON every turn, Full history):**

| Turn | History tokens | Input total | Output | Cost model | Cost web | Total/turn |
|---|---|---|---|---|---|---|
| T1 | 0 | 2,630 | 180 | $0.010590 | $0.005 | $0.015590 |
| T2 | 260 | 2,890 | 180 | $0.011370 | $0.005 | $0.016370 |
| T3 | 520 | 3,150 | 180 | $0.012150 | $0.005 | $0.017150 |
| T4 | 780 | 3,410 | 180 | $0.012930 | $0.005 | $0.017930 |
| T5 | 1,040 | 3,670 | 180 | $0.013710 | $0.005 | $0.018710 |
| T6 | 1,300 | 3,930 | 180 | $0.014490 | $0.005 | $0.019490 |
| T7 | 1,560 | 4,190 | 180 | $0.015270 | $0.005 | $0.020270 |

Full history: history = (T−1) × 260. Input (web ON) = 500 + history + 1,250 + 800 + 80.
Công thức T7: input = 500 + 1,560 + 1,250 + 800 + 80 = 4,190; cost_model = (4,190×3.00 + 180×15.00)/1M = $0.015270

**Cost per conversation — từng intent:**

| Intent | Scenario A (4 turns) | Scenario B (7 turns) | Ghi chú |
|---|---|---|---|
| Guide | $0.037440 | $0.073710 | Web OFF, Sonnet |
| Visa | $0.067040 | $0.125510 | Web ON mọi turn, Sonnet |
| Weather | $0.067040 | $0.125510 | Web ON mọi turn, Sonnet |
| Booking/Complaint | $0 | $0 | Handoff |

**Weighted average cost per conversation:**

```text
Scenario A:
avg_cost_A = 50% × $0.037440 + 25% × $0.067040 + 10% × $0.067040 + 15% × $0
           = $0.018720 + $0.016760 + $0.006704
           = $0.042184 / conversation

Scenario B:
avg_cost_B = 30% × $0.073710 + 15% × $0.125510 + 10% × $0.125510 + 45% × $0
           = $0.022113 + $0.018827 + $0.012551
           = $0.053491 / conversation
```

| Item | Scenario A | Scenario B |
|---|---|---|
| Cost / conversation (avg) | $0.042184 | $0.053491 |
| Monthly cost | $379.66 | $1,925.68 |
| Human baseline | $4,500 | $18,000 |
| **Rẻ hơn human** | **11.8×** | **9.3×** |
| **Savings %** | **91.6%** | **89.3%** |

**Sanity check**:

```text
Cost/conv $0.042–$0.053 hợp lý cho Sonnet (strong model) + web ON + Full history —
đây là config cao cấp nhất. So với Budget Bot: đắt gấp ~28× cho Scenario A, ~30× cho Scenario B.
Monthly B $1,925 vẫn rẻ hơn human $18,000 khoảng 9.3× — justify được cho khách VIP.
Lưu ý: Visa conv 7 turns = $0.1255 → mỗi khách hỏi visa kỹ = $0.13 → nếu 15% conv trong
Scenario B là visa → impact đáng kể.
```

---

### Config 3 — Smart Mix

**Config parameters:**
- Guide/Weather response: GPT-4o-mini ($0.15/$0.60 per 1M)
- Visa response: Claude Haiku 4.5 ($1.00/$5.00 per 1M)
- Web: ON selective (Visa + Weather, mọi turn của 2 intent này)
- History: Last 5
- Classifier: keyword ($0)

**Bảng cost per turn — Visa intent (web ON, Last 5, Claude Haiku 4.5):**

| Turn | History tokens | Input total | Output | Cost model | Cost web | Total/turn |
|---|---|---|---|---|---|---|
| T1 | 0 | 2,630 | 180 | $0.003530 | $0.005 | $0.008530 |
| T2 | 260 | 2,890 | 180 | $0.003790 | $0.005 | $0.008790 |
| T3 | 520 | 3,150 | 180 | $0.004050 | $0.005 | $0.009050 |
| T4 | 780 | 3,410 | 180 | $0.004310 | $0.005 | $0.009310 |
| T5 | 1,040 | 3,670 | 180 | $0.004570 | $0.005 | $0.009570 |
| T6 | 1,300 | 3,930 | 180 | $0.004830 | $0.005 | $0.009830 |
| T7 | 1,300* | 3,930 | 180 | $0.004830 | $0.005 | $0.009830 |

*Last 5: history = min(T−1, 5) × 260. T6 trở đi cố định 1,300 tokens.

**Bảng cost per turn — Weather intent (web ON, Last 5, GPT-4o-mini):**

| Turn | History tokens | Input total | Output | Cost model | Cost web | Total/turn |
|---|---|---|---|---|---|---|
| T1 | 0 | 2,630 | 180 | $0.000503 | $0.005 | $0.005503 |
| T2 | 260 | 2,890 | 180 | $0.000542 | $0.005 | $0.005542 |
| T3 | 520 | 3,150 | 180 | $0.000581 | $0.005 | $0.005581 |
| T4 | 780 | 3,410 | 180 | $0.000620 | $0.005 | $0.005620 |
| T5 | 1,040 | 3,670 | 180 | $0.000659 | $0.005 | $0.005659 |
| T6 | 1,300 | 3,930 | 180 | $0.000698 | $0.005 | $0.005698 |
| T7 | 1,300* | 3,930 | 180 | $0.000698 | $0.005 | $0.005698 |

**Cost per conversation — từng intent:**

| Intent | Scenario A (4 turns) | Scenario B (7 turns) | Model dùng |
|---|---|---|---|
| Guide | $0.001764 | $0.003458 | GPT-4o-mini, web OFF |
| Visa | $0.035680 | $0.064910 | Haiku 4.5, web ON |
| Weather | $0.022244 | $0.038898 | GPT-4o-mini, web ON |
| Booking/Complaint | $0 | $0 | Handoff |

**Weighted average cost per conversation:**

```text
Scenario A:
avg_cost_A = 50% × $0.001764 + 25% × $0.035680 + 10% × $0.022244 + 15% × $0
           = $0.000882 + $0.008920 + $0.002224
           = $0.012026 / conversation

Scenario B:
avg_cost_B = 30% × $0.003458 + 15% × $0.064910 + 10% × $0.038898 + 45% × $0
           = $0.001037 + $0.009737 + $0.003890
           = $0.014664 / conversation
```

| Item | Scenario A | Scenario B |
|---|---|---|
| Cost / conversation (avg) | $0.012026 | $0.014664 |
| Monthly cost | $108.23 | $527.90 |
| Human baseline | $4,500 | $18,000 |
| **Rẻ hơn human** | **41.6×** | **34.1×** |
| **Savings %** | **97.6%** | **97.1%** |

**Sanity check**:

```text
Cost/conv $0.012–$0.015 hợp lý — nằm giữa Budget ($0.0015) và Premium ($0.042–$0.053).
Visa conv là khoản tốn nhất ($0.036 và $0.065) vì Haiku mid model + web search. Đây
đúng là trade-off smart mix: trả thêm cho accuracy ở intent nhạy cảm, tiết kiệm ở phần còn lại.
Scenario B đắt hơn Scenario A khoảng 4.9× dù volume tăng 4× — lý do tương tự: Booking
35% = $0 kéo average down mạnh ở Scenario B.
```

---

### Config 4 (optional)

**Config parameters:** Gemini 2.5 Flash-Lite ($0.10/$0.40 per 1M) · Web ON selective (Visa + Weather) · History Last 5 · Classifier keyword ($0)

**Cost per conversation — ước tính nhanh:**

Guide 4 turns (web OFF, Last 5): input thấp nhất (~$0.000250/turn average) → $0.001150/conv
Visa 4 turns (web ON): model rẻ hơn GPT-4o-mini + Haiku → khoảng $0.021000/conv  
Weather 4 turns (web ON): khoảng $0.022000/conv (web cost là phần lớn)

```text
avg_cost_A ≈ 50%×$0.001150 + 25%×$0.021000 + 10%×$0.022000 + 15%×$0
           ≈ $0.000575 + $0.005250 + $0.002200
           ≈ $0.008025 / conversation

Monthly A ≈ $0.008025 × 9,000 ≈ $72.23
Monthly B ≈ (estimate) $0.009600 × 36,000 ≈ $345.60
```

| Item | Scenario A | Scenario B |
|---|---|---|
| Cost / conversation (avg) | ~$0.008025 | ~$0.009600 |
| Monthly cost | ~$72.23 | ~$345.60 |
| **Rẻ hơn human** | **~62×** | **~52×** |
| **Savings %** | **~98.4%** | **~98.1%** |

*Config 4 đáng chú ý: rẻ hơn Smart Mix nhờ Gemini Flash-Lite, vẫn có web search cho visa/weather.
Tradeoff: Gemini Flash-Lite quality thấp hơn Haiku 4.5 cho visa accuracy.*

---

## Quality + Speed estimate (qualitative)

Mỗi config — estimate Low / Medium / High. Không có công cụ đo chính xác trong lab, ước tính dựa trên model tier + web search + history.

| Config | Quality (Low/Med/High) | Speed (Low/Med/High) | Lý do |
|---|---|---|---|
| 1: Budget Bot | Low–Med | High | GPT-4o-mini nhanh (~200ms), web OFF ít latency; risk visa outdated kéo quality xuống |
| 2: Premium Concierge | High | Low–Med | Sonnet strong quality; web ON + full context dài → +2–3s latency mỗi turn |
| 3: Smart Mix | Med–High | Med | Haiku cho visa đủ chính xác; GPT-4o-mini cho FAQ nhanh; web ON selective thêm ~1s |
| 4: Lean & Fresh | Med | High | Gemini Flash-Lite rất nhanh; web ON bù visa freshness; quality hơi thấp hơn Smart Mix |

**Hướng dẫn ước tính**:

- **Quality**: Cheap model → Low (70%). Strong model → High (88%). Web search bật → Quality tăng vì info real-time. History Full → Quality tốt hơn ở conversation dài.
- **Speed**: Cheap model thường nhanh (~200ms). Strong model chậm hơn (~1–3s). Web search bật → +1–2s.

---

## Bảng kiểm trước khi sang file tiếp theo

- [x] Tất cả ≥3 configs đã có cost/conv + monthly cho cả 2 scenarios
- [x] Đã so sánh từng config với human baseline ($0.50/conv)
- [x] Có quality + speed estimate cho mỗi config
- [x] Đã sanity check — không có số "quá lạ" (cost range $0.0015–$0.053/conv, tất cả hợp lý)

⚑ **Checkpoint 11:00**: ≥1 config đã tính cost xong &nbsp; · &nbsp; ⚑ **Checkpoint 11:20**: tất cả configs đã tính cost xong cho cả 2 scenarios.

Xong → mở `04-comparison-table.md`.
