# AI Support Log

> Học viên: 2A202601843 — Nguyễn Khánh Toàn

## AI đã giúp tôi ở đâu?

- Brainstorm nhiều ứng viên core action khác nhau cho ResidentGPT (đặt câu hỏi, mở app, tạo ticket, xem tài liệu, đánh giá câu trả lời...) trước khi tôi chọn và tự chấm 5 tiêu chí.
- Phản biện lại định nghĩa retention nháp đầu tiên của tôi (ban đầu tôi định dùng D7 vì "quen tay") — AI chỉ ra rằng D7 mâu thuẫn với kết luận cadence event-driven/monthly đã chốt ở Phase 2, buộc tôi quay lại sửa window thành theo tháng.
- Gợi ý cách đặt tên event dạng `object_action` (`chat_query_submitted`, `query_resolved`, `ticket_created_from_chat`...) và cấu trúc acceptance criteria theo mẫu "ai/khi nào/không được ghi trùng khi nào".
- Đóng vai "khách hàng khó tính" để hỏi ngược: "resolved=true gán lúc nào, nếu cư dân tạo ticket muộn sau 2 ngày thì sao?" — câu hỏi này khiến tôi quyết định resolved phải là nhãn bất đồng bộ (24h sau), không gán ngay tại thời điểm trả lời.

## AI sai, hời hợt hoặc đề xuất metric sai nature ở đâu?

- Ở bản nháp đầu, AI đề xuất dùng "số lượt hỏi AI mỗi ngày" làm North Star Metric — đây đúng loại lỗi bài lab cảnh báo: số lượng thuần không có quality threshold, dễ bị game. Tôi đã bác bỏ và tự viết lại NSM theo công thức unit + quality threshold + frequency.
- AI ban đầu đề xuất dùng notification (nhắc cư dân "hỏi thử ResidentGPT") làm reason to return trong product loop — tôi nhận ra đây là nurture bịa ra nhịp quay lại không có thật, không phải nature, nên đã loại bỏ và thay bằng "tình huống thật phát sinh trong đời sống chung cư" làm natural trigger.
- AI có xu hướng đề xuất threshold retention cao (ví dụ ≥3 lần/tháng) mà không giải thích được vì sao — tôi giữ threshold = 1 lần/tháng vì mỗi lần hỏi trong use case này đã tương ứng với một tình huống thật, không phải một tương tác nhỏ lẻ cần lặp nhiều mới có ý nghĩa (khác bản chất với ví dụ habit app trong bài giảng).

## Tôi đã tự sửa hoặc quyết định lại điều gì?

- Tự đổi core action từ "cư dân đặt câu hỏi cho chatbot" (raw) sang "đặt câu hỏi và nhận câu trả lời resolved" — quyết định này là của tôi sau khi tự chấm 5 tiêu chí, không phải AI viết thay.
- Tự quyết định segment retention theo "chủ sở hữu vs người thuê" thay vì chỉ theo building — dựa trên hiểu biết thực tế về vận hành chung cư (người thuê mới chuyển vào có xu hướng hỏi nhiều hơn trong 1-2 tháng đầu), không phải gợi ý từ AI.
- Tự viết metric hypothesis cho product loop và toàn bộ phần rationale/revision ở Phase 5 — theo đúng luật "Không được dùng AI để... viết thay kết luận cadence hay metric hypothesis... viết thay phần rationale và reflection".
