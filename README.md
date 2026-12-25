# Tùng Quay Heo 2027 — DIAMOND ULTRA 7.6.0

Website giới thiệu dịch vụ heo quay, nhận yêu cầu đặt hàng và cung cấp các tiện ích dành cho khách hàng.

## Chạy website

Đây là website HTML tĩnh. Mở `index.html` bằng trình duyệt hoặc triển khai lên dịch vụ hosting tĩnh như GitHub Pages.

## Triển khai lên GitHub Pages

1. Tạo một repository GitHub.
2. Tải toàn bộ nội dung gói website lên nhánh `main`, bảo đảm `index.html` nằm ở thư mục gốc.
3. Vào **Settings → Pages**.
4. Ở phần **Build and deployment**, chọn **GitHub Actions** nếu chưa được chọn.
5. Đẩy file workflow `.github/workflows/deploy.yml` lên repository. Mỗi lần cập nhật nhánh `main`, GitHub Actions sẽ triển khai website.
6. Mở đường dẫn GitHub Pages được hiển thị trong **Settings → Pages**.

## Nội dung chính

- Trang giới thiệu Tùng Quay Heo Vĩnh Long, dịch vụ và bảng giá tham khảo.
- Biểu mẫu gửi yêu cầu đặt heo quay qua Zalo.
- Tra cứu đơn đã lưu trên trình duyệt hiện tại.
- Tiện ích khách hàng, lịch giao hàng trên thiết bị, hồ sơ, đánh giá, QR và sao lưu dữ liệu cá nhân.
- Mục ghi nhớ vé số đã mua và liên kết tra cứu kết quả bên ngoài; website không bán vé và không bảo đảm trúng thưởng.
- Khu vực điều hành nội dung với tên người quản lý hiển thị là **Giám Đốc**.

## Thông tin liên hệ hiển thị trên website

- Điện thoại/Zalo: **0367.574.302**
- Địa chỉ: **Ấp Tân An, Xã Tân Thành Bình, Tỉnh Vĩnh Long**

## Lưu ý về dữ liệu và tính năng trực tuyến

Phiên bản hiện tại là website HTML tĩnh, không kèm máy chủ hoặc cơ sở dữ liệu tập trung. Đơn hàng, hồ sơ, bài chia sẻ, đánh giá và vé số được lưu trên trình duyệt/thiết bị của người dùng; dữ liệu không tự đồng bộ giữa các thiết bị. Biểu mẫu đặt hàng mở Zalo để khách tự gửi nội dung. Khung chat hiện chuyển tiếp qua Zalo, không phải hệ thống chat hai chiều độc lập. Các chức năng đồng bộ đa thiết bị, quản lý đơn tập trung, thông báo máy chủ và chat nội bộ cần backend riêng.

## Cấu trúc repository

```text
.
├── index.html
├── README.md
└── .github/
    └── workflows/
        └── deploy.yml
```
