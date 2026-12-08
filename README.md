# Shopee Pro — Tạo Video AI Shopee

Công cụ tạo kịch bản, storyboard, prompt video review Shopee, lọc ảnh bằng Mắt AI và dựng video AI trực tiếp trên trình duyệt.

## Chạy trên Web (GitHub Pages)
- Mở trực tiếp link GitHub Pages của repository này.
- Dán link Shopee để tự động tách tên sản phẩm, tạo kịch bản voice-over và prompt cho Google Flow / Muse AI.
- Nhập Google AI Studio API Key (lưu ngay trên trình duyệt của bạn) để lọc ảnh sản phẩm và tạo video trực tiếp.

## Chạy đầy đủ tại máy tính (Local Python Server)
Nếu chạy trên máy Windows tại thư mục `E:\Shopee-Pro`:
```bash
py -3 server.py
```
Hoặc mở tệp `Mở Shopee Pro.vbs`. Chế độ local hỗ trợ thêm Selenium (`flow_automation.py`) và đọc trang Shopee trực tiếp.
