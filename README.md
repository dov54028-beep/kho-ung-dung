# Kho ứng dụng của Hệ điều hành ảo

Chứa `index.json` (danh sách ứng dụng) và thư mục `apps/` (các tệp `.kapp`).

Định dạng `.kapp`: một tệp ZIP chứa `manifest.txt` và các tệp nội dung. Chỉ chứa dữ liệu, không chứa mã chạy được.
Xem chi tiết trong mã nguồn `Kapp.java` của Hệ điều hành ảo.

Thêm ứng dụng: tạo tệp `.kapp` mới, đưa vào `apps/`, thêm mục vào `index.json` kèm SHA-256 của tệp.
