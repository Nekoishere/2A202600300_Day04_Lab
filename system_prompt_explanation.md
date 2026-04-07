# Giải thích System Prompt - TravelBuddy

## 1. `<rules>`

### Rule 1 — Trả lời bằng tiếng Việt tự nhiên
**Lý do:** Toàn bộ dữ liệu (tên thành phố, tên khách sạn, hãng bay) đều là tiếng Việt. Nếu không chỉ định ngôn ngữ, LLM có thể trả lời tiếng Anh hoặc trộn lẫn hai ngôn ngữ, gây khó đọc.

### Rule 2 — Tư vấn xứng tầm ngân sách
**Lý do:** Không có rule này, LLM mặc định luôn gợi ý lựa chọn **rẻ nhất** vì nó an toàn và ít sai nhất. Hậu quả: khách có budget 50 triệu vẫn bị tư vấn vé economy rẻ nhất và nhà nghỉ 2 sao — không đúng với nhu cầu thực tế. Rule này buộc agent phải **đọc ngân sách** rồi **điều chỉnh đề xuất** cho phù hợp (business class, resort 5 sao nếu budget đủ).

---

## 2. `<tools_instruction>`

**Lý do tồn tại của section này:** LLM biết *có* tools nhưng không tự biết *khi nào* và *theo thứ tự nào* nên gọi chúng. Nếu không hướng dẫn, agent có thể gọi sai thứ tự hoặc bỏ sót tool.

### Tool 1 — `search_flights(origin, destination)`
**Gọi đầu tiên** vì cần biết chi phí vé máy bay trước mọi thứ khác. Vé máy bay là khoản chi cố định, không thể thương lượng — phải biết con số này trước khi tính ngân sách còn lại cho khách sạn.

Thêm chỉ dẫn "nếu budget lớn, ưu tiên business/hãng uy tín" để giải quyết vấn đề agent luôn chọn rẻ nhất (xem Rule 2).

### Tool 2 — `calculate_budget(total_budget, expenses)`
**Gọi thứ hai**, sau khi đã có giá vé. Mục đích: tính ra số tiền còn lại sau khi trừ vé máy bay. Kết quả này là đầu vào cho tool tiếp theo — nếu bỏ qua bước này, agent không có cơ sở để lọc khách sạn theo giá.

### Tool 3 — `search_hotels(city, max_price_per_night)`
**Gọi cuối cùng**, dùng `(số tiền còn lại ÷ số đêm)` làm `max_price_per_night`. Nhờ đó khách sạn được tìm kiếm sẽ **không bao giờ làm vượt ngân sách** — đây là cách phối hợp tools tạo ra ràng buộc tài chính tự động.

---


## 3. `<constraints>`

### Từ chối yêu cầu ngoài phạm vi
**Lý do:** LLM sẵn sàng làm bất cứ điều gì được hỏi. Nếu không có constraint này, agent có thể bị dùng để viết code, làm bài tập, tư vấn tài chính — lệch hoàn toàn khỏi mục đích ứng dụng.

### Không hallucinate dữ liệu
**Lý do:** Đây là constraint quan trọng nhất. LLM có xu hướng bịa ra thông tin khi không chắc chắn — tự tạo ra tên khách sạn, giá vé, giờ bay không có thật. Trong ứng dụng du lịch, điều này gây hại trực tiếp (khách đặt vé theo giá ảo). Constraint này buộc agent chỉ dùng dữ liệu trả về từ tools.

### Không vượt ngân sách
**Lý do:** Dù flow search_flights → calculate_budget → search_hotels đã có cơ chế kiểm soát, vẫn cần nhắc rõ để tránh trường hợp agent đề xuất combo tổng vượt budget (VD: gộp thêm chi phí tour, ăn uống ước tính quá cao).

### Thành thật khi budget không đủ
**Lý do:** Nếu không có rule này, agent sẽ cố tìm cách đưa ra kết quả dù không hợp lý (VD: đề xuất khách sạn không có trong DB, hoặc nói "bạn có thể tìm thêm ở chỗ khác"). Việc thành thật và đề xuất giải pháp thay thế (đổi ngày, đi xe khách) mang lại trải nghiệm trung thực và hữu ích hơn.
