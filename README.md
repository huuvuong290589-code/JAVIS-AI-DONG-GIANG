# JAVIS AI – ĐÔNG GIANG 1.0
Mã nguồn thử nghiệm Android Java + HTML/CSS/JS. Không chứa API key.
## Build trên GitHub
1. Tạo repository mới trên github.com (private nếu muốn). Giải nén ZIP.
2. Đưa toàn bộ nội dung thư mục gốc lên repository, kể cả .github/workflows/build.yml. Có thể dùng github.dev (mở repository rồi nhấn phím dấu chấm trên máy tính) hoặc Git. Nếu dùng trình duyệt điện thoại, tạo file workflow riêng bằng Add file > Create new file, nhập đúng đường dẫn .github/workflows/build.yml và dán nội dung file đó.
3. Mở Actions > Build JAVIS APK > Run workflow (hoặc workflow tự chạy khi push). Chờ kết quả xanh.
4. Mở lần chạy, tải artifact JAVIS-AI-1.0, giải nén app-debug.apk và cài đặt. Android có thể yêu cầu cho phép cài ứng dụng từ nguồn này. Đây là APK debug, không phải bản phát hành Play Store.
5. Trong app, mở bánh răng, nhập key từ https://aistudio.google.com/apikey và/hoặc https://console.groq.com/keys. Kiểm tra model hiện có trên tài khoản, sửa tên model nếu cần. Không bật billing nếu chỉ muốn miễn phí. Gửi tin nhắn để thử.
## Giới hạn
Chưa biên dịch hoặc kiểm thử trên thiết bị. GitHub Actions và API có hạn mức. Lịch sử lưu localStorage, không phải SQLite; bộ nhớ dài hạn nhập thủ công và ngữ cảnh lịch sử gần đây, chưa tự trích xuất thông tin. Chưa có sao lưu JSON, đồng bộ, giao diện sáng hoặc hiệu ứng âm thanh thực. Giọng nói phụ thuộc dịch vụ Android. Logo có hiệu ứng pulse CSS. Key mã hóa Android Keystore, lịch sử chưa mã hóa riêng. Nội dung được gửi đến API. Không dùng dữ liệu nhạy cảm khi thử nghiệm.

## 1.1
Sửa kiểm tra tên model Groq có dấu /, hiển thị mã HTTP, kiểm tra riêng từng API và trạng thái lưu key. Model mặc định Groq là openai/gpt-oss-120b (kiểm tra khả dụng trong tài khoản). Nếu nâng cấp, model đã lưu được giữ nguyên. Build bằng GitHub Actions như trước. Chưa kiểm thử trên Android hoặc API thực tế.
