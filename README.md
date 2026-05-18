# 📡 An Toàn Mạng Không Dây: Nghiên Cứu Công Cụ MapAccountHijack

**Đồ án môn học:** An toàn mạng không dây & di động  
**Học kỳ - Năm học:** Học kỳ 1 (2025 - 2026)  
**Trường:** Đại học Sư phạm Kỹ thuật TP.HCM (HCMUTE)  
**GVHD:** Th.S Đinh Công Đoan  

---

## 📝 Tổng quan đề tài

Đề tài nghiên cứu và thực nghiệm công cụ **mapAccountHijack** — công cụ khai thác giao thức **Bluetooth MAP (Message Access Profile)** để truy xuất tin nhắn SMS từ thiết bị Android, từ đó phân tích các rủi ro mất an toàn thông tin trong môi trường mạng không dây và đề xuất giải pháp phòng chống.

### Nội dung nghiên cứu:
* **Lý thuyết nền tảng:** Tổng quan mạng không dây (WPAN), kiến trúc giao thức Bluetooth (IEEE 802.15.1), cơ chế bảo mật và quy trình ghép nối (Pairing).
* **Phân tích công cụ:** Kiến trúc, nguyên lý hoạt động và phạm vi khai thác của mapAccountHijack (Reconnaissance → OBEX Session → Data Exfiltration).
* **Thực nghiệm 3 kịch bản:** 1. Truy xuất toàn bộ SMS từ thiết bị Android qua Bluetooth MAP.  
  2. Khai thác số điện thoại từ SMS bị lộ để minh họa tấn công xã hội (Social Engineering).  
  3. Giám sát và tổng hợp tập trung dữ liệu SMS bị lộ.
* **Giải pháp phòng chống:** Tắt Bluetooth khi không dùng, cấu hình bảo mật Bluetooth, hạn chế quyền MAP profile, cảnh giác với mã OTP/2FA gửi qua SMS.

---

## 🛠️ Công cụ & Môi trường nghiên cứu

* **Hệ điều hành:** Kali Linux
* **Công cụ chính:** mapAccountHijack
* **Giao thức nghiên cứu:** Bluetooth MAP (Message Access Profile), OBEX, BLE

---

## 📁 Cấu trúc thư mục

```text
wireless-security-research/
└── docs/
    └── report.pdf      # Báo cáo nghiên cứu đầy đủ