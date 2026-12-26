# Tùng Quay Heo Vĩnh Long | DIAMOND ULTRA 7.6.0

Website giới thiệu dịch vụ heo quay, nhận đặt hàng và các tiện ích khách hàng của Tùng Quay Heo Vĩnh Long.

## Tính năng chính

- Giới thiệu dịch vụ heo quay gia công và heo quay nguyên con.
- Bảng giá tham khảo và biểu mẫu đặt hàng, tạo nội dung gửi qua Zalo.
- Tra cứu đơn hàng đã lưu trên trình duyệt hiện tại.
- Các tiện ích khách hàng: lịch giao hàng, hồ sơ, đánh giá, QR liên hệ, sao lưu dữ liệu và nhiều tiện ích khác.
- **VÉ SỐ 🎫 MUA SẼ TRÚNG**: khóa bằng KEY `cfmqq`, có nút đăng xuất, lưu vé trên thiết bị và mở tìm kiếm kết quả.
- **VÉ SỐ VIETLOTT 🎟 MUA CÀO SẼ TRÚNG**: khóa bằng KEY `cfmqq`, có nút đăng xuất, lưu vé trên thiết bị và mở tìm kiếm kết quả.

## Triển khai lên GitHub Pages

1. Tạo một repository trên GitHub.
2. Đưa `index.html` và `README.md` vào thư mục gốc của repository.
3. Tạo thư mục `.github/workflows/` và đặt workflow `deploy.yml` tại đó.
4. Vào **Settings → Pages → Build and deployment**, chọn **GitHub Actions**.
5. Đẩy (push) các tệp lên nhánh `main`. Workflow sẽ tự động triển khai website.
6. Mở **Actions** để xem trạng thái triển khai. Khi hoàn tất, địa chỉ GitHub Pages sẽ hiển thị trong phần Pages của repository.

## Cấu trúc repository

```text
.
├── index.html
├── README.md
└── .github/
    └── workflows/
        └── deploy.yml
```

## Lưu ý về dữ liệu và bảo mật

- Website là HTML tĩnh, không có máy chủ hoặc cơ sở dữ liệu tập trung.
- Đơn hàng, vé số, hồ sơ và một số dữ liệu tiện ích được lưu trong bộ nhớ trình duyệt của thiết bị; dữ liệu không tự đồng bộ giữa các thiết bị.
- KEY `cfmqq` được kiểm tra bằng JavaScript phía trình duyệt. Đây chỉ là lớp khóa giao diện, không phải xác thực an toàn; người có quyền truy cập mã nguồn có thể xem KEY. Không dùng KEY này để bảo vệ thông tin nhạy cảm.
- Tra cứu kết quả sẽ mở trang tìm kiếm; người dùng cần tự đối chiếu với nguồn công bố chính thức.
- Tên mục “Mua sẽ trúng” không phải cam kết trúng thưởng. Kết quả xổ số mang tính ngẫu nhiên.
- Giá heo quay trên website là giá tham khảo; cửa hàng cần xác nhận trực tiếp.

## Liên hệ

**Tùng Quay Heo Vĩnh Long**  
Điện thoại / Zalo: **0367.574.302**
