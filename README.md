# 📡 Wireless Security Research: MapAccountHijack Evaluation

**Đồ án/Đề tài môn học:** An toàn mạng không dây & di động  
**Học kỳ - Năm học:** Học kỳ 1 (2025 - 2026) | Năm 3  
**Trường:** Đại học Sư phạm Kỹ thuật TP.HCM (HCMUTE)

---

## 📝 Tổng quan đề tài
Kho lưu trữ này chứa tài liệu nghiên cứu chi tiết và kịch bản thực nghiệm về đề tài **"Tìm hiểu và cài đặt công cụ MapAccountHijack, minh họa ứng dụng trong an toàn mạng không dây"**. 

Mục tiêu chính của đề tài nhằm phân tích các nguy cơ mất an toàn thông tin liên quan đến các cuộc tấn công đánh cắp phiên (Session Hijacking) và chiếm đoạt tài khoản trong môi trường mạng không dây (Wi-Fi), từ đó đề xuất các giải pháp phòng chống và kiểm soát rủi ro hiệu quả cho hệ thống mạng doanh nghiệp và cá nhân.

### Các nội dung nghiên cứu cốt lõi:
- **Cơ chế tấn công mạng không dây:** Nghiên cứu cách thức kẻ tấn công khai thác lỗ hổng cấu hình trong mạng Wi-Fi công cộng hoặc mã hóa yếu để thực hiện nghe lén (Sniffing) và chặn bắt gói tin.
- **Phân tích công cụ MapAccountHijack:** Khảo sát kiến trúc, quy trình cài đặt các thư viện phụ thuộc và nguyên lý hoạt động của công cụ trong việc nhận diện và trích xuất dữ liệu phiên.
- **Xây dựng môi trường thực nghiệm (Lab Setup):** Thiết lập môi trường giả lập an toàn để minh họa từng bước quá trình đánh chặn, phân tích cấu trúc gói tin và tái dựng lại phiên đăng nhập.
- **Giải pháp giảm thiểu rủi ro (Mitigation Strategies):** Đề xuất các phương án cấu hình bảo mật như triển khai giao thức mã hóa mạnh (WPA3), cơ chế xác thực tập trung (802.1X), áp dụng bắt buộc HTTPS/HSTS và sử dụng kênh truyền bảo mật VPN.

## 🛠️ Công nghệ & Môi trường nghiên cứu
- **Hệ điều hành kiểm thử:** Kali Linux / Parrot OS (hoặc môi trường lab chuyên dụng của bạn).
- **Công cụ khảo sát:** MapAccountHijack, Wireshark (phân tích gói tin), Aircrack-ng suite (nếu có dùng để monitor mạng không dây).
- **Nền tảng quản lý:** Git & GitHub.

## 📁 Cấu trúc lưu trữ tài liệu
- `docs/report.pdf`: File báo cáo nghiên cứu chính thức, chứa chi tiết lý thuyết, các bước triển khai phòng lab, hình ảnh minh họa kết quả thực nghiệm và phân tích bảo mật.

## 📊 Tài liệu nghiên cứu chi tiết
Toàn bộ nội dung phân tích kỹ thuật, kịch bản minh họa thực nghiệm và hướng dẫn phòng thủ hệ thống được trình bày chi tiết trong file báo cáo môn học:  
👉 **[Đọc báo cáo nghiên cứu tại đây (docs/report.pdf)](docs/report.pdf)**

---
