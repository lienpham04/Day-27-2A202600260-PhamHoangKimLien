# 00 · User Journey Simulation — Đóng vai Tourist

> **Mục tiêu**: Trước khi tính chi phí, nhóm phải hình dung được khách hàng thật sự hỏi gì, hỏi như thế nào, và 1 conversation thực tế trông ra sao.
>
> **Thời gian**: 8 phút (trong 15 phút phần Setup)

---

## Tại sao phải làm bước này?

Nếu nhóm bắt đầu tính cost mà chưa biết tourist hỏi gì → mọi con số chỉ là lý thuyết. Bước này buộc nhóm "chạm" sản phẩm trước khi mở Excel.

---

## Bước 1 — Mỗi người đóng vai 1 tourist (4 phút)

Tưởng tượng mình là 1 khách du lịch nước ngoài đang plan trip Việt Nam. Bạn vừa mở website công ty du lịch, thấy có chatbot ở góc màn hình. Bạn sẽ hỏi gì?

Trước khi viết, tự hỏi:

- Mình từ đâu đến? Mỹ, Anh, Hàn, Nhật, Úc?
- Đi 1 mình hay đi nhóm? Budget khoảng bao nhiêu?
- Đã biết gì về Việt Nam? Lần đầu đến hay đã đến rồi?
- Mình lo lắng điều gì nhất? (visa, an toàn, ngôn ngữ, thời tiết, ẩm thực, lừa đảo...)

Viết **5–7 câu hỏi bằng tiếng Anh** mình sẽ thật sự gửi cho chatbot. Viết câu hỏi tự nhiên, đúng giọng tourist — không phải đặt câu hỏi "nghe có vẻ technical".

→ Mỗi người viết vào ô dưới (chưa có gì sẵn — đừng nhìn người bên cạnh):

### Tourist #1 — Alex (Tên thành viên: Lien)
Hồ sơ: Người Mỹ, 28 tuổi, đi solo, lần đầu đến Việt Nam, budget $1,500/14 ngày, lo nhất về visa và an toàn thực phẩm.

```text
1. "Do I need a visa to visit Vietnam? I'm from the US and planning a 2-week trip."
2. "What are the must-visit places in northern Vietnam in October?"
3. "Is it safe to eat street food in Hanoi? Any recommendations for a first-timer?"
4. "How do I get from Hanoi to Ha Long Bay? What's the easiest and cheapest way?"
5. "I have a $1,500 budget for 14 days including accommodation. Is that realistic?"
6. "What are the best apps to use for getting around Vietnam — maps, translation, etc.?"
7. "Is English widely spoken in tourist areas? Will I have trouble communicating?"
```

### Tourist #2 — Yuki (Tên thành viên: Minh)
Hồ sơ: Người Nhật, 35 tuổi, đi cùng vợ, lần 2 đến VN, quan tâm thời tiết và lộ trình biển.

```text
1. "What's the weather like in Da Nang and Hoi An in March? Is it beach weather?"
2. "We want a relaxing 5-day beach holiday near Hoi An — can you suggest some good resorts?"
3. "Are there any cultural etiquette tips we should know before visiting ancient temples in Hoi An?"
4. "How far is Hoi An Ancient Town from Da Nang airport? Any shuttle service?"
5. "Can you recommend a 5-day itinerary covering Da Nang, Hoi An, and possibly Hue?"
6. "What traditional Vietnamese dishes are a must-try — especially for someone who loves Japanese food?"
7. "Is the tap water safe to drink, or should we always buy bottled water?"
```

### Tourist #3 — Sarah (Tên thành viên: Hung)
Hồ sơ: Người Úc, 42 tuổi, đi cùng gia đình (2 con 5 và 8 tuổi), lo về y tế và an toàn cho trẻ em.

```text
1. "We're traveling with two young kids aged 5 and 8 — which Vietnamese cities are most family-friendly?"
2. "Do children need the same visa requirements as adults? What documents do I need for them?"
3. "Are there any required vaccinations before visiting Vietnam from Australia?"
4. "What's the best time of year to visit Ho Chi Minh City to avoid heavy rain and flooding?"
5. "Are there theme parks, zoos, or other kid-friendly activities near Ho Chi Minh City?"
6. "How do I handle a medical emergency with kids in Vietnam — are hospitals good in tourist areas?"
```

---

## Bước 2 — Gom lại và phân loại (4 phút)

Cả nhóm chụm vào, gom tất cả câu hỏi lại. Trước khi điền bảng, thảo luận 1 phút:

- Có câu hỏi nào lặp lại giữa các tourist không?
- Có chủ đề nào không ai trong nhóm nghĩ tới ban đầu nhưng quan trọng?
- Câu nào chatbot có thể trả lời được? Câu nào cần chuyển sang nhân viên thật?

5 intent có sẵn (tham khảo `cost-reference-card.md` mục 2):

- **Visa/Policy** — chính sách, thủ tục nhập cảnh
- **Điểm đến/Guide** — gợi ý đi đâu, làm gì, ăn gì
- **Thời tiết/Sự kiện** — info real-time
- **Tour/Booking** — đặt vé, đặt tour, đặt phòng → chuyển sales
- **Khiếu nại** — phàn nàn → chuyển manager

Sau khi gom, điền bảng phân loại:

| # | Câu hỏi (1 dòng) | Intent thuộc loại nào | Cần bao nhiêu lượt chat để xong? | Bot trả lời hay chuyển người? |
|---|---|---|---|---|
| 1 | Do I need a visa? I'm from the US. | Visa/Policy | 3–4 lượt (thể loại visa, thời gian, fee) | ✅ Bot |
| 2 | Must-visit places in northern VN in October | Điểm đến/Guide | 4–5 lượt (gợi ý + lý do + lộ trình) | ✅ Bot |
| 3 | Is street food in Hanoi safe? | Điểm đến/Guide | 2–3 lượt | ✅ Bot |
| 4 | How to get from Hanoi to Ha Long Bay? | Điểm đến/Guide | 3 lượt (phương tiện + giá + thời gian) | ✅ Bot |
| 5 | $1,500 budget for 14 days — realistic? | Điểm đến/Guide | 4 lượt (breakdown chi phí, tips) | ✅ Bot |
| 6 | Weather in Da Nang/Hoi An in March? | Thời tiết/Sự kiện | 2–3 lượt | ✅ Bot (cần real-time) |
| 7 | Suggest 5-day itinerary Da Nang + Hoi An | Điểm đến/Guide | 5–6 lượt (cụ thể từng ngày) | ✅ Bot |
| 8 | We want to book a resort near Hoi An | Tour/Booking | 1 lượt rồi handoff | 🔁 Chuyển sales |
| 9 | Do kids need the same visa? | Visa/Policy | 3 lượt | ✅ Bot |
| 10 | Vaccinations required from Australia? | Visa/Policy | 3 lượt | ✅ Bot |
| 11 | Family-friendly cities for kids 5 & 8 | Điểm đến/Guide | 4 lượt | ✅ Bot |
| 12 | Best time to avoid rain in HCMC? | Thời tiết/Sự kiện | 2 lượt | ✅ Bot (cần real-time) |
| 13 | Kid-friendly activities near HCMC? | Điểm đến/Guide | 3–4 lượt | ✅ Bot |
| 14 | How to handle medical emergency with kids? | Điểm đến/Guide | 3 lượt | ✅ Bot |
| 15 | Book 5-day tour Da Nang + Hoi An + Hue | Tour/Booking | 1 lượt rồi handoff | 🔁 Chuyển sales |

---

## Bước 3 — Rút insight cho nhóm (cuối phần Setup)

Trả lời nhanh 4 câu — sẽ dùng lại ở các bước sau:

**Tổng số câu hỏi nhóm gom được**:

```text
19 câu hỏi (3 tourist × 6–7 câu mỗi người)
```

**Phân bố intent thực tế của nhóm** (% mỗi intent):

```text
Guide:     53%  (8/15 câu phân loại)
Visa:      20%  (3/15 câu — US visa, kids visa, vaccinations)
Weather:   13%  (2/15 câu — Da Nang March, HCMC rain season)
Booking:   13%  (2/15 câu — resort booking, tour booking)
Khiếu nại:  0%  (0/15 — không ai trong nhóm nghĩ đến lúc đóng vai)
```

**Số lượt chat trung bình để xong 1 chủ đề**:

```text
Guide: ~4 lượt (câu hỏi lộ trình / itinerary thường cần clarify thêm)
Visa: ~3 lượt (hỏi rõ điều kiện, fee, thời gian)
Weather: ~2 lượt (nhanh hơn — chỉ cần confirm mùa và nhiệt độ)
Booking: 1 lượt rồi chuyển người — khách nói "tôi muốn đặt" là handoff ngay
Khiếu nại: không xuất hiện trong simulation
```

**Đối chiếu với đề bài** (Scenario A = 4 lượt, Scenario B = 7 lượt):

```text
Hợp lý vì: Guide chiếm đa số, mỗi câu hỏi Guide trung bình 4 lượt → khớp Scenario A.
Scenario B (7 lượt) xuất hiện khi tourist hỏi itinerary chi tiết theo ngày, hoặc
conversation kết hợp nhiều intent (hỏi visa → hỏi điểm đến → hỏi thời tiết → hỏi tour).
Khác: Khiếu nại 0% trong simulation — thực tế có thể cao hơn, đặc biệt mùa cao điểm.
```

**Insight bất ngờ — điều gì nhóm chỉ hiểu sau khi đóng vai?**

```text
1. Tourist thường mix nhiều intent trong 1 conversation: hỏi visa xong hỏi luôn thời tiết
   rồi hỏi luôn gợi ý địa điểm — khiến 1 conversation có thể dài hơn dự đoán.
2. Booking intent rất ngắn — khách chỉ nói "I'd like to book..." là phải handoff ngay,
   không phải conversation dài. Vì vậy % booking cao không đồng nghĩa với cost LLM cao.
3. Visa cho trẻ em và yêu cầu y tế là nhóm câu hỏi nhóm ban đầu không nghĩ đến —
   quan trọng vì thông tin thay đổi theo quốc tịch và chính sách.
```

---

## Bảng kiểm trước khi sang file tiếp theo

- [x] Mỗi người trong nhóm đã viết ≥5 câu hỏi tourist
- [x] Đã gom + phân loại intent cho ≥10 câu (bảng trên — 15 câu)
- [x] Đã có phân bố intent % của nhóm (so với đề bài)
- [x] Có ít nhất 1 insight về cách tourist thật sự dùng chatbot

Xong → mở `01-base-flow.md`.
