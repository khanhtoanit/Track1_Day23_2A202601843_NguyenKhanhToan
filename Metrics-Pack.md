# ResidentGPT — Metrics Pack (Track 1 · Day 23)

> Học viên: 2A202601843 — Nguyễn Khánh Toàn
> Bài làm cá nhân trên dự án ResidentGPT (chạy solo, đóng cả vai trò các thành viên PM team để tự phản biện qua từng phase).

---

## 00 — Phạm vi

**Dự án:** ResidentGPT — trợ lý AI giải đáp nội quy cho cư dân, đồng thời là nền tảng SaaS multi-tenant giúp đơn vị quản lý vận hành xây knowledge base cho từng toà nhà/dự án.

**Persona:** Cư dân đang sinh sống trong một toà nhà/dự án được đơn vị quản lý vận hành cấu hình trên ResidentGPT. (Không chọn persona "nhân viên BQL" vì use case đó là công cụ nội bộ hỗ trợ vận hành, còn use case cư dân mới là nơi core value "trả lời nội quy có trích dẫn, không phải chờ người" của sản phẩm thể hiện rõ nhất.)

**Core job:** "Tôi vừa gặp một tình huống cụ thể trong toà nhà (muốn nuôi thú cưng, tổ chức tiệc ở khu sinh hoạt chung, bị nhắc gửi xe sai chỗ, thắc mắc phí phát sinh...) và tôi cần biết ngay quy định áp dụng cho trường hợp của mình — mà không phải gọi điện, xuống văn phòng BQL hoặc chờ nhân viên rảnh để trả lời."

---

## 01 — Core Action Card

### Phân biệt 4 khái niệm

| Khái niệm | Câu hỏi | Trả lời cho ResidentGPT |
|---|---|---|
| Core job | User đang cố hoàn thành việc gì? | Biết chính xác quy định áp dụng cho tình huống của mình, ngay khi cần, không phải chờ người |
| Core action | User làm gì trong sản phẩm để tiến tới giá trị? | Đặt câu hỏi cho chatbot và nhận được câu trả lời khiến họ không cần hỏi lại người thật |
| Core value | User nhận được lợi ích gì? | Tự tin hành động đúng quy định, tiết kiệm thời gian chờ, giảm rủi ro vi phạm/tranh cãi với BQL |
| Core value event | Sự kiện nào chứng minh value đã xảy ra? | `query_resolved` — câu hỏi được giải quyết trọn vẹn qua chatbot |

**Vì sao "đặt câu hỏi" (raw) không đủ:** cư dân gõ câu hỏi mới chỉ là thao tác giao diện. AI trả lời ra một đoạn text cũng mới là *output hệ thống* — chưa chắc đúng, chưa chắc có nguồn, chưa chắc cư dân tin. Value chỉ thật sự xảy ra khi câu trả lời đủ tốt để cư dân **không cần tạo ticket hỏi người** sau đó. Đó là lý do core action được định nghĩa gộp cả hành vi lẫn kết quả, giống mẫu "Thêm và hoàn thành một nhiệm vụ" trong bài.

### Core Action Card

| Thành phần | Câu trả lời của nhóm |
|---|---|
| Target user | Cư dân đã được liên kết với một căn hộ/unit trong một toà nhà đã bật ResidentGPT |
| Core job | Biết ngay quy định áp dụng cho một tình huống cụ thể vừa phát sinh trong đời sống chung cư |
| Core action | Cư dân đặt câu hỏi cho chatbot và nhận được câu trả lời **resolved** — có trích dẫn nguồn hợp lệ và không dẫn tới việc phải tạo ticket hỏi người sau đó |
| Object | Một câu hỏi / phiên hội thoại (`conversation`) gắn với một chủ đề nội quy hoặc tiện ích cụ thể |
| Preconditions | Cư dân đã có tài khoản gắn với building; toà nhà đó đã có ít nhất một phần tài liệu nội quy được BQL upload và index vào knowledge base |
| Completion rule | Hệ thống trả lời kèm ≥1 trích dẫn nguồn hợp lệ, **và** trong 24 giờ sau đó không có ticket nào được tạo có liên kết tới cùng `conversation_id` |
| Core value | Cư dân biết chính xác quy định áp dụng cho mình mà không phải chờ người, giảm nguy cơ vi phạm hoặc tranh cãi với BQL |
| Evidence of value | Không phát sinh ticket theo sau (self-resolved); cộng thêm tín hiệu phụ là feedback "hữu ích" nếu cư dân chủ động đánh giá |
| Candidate event | `query_resolved` (event được gán bởi job đối chiếu bất đồng bộ, dựa trên `chat_answer_delivered` + việc có/không có `ticket_created_from_chat` theo sau) |

### Tự kiểm 5 tiêu chí

| # | Tiêu chí | Đạt? | Lý do |
|---|---|---|---|
| 1 | Gần core value | ✅ | `query_resolved` gần như đồng nhất với việc cư dân "biết đúng quy định mà không cần chờ người" — đúng định nghĩa core value |
| 2 | Có thể lặp lại | ✅ | Mỗi tình huống mới trong đời sống chung cư (đổi xe, sửa nhà, tổ chức tiệc, khiếu nại...) tạo ra một lượt hỏi mới, độc lập |
| 3 | Có thể quan sát | ✅ | Hệ thống log được câu hỏi, câu trả lời, citation, và có/không có ticket theo sau — đủ dữ liệu để xác định resolved |
| 4 | Có ý nghĩa | ✅ | Tỷ lệ resolved tăng thật sự nghĩa là sản phẩm tốt hơn: knowledge base đầy đủ hơn, retrieval chính xác hơn, ít phải phiền BQL hơn |
| 5 | Có thể tác động | ✅ | Team cải thiện được: chất lượng index tài liệu, prompt/retrieval của RAG, độ phủ nội quy theo từng toà nhà |

**Kết quả:** 5/5 — qua Gate 1.

**Vì sao không phải "mở app" hay "hỏi AI":** cả hai đều là thao tác không đảm bảo value — cư dân có thể mở app rồi thoát ra, hoặc hỏi AI nhưng nhận câu trả lời sai/không đủ rồi vẫn phải gọi điện BQL. Chỉ khi câu hỏi được *resolved thật sự* (không phải tạo ticket theo sau) mới chứng minh được giá trị cốt lõi của ResidentGPT: thay thế được việc chờ người trả lời.

---

## 02 — Action Nature Card + kết luận cadence

### Action Nature Card

| Thành phần | Câu trả lời |
|---|---|
| Actor | Một cư dân cụ thể, gắn với 1 unit/tài khoản (cá nhân, không phải cấp hộ gia đình hay building) |
| Intent | Nhu cầu tra cứu phát sinh từ một tình huống cụ thể trong đời sống chung cư — không phải nhu cầu "học" hay "khám phá" liên tục |
| Trigger | Chủ yếu là **sự kiện bên ngoài đời thực** kích hoạt (external event-driven): nhận thông báo/nhắc nhở từ BQL, chuẩn bị làm việc gì cần biết luật (nuôi thú cưng, sửa nhà, tổ chức sự kiện), hoặc phát sinh tranh cãi/thắc mắc phí. Ít khi user chủ động "mở app để đọc nội quy cho vui" |
| Effort | Thấp — gõ một câu hỏi tự nhiên, mất vài chục giây tới vài phút |
| Value timing | Gần như tức thời (immediate) nếu câu trả lời đúng và có trích dẫn; nếu sai thì value bị trì hoãn/không xảy ra và cư dân phải tạo ticket |
| State | Lịch sử hội thoại được lưu để tham chiếu lại; nhưng giữa các lần hỏi **không có tiến trình tích lũy rõ ràng** — mỗi câu hỏi gần như độc lập, trừ khi cùng một chủ đề đang được làm rõ dần |
| Dependency | Phụ thuộc nguồn cung tri thức: BQL phải đã upload & index đầy đủ tài liệu nội quy cho toà nhà đó. Không phụ thuộc người dùng khác |
| Repeat condition | Xuất hiện lại khi có **tình huống mới** phát sinh trong đời sống chung cư — tần suất không đều, không theo lịch cố định, khác nhau rất nhiều giữa các cư dân (người mới chuyển vào hỏi nhiều, người ở lâu hỏi thưa) |

### Kết luận cadence

> Đối với **cư dân**, core action **"đặt câu hỏi và nhận câu trả lời resolved"** thường xuất hiện **không đều đặn, theo sự kiện phát sinh trong đời sống chung cư** vì **nhu cầu tra cứu nội quy là phản ứng với một tình huống cụ thể (event-driven), không phải một thói quen lặp lại theo lịch như mở app đọc tin tức**. Do đó, nhịp đo phù hợp là **theo tháng (monthly bracket), không phải daily**, ở cấp **cư dân (per-resident, không gộp theo unit hay building)**.

**Dạng hành vi:** phản ứng theo sự kiện (event-response), có yếu tố tích lũy nhẹ về niềm tin (trust) theo thời gian — không phải habit thường xuyên, không phải progress tuyến tính.

**Vì sao không ép daily:** một cư dân bình thường không có lý do gì để hỏi nội quy mỗi ngày — ép DAU sẽ khiến team tối ưu sai hướng (ví dụ thêm nội dung "mời hỏi thêm" giả tạo) thay vì tối ưu đúng hướng là trả lời chính xác khi tình huống thật sự xảy ra. Ngược lại, tần suất hỏi thấp hơn theo thời gian **có thể là tín hiệu tốt** nếu đi kèm resolved-rate cao và ticket-escalation thấp, vì nghĩa là cư dân đã dần nắm rõ quy định hoặc không còn vướng mắc — tương tự lưu ý "xong việc nhanh hơn có thể tốt hơn dùng lâu hơn" với sản phẩm AI.

**GATE 2:** ✅ Đạt — cadence theo template, có "vì" đứng vững, không mâu thuẫn với dạng hành vi event-response đã chọn.

---

## 03 — Metric System

### Activation metric

- **Start event:** `resident_account_created` — cư dân được BQL thêm vào hệ thống hoặc tự đăng ký bằng mã building
- **Activation event:** `query_resolved` lần đầu tiên (cư dân nhận được ít nhất 1 câu trả lời thật sự resolved — có trích dẫn, không phải tạo ticket theo sau)
- **Time window:** 14 ngày kể từ `resident_account_created` — đủ dài để một tình huống cần tra cứu đầu tiên có cơ hội xảy ra trong đời thực, nhưng vẫn đủ ngắn để phản ánh "trải nghiệm value đầu tiên" thay vì trôi cả tháng

**Vì sao không dùng "đăng nhập" hay "xem hết onboarding":** cả hai không chứng minh cư dân đã chạm được giá trị cốt lõi — họ có thể đăng nhập, lướt qua rồi không bao giờ nhận được câu trả lời hữu ích nào.

### Engagement metric

- **Frequency:** số lần `query_resolved` trên mỗi cư dân trong 1 tháng (khớp nhịp tự nhiên đã kết luận ở Phase 2)
- **Depth:** resolved-rate = `query_resolved` / `chat_query_submitted` trong tháng — thể hiện mỗi lượt hỏi tạo ra bao nhiêu value thật (không chỉ đếm số lượt hỏi thô)

(Không chọn breadth vì use case đang phân tích là một workflow duy nhất — hỏi đáp nội quy — chưa mở rộng sang các tính năng khác của ResidentGPT.)

### North Star Metric

> **Monthly Resolved Residents (MRR-nội quy)** = số cư dân duy nhất mỗi tháng có ít nhất 1 sự kiện `query_resolved`.

- **Unit of value:** 1 cư dân
- **Quality threshold:** đã bake sẵn trong định nghĩa `query_resolved` — câu trả lời phải có ≥1 trích dẫn nguồn hợp lệ **và** không có ticket escalation trong 24h sau đó
- **Frequency:** tháng (monthly), khớp với cadence tự nhiên đã kết luận ở Phase 2

**Vì sao không dùng "số lượt hỏi AI":** đó là số lượng thuần, không có quality threshold — rất dễ bị "game" bằng cách trả lời nhanh nhưng sai, hoặc bằng cách khuyến khích hỏi nhiều câu vụn vặt. NSM phải phản ánh value thật (đã resolved), không phải hoạt động thô.

### Leading indicators (tối đa 3)

| Leading indicator | Vì sao tin nó dự báo được `query_resolved` lặp lại |
|---|---|
| **Citation coverage rate** — % `chat_answer_delivered` có ≥1 trích dẫn hợp lệ | Câu trả lời không có nguồn gần như chắc chắn không được cư dân tin, dẫn tới không resolved — đây là điều kiện cần trực tiếp của core value event |
| **KB coverage per building** — % tài liệu nội quy bắt buộc đã được index (`kb_document_indexed`) trên tổng tài liệu cần có của building đó | Nếu knowledge base thiếu, AI không có gì để trích dẫn dù retrieval có tốt đến đâu — chỉ báo sớm nhất từ phía vận hành (BQL), đi trước hành vi cư dân |
| **Response latency trung bình** | Nếu chatbot trả lời quá chậm, cư dân bỏ ngang hoặc gọi điện BQL thay vì chờ — latency cao là tín hiệu sớm cho việc resolved-rate sẽ giảm dù nội dung câu trả lời đúng |

### Counter-metric (≥1)

> **Escalation rate** = `ticket_created_from_chat` / `chat_answer_delivered` trong cùng khoảng thời gian.

Nếu MRR-nội quy (số cư dân "resolved") tăng nhưng escalation rate cũng tăng, nghĩa là hệ thống đang tự gán `resolved=true` quá dễ dãi (ví dụ ngưỡng đối chiếu ticket bị nới lỏng) trong khi cư dân thực chất vẫn phải hỏi người — core value chưa thật sự xảy ra. Theo dõi song song với **negative feedback rate** (từ `answer_feedback_given`) và **cost per resolved query** (chi phí LLM/mỗi `query_resolved`) để tránh việc tối ưu resolved-rate bằng cách trả lời mơ hồ, chung chung nhưng "nghe có vẻ ổn".

**GATE 3:** ✅ Đạt — activation có start/activation event + window rõ; NSM đúng công thức 3 thành phần; có ≥1 counter-metric.

---

## 04 — Retention Definition (6 thành phần)

| Thành phần | Định nghĩa cho ResidentGPT |
|---|---|
| **Unit** | Cư dân (resident-level), không gộp theo unit/hộ gia đình hay building |
| **Cohort entry** | Thời điểm activation — lần `query_resolved` đầu tiên của cư dân đó. Cohort được nhóm theo **tháng activation** |
| **Return event** | `query_resolved` — đúng bằng core value event, không phải một event yếu hơn như `chat_query_submitted` |
| **Window** | Theo tháng (monthly bracket) — khớp kết luận cadence ở Phase 2; **không dùng D7** vì hành vi này theo sự kiện, không theo tuần |
| **Threshold** | Tối thiểu 1 lần `query_resolved` trong tháng đo — không yêu cầu nhiều lần, vì bản chất mỗi lần hỏi đã tương ứng với một tình huống thật, không phải một tương tác nhỏ lẻ cần lặp nhiều mới có nghĩa |
| **Segment** | Theo **building/dự án** (mỗi toà nhà có mức độ đầy đủ knowledge base khác nhau) và theo **loại cư dân** (chủ sở hữu ở lâu dài vs người thuê ngắn hạn — tần suất phát sinh tình huống cần tra cứu khác nhau rõ rệt, đặc biệt người mới chuyển vào sẽ hỏi nhiều hơn trong 1-2 tháng đầu) |

**Định nghĩa đầy đủ dùng để báo cáo:**

> "M1 retention (nội quy) theo cohort tháng activation: trong số cư dân có `query_resolved` đầu tiên ở tháng T, bao nhiêu % có ít nhất 1 `query_resolved` nữa ở tháng T+1 — tách riêng theo building và theo chủ sở hữu/người thuê."

**So sánh với 3 mốc thay vì số cứng:**
- Natural cycle: so retention tháng T+1 với chính cadence tự nhiên (cư dân có xu hướng phát sinh tình huống mới mỗi 1-2 tháng hay không, dựa trên khảo sát/dữ liệu vận hành thực tế của BQL)
- Đúng segment: so cohort "người thuê mới chuyển vào" với chính nó qua các tháng, không so với "chủ sở hữu lâu năm" — vì nhu cầu tra cứu vốn khác bản chất
- Benchmark category: so với các sản phẩm resident-service/community-app khác (không so với benchmark app mạng xã hội hay app giao dịch có nhịp daily)

**GATE 3 (retention):** ✅ Đạt — đủ 6 thành phần, khớp cadence theo tháng đã kết luận ở Phase 2.

---

## 05 — Product Loop

### Sơ đồ loop (≥2 chu kỳ)

```
Tình huống thật phát sinh trong đời sống chung cư
(vd: muốn nuôi thú cưng, tổ chức tiệc, bị nhắc gửi xe sai chỗ)
        │  (natural trigger)
        ▼
Cư dân hỏi chatbot ResidentGPT
        │  (core action)
        ▼
Nhận câu trả lời có trích dẫn nguồn, không cần gọi BQL
        │  (immediate value = query_resolved)
        ▼
Tăng niềm tin vào chatbot; lịch sử hội thoại được lưu lại
        │  (saved state / investment = trust build-up)
        ▼
Tình huống mới khác phát sinh trong đời sống chung cư
        │  (next natural trigger)
        ▼
Cư dân hỏi chatbot lần nữa — ưu tiên hỏi AI trước khi gọi điện BQL
        │  (core action lặp lại)
        ▼
Tiếp tục resolved → tiếp tục tiết kiệm thời gian, củng cố thói quen
"hỏi ResidentGPT trước, gọi BQL sau" (repeat value)
```

**Loại loop chính:** event-response loop, có thành phần tích luỹ trust dài hạn (gần giống progress loop nhưng "tiến trình" ở đây là niềm tin/thói quen ưu tiên kênh AI, không phải một chỉ số tích luỹ hiển thị cho user).

**Reason to return nếu bỏ notification:** vẫn còn — tình huống thật trong đời sống chung cư (thú cưng, sửa nhà, tổ chức sự kiện, phí phát sinh, tranh cãi hàng xóm...) tự nó liên tục phát sinh và tạo nhu cầu tra cứu, không cần app nhắc. Notification (nếu có sau này, ví dụ thông báo văn bản nội quy mới) chỉ nên đóng vai trò **khuếch đại** — báo cho cư dân biết có quy định mới liên quan đến họ — chứ không phải bịa ra lý do quay lại.

### Metric hypothesis

> Nếu loop này hoạt động, metric **M1 retention (query_resolved)** sẽ thay đổi theo hướng **tăng** trong vòng **2 tháng kể từ khi tăng cường citation coverage và KB coverage cho một nhóm building thí điểm**, vì mỗi lần trải nghiệm `query_resolved` thành công làm tăng niềm tin của cư dân vào chatbot, giảm rào cản tâm lý "hỏi AI trước, gọi BQL sau" ở lần phát sinh tình huống tiếp theo.

**GATE 4 (loop):** ✅ Đạt — loop đủ 2 chu kỳ, hypothesis trỏ thẳng về metric M1 retention đã định nghĩa ở Phase 3/04, không dựa vào streak/badge/notification giả tạo.

---

## 06 — Tracking nhanh

### Bảng 7 core events

| Tên event | Ý nghĩa | Thời điểm ghi nhận | Metric sử dụng |
|---|---|---|---|
| `resident_account_created` | Cư dân được thêm/tự đăng ký vào hệ thống — start event cho activation | Ngay khi tài khoản được tạo thành công trong DB (không phải khi form được submit) | Activation (start event), mẫu số cohort |
| `chat_query_submitted` | Cư dân gửi một câu hỏi cho chatbot — hành vi thô, chưa chứng minh value | Khi request câu hỏi được backend nhận và bắt đầu xử lý | Engagement depth (mẫu số resolved-rate) |
| `chat_answer_delivered` | Hệ thống trả lời xong một câu hỏi, có hoặc không có trích dẫn | Khi response cuối cùng (final, không phải streaming token) được trả về thành công cho client | Leading indicator: citation coverage rate, response latency; mẫu số escalation rate |
| `ticket_created_from_chat` | Cư dân tạo ticket sau khi chatbot không giải quyết được, có liên kết `conversation_id` | Khi ticket thực sự được ghi vào DB (có `ticket_id`), không phải khi bấm nút mở form | Counter-metric: escalation rate; input để tính `query_resolved` |
| `query_resolved` | **Core value event** — câu hỏi được xác nhận giải quyết trọn vẹn | Do job đối chiếu bất đồng bộ ghi ra, đúng 24h sau `chat_answer_delivered`, nếu có ≥1 citation hợp lệ và không có `ticket_created_from_chat` liên kết cùng conversation trong 24h đó | Activation, Engagement frequency, Retention return event, North Star Metric |
| `answer_feedback_given` | Cư dân đánh giá câu trả lời (👍/👎) | Khi cư dân bấm nút feedback trên một câu trả lời cụ thể | Leading indicator chất lượng (phụ); counter-metric negative feedback rate |
| `kb_document_indexed` | Một tài liệu nội quy được BQL upload và index thành công vào knowledge base của building | Khi pipeline indexing hoàn tất và tài liệu có thể được retrieval sử dụng | Leading indicator: KB coverage per building |

*(7 events — nằm trong khoảng 4-8 theo yêu cầu, mỗi event đều map được về ít nhất 1 metric ở Phase 3/04 — không có event "track mọi click".)*

### Acceptance criteria (≥2)

1. **Không ghi trùng khi hoàn tất:** Với mỗi `conversation_id`, `chat_answer_delivered` chỉ được ghi đúng một lần khi câu trả lời cuối cùng (final response, không phải từng token streaming) được trả về thành công. Việc user bấm gửi lại do timeout/lỗi mạng, hoặc reload trang, không tạo thêm event trùng cho cùng một lượt hỏi — hệ thống dedupe theo `request_id` idempotent.
2. **Ticket chỉ ghi khi submit thật:** `ticket_created_from_chat` chỉ được ghi khi ticket thực sự tồn tại trong hệ thống (có `ticket_id` hợp lệ), không ghi khi cư dân mới bấm nút "Tạo ticket" nhưng chưa hoàn tất form.
3. **`query_resolved` là kết luận bất đồng bộ, không phải nhãn tức thời:** Job đối chiếu chạy đúng 24h sau `chat_answer_delivered` cho từng `conversation_id`, không được gán `resolved=true` ngay tại thời điểm trả lời — tránh đếm sai các trường hợp cư dân tạo ticket muộn (ví dụ hỏi buổi tối, hôm sau mới thấy cần xác nhận thêm với BQL).

**GATE 4 (tracking):** ✅ Đạt — 7 events, mọi event map về ≥1 metric; 3 acceptance criteria viết cụ thể theo mẫu (ai/khi nào/không được làm gì).

---

## Phase 5 — Tự soi lỗi

| # | Câu hỏi | Kết quả |
|---|---|---|
| 1 | Core action không phải thao tác giao diện hay output hệ thống? | ✅ — `query_resolved` yêu cầu cả trích dẫn hợp lệ lẫn việc không phát sinh ticket, không dừng ở việc AI "trả lời ra chữ" |
| 2 | Activation không phải "xem hết hướng dẫn" hay "đăng nhập"? | ✅ — activation = `query_resolved` lần đầu, không phải `resident_account_created` hay login |
| 3 | Frequency không cao hơn nhu cầu thật? | ✅ — dùng monthly bracket thay vì DAU/D7, khớp cadence event-driven đã kết luận |
| 4 | Loop có reason to return ngoài notification? | ✅ — tình huống thật trong đời sống chung cư là trigger tự nhiên, notification chỉ khuếch đại |
| 5 | Retention không dùng chung một window cho mọi cadence? | ✅ — chỉ dùng monthly cho use case này, không áp D7 mượn từ sản phẩm khác |
| 6 | Mọi event đều map về một metric? | ✅ — xem cột "Metric sử dụng" ở bảng 06, không có event dư thừa |
| 7 | Metric nào cũng có event để tính nó? | ✅ — activation/engagement/NSM/retention đều dùng `query_resolved`; leading indicators dùng `chat_answer_delivered` và `kb_document_indexed`; counter-metric dùng `ticket_created_from_chat` |

**Revision đã thực hiện trong lúc làm bài:** Ban đầu định chọn core action là "cư dân đặt câu hỏi cho chatbot" (raw), nhưng khi tự chấm 5 tiêu chí thì trượt tiêu chí "có ý nghĩa" — vì số lượt hỏi tăng không chắc là sản phẩm tốt hơn (có thể tăng vì AI trả lời sai liên tục khiến cư dân phải hỏi lại nhiều lần). Đã đổi sang "đặt câu hỏi **và nhận câu trả lời resolved**", đưa quality threshold (citation + không escalation) vào ngay trong completion rule của core action, không chỉ ở NSM — nhờ vậy toàn bộ Phase 3/04/05/06 nhất quán với nhau.

**GATE 5:** ✅ Đạt — 7/7 câu tự soi qua, có ghi rõ 1 revision với lý do.

---

## Tổng kết chuỗi quyết định

```
Core action (query_resolved, không phải "hỏi AI")
   → Nature: event-driven theo tình huống đời sống chung cư, không phải habit hàng ngày
      → Cadence: monthly, cấp cư dân
         → Metric: Activation (query_resolved đầu tiên/14 ngày) · Engagement (frequency + depth/tháng)
            · NSM (Monthly Resolved Residents) · Leading (citation coverage, KB coverage, latency)
            · Counter (escalation rate) · Retention (M1, cohort tháng, unit=cư dân, segment=building & loại cư dân)
               → Loop: tình huống thật → hỏi → resolved → tăng trust → tình huống mới → hỏi lại
                  → Tracking: 7 events, mỗi event map 1 metric, 3 acceptance criteria chống double-count và chống gán resolved sai thời điểm
```

Một chuỗi quyết định có logic — core action đứng vững, cadence từ nature (không từ dashboard), bộ metric và retention tính được, loop là giả thuyết có metric hypothesis, tracking đủ để kiểm chứng.
