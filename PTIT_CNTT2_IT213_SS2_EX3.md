# Đáp Án: Bài 3 — Phân tích Tài chính & Tính toán Chi phí AI

---

## 1. Tính toán chi phí cơ sở hàng ngày và hàng tháng (30 ngày)

### 📊 Thông số tải hệ thống cơ sở mỗi ngày (10,000 hóa đơn/ngày):
* **Tổng Input Tokens/ngày:** $10,000 \times 1,500\text{ tokens} = 15,000,000\text{ tokens} = 15\text{ M tokens}$
* **Tổng Output Tokens/ngày:** $10,000 \times 500\text{ tokens} = 5,000,000\text{ tokens} = 5\text{ M tokens}$

---

### 🔹 Mô hình A (Direct API - DeepSeek Chat)
* **Chi phí Input/ngày:** $15\text{ M tokens} \times \$0.14 = \$2.10$
* **Chi phí Output/ngày:** $5\text{ M tokens} \times \$0.28 = \$1.40$
* **Tổng chi phí/ngày:** $\$2.10 + \$1.40 = \$3.50\text{ / ngày}$
* **Tổng chi phí/tháng (30 ngày):** $\$3.50 \times 30 = \mathbf{\$105.00\text{ / tháng}}$

---

### 🔹 Mô hình B (API Aggregator - OpenRouter gọi Gemini 2.5 Flash)
* **Chi phí Input/ngày:** $15\text{ M tokens} \times \$0.075 = \$1.125$
* **Chi phí Output/ngày:** $5\text{ M tokens} \times \$0.30 = \$1.500$
* **Tổng chi phí/ngày:** $\$1.125 + \$1.500 = \$2.625\text{ / ngày}$
* **Tổng chi phí/tháng (30 ngày):** $\$2.625 \times 30 = \mathbf{\$78.75\text{ / tháng}}$

---

## 2. Tính toán chi phí thực tế của Mô hình B khi có Retry (Tăng 5% Input)

Khi xảy ra lỗi/mất kết nối và cơ chế Retry làm tiêu tốn thêm **$5\%$ tổng số token đầu vào**:

* **Input Tokens sau điều chỉnh:** $15\text{ M tokens} \times (1 + 0.05) = 15.75\text{ M tokens/ngày}$
* **Output Tokens không đổi:** $5\text{ M tokens/ngày}$
* **Chi phí Input thực tế/ngày:** $15.75\text{ M tokens} \times \$0.075 = \$1.18125$
* **Chi phí Output thực tế/ngày:** $5\text{ M tokens} \times \$0.30 = \$1.50000$
* **Tổng chi phí thực tế/ngày:** $\$1.18125 + \$1.50000 = \$2.68125\text{ / ngày}$
* **Tổng chi phí thực tế/tháng (30 ngày):** $\$2.68125 \times 30 = \mathbf{\$80.4375\text{ / tháng}}$

> **Nhận xét:** Ngay cả khi tính thêm chi phí Retry, **Mô hình B vẫn tiết kiệm hơn Mô hình A** khoảng **$23.4\%$** chi phí mỗi tháng (tiết kiệm $\approx \$24.56$/tháng).

---

## 3. Phân tích kiến trúc & Đánh giá yếu tố phi tài chính (Trade-off)

| Tiêu chí | Mô hình A (Direct API - DeepSeek) | Mô hình B (Aggregator - OpenRouter) |
| :--- | :--- | :--- |
| **Vendor Lock-in** | **Cao:** Phụ thuộc hoàn toàn vào hạ tầng, SDK và chính sách của nhà cung cấp DeepSeek. Chuyển đổi mô hình khác đòi hỏi can thiệp cấu hình/mã nguồn. | **Rất thấp:** Tương thích chuẩn OpenAI API. Dễ dàng đổi sang mô hình khác (Claude, OpenAI, Mistral) chỉ bằng việc thay đổi chuỗi tên model trong cấu hình properties. |
| **Độ trễ (Latency)** | **Thấp hơn:** Kết nối trực tiếp từ server ứng dụng đến máy chủ model, không qua trung gian proxy. | **Cao hơn:** Bị cộng thêm mạng trễ (Network Overhead) trung gian qua proxy của OpenRouter trước khi đến cụm máy chủ Google. |
| **SLA & Tính sẵn sàng** | **Phụ thuộc 1 điểm lỗi:** Nếu cụm máy chủ DeepSeek gặp sự cố/quá tải, hệ thống bị gián đoạn hoàn toàn trừ khi tự xây dựng fallback phức tạp. | **Linh hoạt (High Availability):** OpenRouter hỗ trợ tính năng Fallback Routing tự động chuyển tiếp request sang model dự phòng nếu mô hình chính bị lỗi hoặc rate-limit. |
| **Bảo mật & Compliance** | Dữ liệu chỉ qua 1 nhà cung cấp duy nhất, dễ dàng thẩm định compliance (GDPR/Chính sách dữ liệu). | Dữ liệu đi qua bên thứ 3 (OpenRouter) rồi mới đến Google, cần kiểm tra kỹ chính sách Data Retention/Privacy của Aggregator. |

---

## 4. Kết luận & Đề xuất giải pháp lâu dài

* **Lựa chọn khuyến nghị:** **Mô hình B (API Aggregator)** là phương án tối ưu hơn cho dự án dài hạn của R-Logistics:
    1. **Tối ưu chi phí:** Tiết kiệm hơn đáng kể so với Direct API ngay cả khi có phát sinh retry.
    2. **Khả năng mở rộng (Flexibility):** Tránh được Vendor Lock-in, cho phép linh hoạt thử nghiệm và chuyển đổi giữa các mô hình mới nổi trên thị trường mà không cần cấu trúc lại hệ thống.
    3. **Kiến trúc phòng vệ:** Thiết lập cơ chế **Auto-Retry kết hợp Circuit Breaker** tại tầng Spring Boot (`Resilience4j`) để xử lý triệt để tỉ lệ lỗi $0.5\%$ của Aggregator nhằm đảm bảo tính ổn định tuyệt đối cho luồng phân tích hóa đơn.