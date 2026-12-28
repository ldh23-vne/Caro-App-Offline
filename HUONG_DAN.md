# Các bước làm (đừng quên chụp màn hình từng bước)

1. **Prompt:** điền thông tin vào prompt.md, chỉnh tính năng theo ý bạn. Chụp đoạn trao đổi với AI -> 01-y-tuong-prompt.png
2. **AI Studio:** vào https://aistudio.google.com, mở mục Build, chọn tạo app Android, dán prompt. Thử app trên máy ảo trong trình duyệt. Nếu lỗi, chép nguyên thông báo lỗi và yêu cầu sửa. -> 02-aistudio-sinh-code.png
3. **GitHub:** trong AI Studio chọn xuất/đẩy lên GitHub, tạo repo **Public**. -> 03-push-github.png
4. **Android Studio:** New > Project from Version Control > dán link repo. Chờ Gradle Sync. Vào menu Build, chọn mục build APK. File thường nằm ở app/build/outputs/apk/debug/. Nếu báo thiếu file cấu hình hay key, làm theo README do AI Studio tạo. -> 04-android-studio-build.png
5. **Chạy:** điện thoại bật Tùy chọn nhà phát triển (bấm 7 lần vào "Số bản dựng"), bật USB debugging, cắm cáp, bấm Run. Hoặc tạo máy ảo trong Device Manager. -> 05-app-chay-tren-dien-thoai.png
6. **Hoàn thiện repo:** trên GitHub chọn Add file > Upload files, tải lên nhatky.md, prompt.md và thư mục images. Kiểm tra README.md (nếu AI Studio đã tạo thì bổ sung theo mẫu). Tên ảnh phải đúng cả chữ hoa/thường.
7. **Nộp:** mở repo ở cửa sổ ẩn danh để kiểm tra công khai và ảnh hiển thị, rồi điền Google Form bằng tài khoản trường.
