# Tài Liệu Sản Phẩm

Thư mục này chứa product contract hiện tại của ứng dụng học tiếng Anh.

Khi có spec mới hoặc thay đổi sản phẩm, hãy cập nhật các file domain nhỏ trong
thư mục này thay vì duy trì một file spec khổng lồ. Ví dụ:
`overview.md`, `learning-workflows.md`, `ai-feedback.md`, `progress-data.md`,
hoặc các file domain mới khi sản phẩm phát triển.

Không tạo file domain trước khi spec thực sự cần đến nó. Cấu trúc ít nhưng đúng
sự thật tốt hơn tài liệu đầy đủ giả tạo.

## Quy Tắc Cập Nhật

Khi hành vi sản phẩm thay đổi:

1. Cập nhật product doc bị ảnh hưởng.
2. Cập nhật hoặc tạo story packet.
3. Cập nhật trạng thái proof bền vững bằng `scripts/bin/harness-cli story add`
   hoặc `scripts/bin/harness-cli story update`.
4. Ghi decision nếu thay đổi ảnh hưởng đến kiến trúc, phạm vi, rủi ro hoặc quy
   tắc sản phẩm đã chốt trước đó.
