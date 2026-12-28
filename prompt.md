# Prompt dán vào Google AI Studio

Thay các chỗ [ ... ] trước khi dán.

```
Tạo một ứng dụng Android native bằng Kotlin và Jetpack Compose: game "Cờ Caro".

Chức năng:
- Màn hình chính: tên game, nút "Chơi 2 người", nút "Chơi với máy", nút "Luật chơi".
- Bàn cờ 15x15, người chơi X đi trước, hai bên lần lượt đánh vào ô trống.
- Thắng khi có 5 quân liên tiếp theo hàng ngang, dọc hoặc chéo. Kín bàn thì hòa.
- Chơi với máy: người chơi là X. Máy ưu tiên theo thứ tự: đánh nước thắng ngay,
  chặn nước thắng của người, rồi chọn ô tạo chuỗi dài nhất hoặc chặn chuỗi dài nhất.
- Tô sáng 5 quân thắng và nước đi mới nhất.
- Hiển thị lượt hiện tại, tỉ số; có nút "Đi lại", "Ván mới", "Về trang chủ".
- Khi chơi với máy, "Đi lại" hoàn tác cả nước của máy và của người.

Giao diện: tiếng Việt, Material 3, màu xanh dương, X màu đỏ, O màu xanh,
bàn cờ vừa chiều ngang màn hình điện thoại dọc, ô đủ lớn để bấm (cho phép phóng to/kéo).

Kỹ thuật:
- Chạy hoàn toàn offline, không dùng Gemini API, không cần API key, không xin quyền.
- Tách logic game khỏi giao diện, dùng ViewModel để xoay máy không mất ván.
- Dự án phải biên dịch được bằng Android Studio.

Tạo thêm README.md tiếng Việt gồm: tên ứng dụng, ý tưởng, chức năng chính,
cách chạy, và tác giả: [Họ tên], mã sinh viên [MSSV], lớp [Lớp].
```
