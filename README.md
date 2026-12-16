# nt-event-manager-releases
Bản phát hành NT Event Manager cho Android và Windows

[Xem các bản phát hành](https://github.com/nteventorganization-sketch/nt-event-manager-releases/releases)

## Quy trình phát hành và lưu trữ

- Khi phát hành bản mới, lưu ZIP mã nguồn đúng phiên bản vào **Mã nguồn hiện tại** trên Drive riêng của dự án và kiểm tra SHA-256. Chuyển bản nguồn bị thay thế vào **Sao lưu phiên bản cũ**. Dọn các gói thử dư sau khi kiểm tra nội dung và xác nhận đã giữ đủ bản khôi phục.
- GitHub Releases lưu bản chạy, gói cập nhật đã ký, manifest, checksum và ghi chú phát hành. Cung cấp bản Windows x64 Portable và APK tương ứng khi phát hành cho hai nền tảng.
- Giữ riêng kênh chính thức và kênh bản dựng lại. Trước khi dọn tệp phát hành cũ, kiểm tra các đường dẫn từ manifest, liên kết tải và nhu cầu quay về bản trước. Giữ các gói còn được dùng và kiểm tra nút **Cập nhật** trên cả hai nền tảng sau khi dọn.
