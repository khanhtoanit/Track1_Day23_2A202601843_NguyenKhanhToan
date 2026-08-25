# Track1_Day23_2A202601843_NguyenKhanhToan

## Thông tin cá nhân + nhóm

- **Học viên:** 2A202601843 — Nguyễn Khánh Toàn
- **Dự án:** ResidentGPT — trợ lý AI giải đáp nội quy cho cư dân, kiêm nền tảng SaaS multi-tenant xây knowledge base cho đơn vị quản lý vận hành toà nhà.
- **Tệp nhóm (Metrics Pack):** [`Metrics-Pack.md`](./Metrics-Pack.md) — chứa đủ 6 mục 00–06 theo cấu trúc bài lab yêu cầu (Core Action Card → Action Nature Card & cadence → Metric System → Retention Definition → Product Loop → Tracking nhanh), cộng phần Phase 5 tự soi lỗi.

## Đóng góp cá nhân

Toàn bộ Metrics Pack do tôi tự thực hiện, gồm:

- Chọn core action **"đặt câu hỏi và nhận câu trả lời resolved"** thay vì raw action "hỏi AI" — sau khi tự chấm 5 tiêu chí và phát hiện raw action trượt tiêu chí "có ý nghĩa" (xem phần revision ở mục Phase 5 trong Metrics-Pack.md).
- Suy ra cadence **event-driven theo tháng** từ bản chất hành vi (Action Nature Card), thay vì mặc định DAU/D7 như các sản phẩm quen thuộc.
- Thiết kế bộ metric đầy đủ: Activation, Engagement (frequency + depth), North Star Metric (Monthly Resolved Residents), 3 leading indicators, counter-metric (escalation rate) — và Retention Definition đủ 6 thành phần khớp với cadence tháng.
- Thiết kế product loop 2 chu kỳ có metric hypothesis trỏ về M1 retention, và bảng tracking 7 events kèm 3 acceptance criteria chống double-count/gán nhãn sai thời điểm cho `query_resolved`.

## Điều tôi mang về áp dụng cho dự án thật

- **`query_resolved` là core value event thật sự, không phải "AI trả lời xong"**: khi triển khai ResidentGPT thật, tôi sẽ thiết kế một job đối chiếu bất đồng bộ (đối chiếu `ticket_created_from_chat` trong 24h) thay vì coi mọi câu trả lời của chatbot là thành công — điều này ảnh hưởng trực tiếp tới cách tôi thiết kế schema event và dashboard đo lường sau này.
- **Không ép DAU cho một sản phẩm vốn theo sự kiện**: tránh sai lầm tối ưu sai hướng (spam gợi ý câu hỏi để tăng lượt dùng hàng ngày) — sẽ dùng monthly cohort retention làm chỉ số chính khi báo cáo cho đội vận hành/khách hàng B2B.
- **Counter-metric (escalation rate) phải theo dõi song song NSM ngay từ đầu**: vì đây là sản phẩm RAG dễ "trông như đúng" (câu trả lời trôi chảy nhưng sai/thiếu nguồn) — nếu chỉ nhìn NSM tăng mà không nhìn escalation rate, rất dễ đánh giá sai chất lượng thật của retrieval/knowledge base.

## AI Support Log

Xem chi tiết tại [`ai-support-log.md`](./ai-support-log.md).
