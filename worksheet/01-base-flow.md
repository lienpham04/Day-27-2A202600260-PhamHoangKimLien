# 01 · Base Flow + Chốt 3 Knobs

> **Mục tiêu**: Hiểu chatbot hoạt động ra sao ở mức base (không chọn config gì) — và xác định 3 knobs nhóm sẽ tweak ở các bước sau.
>
> **Thời gian**: 7 phút (trong 15 phút phần Setup)

---

## Bước 1 — Đọc base flow trong cost reference card

Mở file `cost-reference-card.md` ở phần **2. Base Flow** — xem flow chatbot mặc định. Đây là cấu trúc mọi config sẽ build dựa trên.

Đọc xong, tự kiểm tra hiểu:

- Khi tourist gửi tin nhắn, AI làm gì đầu tiên?
- 5 intent dẫn đến 5 hành động khác nhau — hành động nào tốn LLM, hành động nào không?
- Sau khi route, AI ráp gì lại để generate response?

Nếu chưa hiểu → quay lại đọc lại 1 lần nữa. Đừng đi tiếp khi còn mơ hồ.

---

## Bước 2 — Vẽ lại flow theo cách hiểu của nhóm

Vẽ flow ra giấy hoặc trên bảng (1 thành viên vẽ, cả nhóm góp ý). Có thể dùng ASCII đơn giản:

```text
Tourist gửi tin nhắn (tiếng Anh)
            │
            ▼
┌─ INTENT CLASSIFIER ──────────────────────────────────────────┐
│  Keyword matching hoặc LLM nhỏ phân loại ý định               │
│  → Visa/Policy | Guide/Destination | Weather/Event           │
│  → Tour/Booking | Complaint                                  │
└────┬──────────────┬──────────┬──────────┬───────────────────┘
     │              │          │          │            │
     ▼              ▼          ▼          ▼            ▼
  Visa/Policy   Guide/Dest  Weather   Booking      Complaint
     │              │          │          │            │
     ▼              ▼          ▼          ▼            ▼
  RAG lookup    RAG lookup  Web search  Handoff     Escalate
  + Web search? (KB đủ)    (real-time)  Sales ($0)  Manager ($0)
     │              │          │
     └──────────────┴──────────┘
                    │
                    ▼
┌─ CONTEXT ASSEMBLY ───────────────────────────────────────────┐
│  System prompt (500 tokens)                                   │
│  + Chat history (Last 3 / Last 5 / Full — tùy config)        │
│  + RAG top-5 chunks (1,250 tokens)                           │
│  + Web search results (800 tokens — nếu bật)                 │
│  + User message (80 tokens)                                  │
└────────────────────────┬─────────────────────────────────────┘
                         │
                         ▼
┌─ RESPONSE GENERATION ────────────────────────────────────────┐
│  Model tạo câu trả lời tiếng Anh cho khách                    │
│  (180 tokens output trung bình)                              │
└──────────────────────────────────────────────────────────────┘
```

**Lưu ý quan trọng nhóm rút ra khi vẽ:**
- Booking + Complaint → handoff ngay → **$0 LLM cost** (chỉ tốn classifier)
- Visa cần web search vì policy thay đổi thường xuyên
- Weather luôn cần web search (real-time by nature)
- Guide dùng RAG là đủ — knowledge base static đã cover tốt
- History được thêm vào mỗi turn → cost tăng dần theo số turn

---

## Bước 3 — Xác định 3 Knobs

3 knobs là 3 quyết định thiết kế nhóm có thể tweak. Mỗi config nhóm thiết kế = 1 bộ chọn tại 3 knobs này.

Trước khi điền vào ô bên dưới, đọc nhanh mục **3. Decision Points** của `cost-reference-card.md`. Sau đó tự hỏi:

- Knob 1 — Model tier: model rẻ và model mạnh chênh bao nhiêu lần? Có thể mix theo intent không?
- Knob 2 — Web search: intent nào *cần* real-time? intent nào không cần?
- Knob 3 — History: 7 lượt chat cuối đắt hay rẻ? Cắt history có rủi ro gì?

### Knob 1 — Model tier

**Câu hỏi:** Chất lượng câu trả lời ở mức nào?

Options:

```text
□ Cheap        (Gemini Flash-Lite / DeepSeek V4 Flash / GPT-4o-mini)
□ Mid          (Gemini Flash / Claude Haiku 4.5)
□ Strong       (DeepSeek V4 Pro / Claude Sonnet 4.6)
□ Premium      (Claude Opus 4.7 / GPT-5.5)
☑ Mix          (model khác nhau cho intent khác nhau — viết rõ bên dưới)
```

**Câu hỏi gợi mở cho nhóm** (trả lời trước khi chọn):

- Mục tiêu chính là chi phí thấp hay chất lượng cao?
- Tourist hỏi câu phức tạp hay đơn giản hơn?
- Có nên dùng cheap cho phân loại + strong cho trả lời không?

```text
Suy nghĩ nhóm:
- Visa và thông tin y tế cần độ chính xác cao → nên dùng model mạnh hơn
- Guide FAQ thường lặp lại, knowledge base đã tốt → model rẻ là đủ
- Weather chỉ cần trình bày dữ liệu web search → model rẻ là đủ
- Nhóm sẽ thử 3 hướng: toàn cheap, toàn strong, và mix theo intent

Chênh lệch giá: GPT-4o-mini ($0.15/$0.60) vs Claude Sonnet ($3/$15) → đắt hơn ~20–25×
Mix strategy: Cheap cho Guide/Weather, Mid (Haiku) cho Visa → balance cost vs accuracy
```

### Knob 2 — Web search

**Câu hỏi:** Có cần thông tin real-time không?

Options:

```text
□ OFF              (chỉ dùng RAG — knowledge base có sẵn)
□ ON selective    (bật cho 1–2 intent cần real-time: visa, weather)
□ ON broad         (bật cho hầu hết intent)
```

**Câu hỏi gợi mở:**

- Visa policy đổi mỗi tháng — RAG có đủ không?
- Weather là thông tin real-time tự nhiên — không có lựa chọn khác đúng không?
- Web search tốn $0.005/call + 800 tokens — bật bừa có lợi không?

```text
Suy nghĩ nhóm:
- OFF: rẻ nhất, nhưng visa info outdated = rủi ro nghiêm trọng (khách bị từ chối nhập cảnh
  vì thông tin sai → mất khách + bad review)
- ON selective (Visa + Weather): thêm $0.005/turn × số turns bật — với 4 turns visa:
  $0.02 thêm/conv → worth it so với rủi ro sai visa
- ON broad: không cần thiết cho Guide (KB tĩnh đủ tốt), bật thêm = lãng phí
- Kết luận: ON selective là sweet spot cho phần lớn scenarios
- Config 1 (Budget) sẽ thử OFF để thấy rõ tradeoff cost vs risk
```

### Knob 3 — History management

**Câu hỏi:** Chatbot cần nhớ bao nhiêu context của conversation?

Options:

```text
□ Last 3 turns        (nhẹ nhất, dễ quên)
□ Last 5 turns        (cân bằng)
□ Full history        (nhớ tất cả, đắt nhất ở conv dài)
□ Summarize every 5   (nâng cao — cần 1 LLM call phụ để tóm tắt)
```

**Câu hỏi gợi mở:**

- Tourist hay nói "tôi đã nói budget là $500 ở turn 1" rồi turn 7 hỏi gợi ý — nếu quên thì sao?
- Scenario A trung bình 4 lượt → full history có tốn nhiều không?
- Scenario B trung bình 7 lượt → mỗi turn thêm 260 tokens — tổng thêm bao nhiêu?

```text
Suy nghĩ nhóm:
- Last 3: Turn 7 sẽ quên Turn 1-4 → tourist hay đề cập budget và destination ở đầu
  → nguy cơ gợi ý sai context, khách khó chịu
- Last 5: đủ cho Scenario A (4 turns), Scenario B (7 turns) mất 2 turns đầu — chấp nhận được
- Full: Scenario B, Turn 7 cộng 6×260 = 1,560 tokens history thêm vào mỗi turn → đắt hơn
  ~$0.005–$0.012/turn tùy model (so với Last 5 chỉ cộng 1,300 tokens max)
- Kết luận: Last 3 cho Budget, Full cho Premium, Last 5 cho Smart Mix
```

---

## Bước 4 — Sơ bộ nhóm muốn thử những combo nào?

Chưa cần quyết định cuối cùng. Chỉ cần phác thảo: nhóm dự định thử ít nhất 3 combo khác nhau. Càng khác nhau, càng dễ thấy tradeoff.

**Combo 1 (định hướng cheap)**:

```text
Model: GPT-4o-mini (cheap, toàn bộ)    Web: OFF    History: Last 3
Đặt tên dự kiến: "Budget Bot"
```

**Combo 2 (định hướng premium)**:

```text
Model: Claude Sonnet 4.6 (strong, toàn bộ)    Web: ON selective (Visa+Weather)    History: Full
Đặt tên dự kiến: "Premium Concierge"
```

**Combo 3 (định hướng balanced / smart mix)**:

```text
Model: GPT-4o-mini cho Guide/Weather, Claude Haiku 4.5 cho Visa    Web: ON selective    History: Last 5
Đặt tên dự kiến: "Smart Mix"
```

**Combo 4** (optional — nếu nhóm có ý tưởng khác):

```text
Model: Gemini Flash-Lite (toàn bộ)    Web: ON selective    History: Last 5
Đặt tên dự kiến: "Lean & Fresh" — thử provider khác để so sánh
```

---

## Bảng kiểm trước khi sang file tiếp theo

- [x] Đã vẽ flow base có đủ 4 bước (Intent → Route → Context → Response)
- [x] Hiểu Booking + Khiếu nại = $0 LLM cost (chuyển con người)
- [x] Đã phác thảo ≥3 combo khác nhau (chưa cần chi tiết)
- [x] Nhóm đồng thuận về hướng đi mỗi combo

Xong → 10:25 chuyển sang **Main phase**. Mở `02-config-design.md`.
