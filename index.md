# Chính sách quyền riêng tư — Asuna Happy Tool

Cập nhật lần cuối: 14/12/2026

Asuna Happy Tool hỗ trợ người dùng làm việc với Rikkei LMS và các tính năng có License Key.

## Dữ liệu được xử lý

- License Key, installation ID ngẫu nhiên và nhãn thiết bị chung được gửi đến License Server để kích hoạt/xác minh/hủy kích hoạt License.
- Cài đặt tiện ích và trạng thái License được lưu cục bộ trong Chrome.
- Gemini API Key do người dùng nhập chỉ được dùng để gọi Google Gemini.
- Dữ liệu LMS, gồm token/cookie truy cập và thông tin học viên, chỉ được dùng để tương tác với Rikkei LMS.

## Dữ liệu không gửi đến License Server

Asuna Happy Tool không gửi Gemini API Key, token LMS, cookie LMS, email hoặc thông tin sinh viên đến License Server. License Server không dùng hardware fingerprinting.

## Lưu trữ và bảo mật

License Server lưu hash của License Key để xác thực. Khi quản trị viên bật tính năng vault, key gốc được mã hóa AES-256-GCM bằng khóa chỉ có trên Worker; key không lưu nguyên văn trong cơ sở dữ liệu.

## Chia sẻ dữ liệu

Chúng tôi không bán dữ liệu người dùng. Dữ liệu chỉ được gửi đến LMS, Google Gemini hoặc License Server đúng theo mục đích nêu trên và theo thao tác của người dùng.

## Liên hệ

dungvyvp2007@gmail.com
