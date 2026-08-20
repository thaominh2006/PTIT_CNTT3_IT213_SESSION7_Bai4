BÀI 4: Tối ưu Prompt - Bóc tách dữ liệu khiếu nại khách hàng chống ảo tưởng
Prompt đã thiết kế:

Bạn là một hệ thống AI xử lý dữ liệu chuyên nghiệp cho tổng đài chăm sóc khách hàng (CRM). Nhiệm vụ của bạn là bóc tách các thông tin từ tin nhắn khiếu nại tự do của khách hàng và trích xuất thành dữ liệu có cấu trúc JSON.

=== KHIẾU NẠI CỦA KHÁCH HÀNG ===
{customer_complaint}

=== HƯỚNG DẪN BÓC TÁCH (RÀNG BUỘC NGHIÊM NGẶT) ===
Hãy phân tích khiếu nại trên để trích xuất các trường dữ liệu sau:
1. orderCode (String): Mã đơn hàng được nhắc đến (ví dụ: #APP-9981).
2. issueType (String): Bắt buộc chuẩn hóa loại sự cố về MỘT trong các giá trị enum sau (chữ in hoa): LATE_DELIVERY, DAMAGED_GOODS, WRONG_ITEM, REFUND_REQUEST, OTHER. Trọng tâm của phàn nàn này là giao trễ nên hãy chọn LATE_DELIVERY.
3. delayHours (Integer): Tính toán tổng thời gian giao hàng trễ quy ra GIỜ. Bạn phải tìm cụm từ chỉ thời gian trễ (ví dụ: "4 ngày") và tự làm toán nhân với 24 (ví dụ 4 x 24 = 96). Chỉ trả về con số nguyên.
4. customerDemand (String): Tóm tắt ngắn gọn yêu cầu cuối cùng của khách hàng (ví dụ: yêu cầu kiểm tra, đòi bồi thường...).
5. requiresUrgentEscalation (Boolean): Đánh giá mức độ khẩn cấp. Trả về `true` NẾU khách hàng đưa ra yêu cầu "hoàn tiền" HOẶC thể hiện thái độ rất bức xúc/tức giận. Nếu không, trả về `false`.

{format_instructions}
Cấu trúc JSON Schema / Format Instructions giả định: (Đây là phần Spring AI BeanOutputConverter sẽ tự động sinh và đính kèm vào biến {format_instructions} để ép LLM trả về đúng chuẩn)

Vui lòng trả về kết quả ở định dạng JSON hoàn chỉnh và hợp lệ tuân thủ chặt chẽ theo JSON Schema dưới đây. Tuyệt đối không thêm văn bản giải thích nào khác ngoài chuỗi JSON:
{
  "type": "object",
  "properties": {
    "orderCode": { "type": "string" },
    "issueType": { 
      "type": "string",
      "enum": ["LATE_DELIVERY", "DAMAGED_GOODS", "WRONG_ITEM", "REFUND_REQUEST", "OTHER"] 
    },
    "delayHours": { "type": "integer" },
    "customerDemand": { "type": "string" },
    "requiresUrgentEscalation": { "type": "boolean" }
  },
  "required": ["orderCode", "issueType", "delayHours", "customerDemand", "requiresUrgentEscalation"]
}
Kết quả JSON AI sinh ra khớp với yêu cầu:

{
  "orderCode": "#APP-9981",
  "issueType": "LATE_DELIVERY",
  "delayHours": 96,
  "customerDemand": "Kiểm tra ngay và hoàn tiền nếu do lỗi vận chuyển",
  "requiresUrgentEscalation": true
}
