# Hợp Đồng Phản Hồi Của AI

## Mục Đích

Output AI phải hỗ trợ việc học. AI không chỉ dịch văn bản tiếng Việt sang tiếng
Anh; nó cần giải thích lựa chọn, làm rõ các mẫu có thể dùng lại và giúp người
học luyện tập.

## Output Viết Lại

Với một đoạn văn tiếng Việt, phản hồi AI nên bao gồm:

- Bản viết lại bằng tiếng Anh.
- Cấp độ đã dùng: đơn giản, tự nhiên hoặc nâng cao.
- Ngữ cảnh đã dùng, ví dụ giao tiếp hằng ngày, email công việc, IELTS hoặc học
  thuật.
- Mapping từ câu tiếng Việt sang output tiếng Anh khi có thể.
- Ghi chú về sắc thái, ngữ pháp và từ vựng.

## Cấp Độ Khó

| Cấp độ | Output kỳ vọng |
| --- | --- |
| Đơn giản | Câu ngắn, từ vựng thông dụng, ngữ pháp rõ ràng |
| Tự nhiên | Tiếng Anh đời thường trôi chảy nhưng vẫn giữ đúng nghĩa |
| Nâng cao | Từ vựng chính xác hơn, chuyển ý tốt hơn, cách diễn đạt giàu hơn |

## Nhóm Phản Hồi

### Ngữ Pháp

Giải thích thì, mạo từ, giới từ, mệnh đề, hòa hợp chủ ngữ-động từ và trật tự từ
chỉ khi liên quan đến bài viết của người học.

### Từ Vựng

Trích xuất từ và cụm từ có thể dùng lại. Ưu tiên cụm thực tế hơn từ hiếm.

### Độ Tự Nhiên

Chỉ ra các mẫu dịch trực tiếp từ tiếng Việt sang tiếng Anh nghe không tự nhiên
và đề xuất cấu trúc tốt hơn.

### Sắc Thái

Giải thích bản viết lại nghe thân thiện, trang trọng, học thuật, thuyết phục hay
thân mật.

### Cấu Trúc

Xác định đoạn văn có chủ đề rõ, ý hỗ trợ và kết luận hay không khi ngữ cảnh đã
chọn yêu cầu cấu trúc.

## Điểm Viết

Ứng dụng có thể hiển thị điểm để định hướng cải thiện. Điểm nên mang tính chẩn
đoán, không mang tính trừng phạt.

| Tiêu chí | Thang điểm | Ý nghĩa |
| --- | --- | --- |
| Ngữ pháp | 0-100 | Độ đúng của cấu trúc câu |
| Từ vựng | 0-100 | Độ rộng và độ phù hợp của từ/cụm từ |
| Độ rõ ràng | 0-100 | Mức dễ hiểu của bản tiếng Anh |
| Độ tự nhiên | 0-100 | Mức trôi chảy hoặc gần với cách nói tự nhiên |
| Cấu trúc | 0-100 | Tổ chức đoạn văn theo ngữ cảnh đã chọn |

## Output Sửa Lỗi

Khi người học viết tiếng Anh trước, phản hồi AI nên bao gồm:

- Bản thử gốc của người học.
- Phiên bản đã sửa.
- Danh sách lỗi.
- Giải thích cho từng lỗi quan trọng.
- Cách diễn đạt thay thế tốt hơn.
- Tóm tắt khích lệ nhưng cụ thể.

## Sinh Bài Tập

Từ mỗi bài học, AI có thể sinh:

- Bài tập điền vào chỗ trống.
- Drill viết lại câu.
- Câu hỏi nối từ vựng.
- Mini prompt dùng lại cùng một mẫu ngữ pháp.

## Quy Tắc An Toàn Và Chất Lượng

- Giữ đúng ý định của người học trừ khi cần viết lại an toàn hơn hoặc rõ hơn.
- Không bịa thêm thông tin cá nhân không có trong đoạn nguồn.
- Đánh dấu cách hiểu chưa chắc chắn thay vì giả vờ chắc chắn.
- Tránh giải thích quá dài cho lỗi đơn giản.
- Không lưu hoặc lộ nội dung người dùng ngoài quy tắc privacy của sản phẩm.
- Nếu nguồn chứa nội dung nhạy cảm hoặc có hại, giữ feedback tập trung vào học
  ngôn ngữ và tránh khuếch đại hướng dẫn gây hại.

## Ví Dụ Dạng Output

Input:

```text
Tôi muốn cải thiện tiếng Anh vì công việc mới yêu cầu tôi viết email cho khách
hàng mỗi ngày.
```

Output tự nhiên cho ngữ cảnh email công việc:

```text
I want to improve my English because my new job requires me to write emails to
customers every day.
```

Cụm hữu ích:

```text
requires me to + verb
```

Giải thích:

```text
Dùng "requires me to write" vì "require" đi với một tân ngữ và cấu trúc
"to + verb" khi diễn tả nghĩa vụ.
```
