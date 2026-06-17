# BÀI 4: Phân tích & Lựa chọn (Liêm chính học thuật và Kiểm chứng đầu ra)

## Đáp án lựa chọn

**Phương án B**

## Phân tích

Phương án B thể hiện đúng trách nhiệm học thuật và vai trò của người học trong thời đại AI. AI chỉ là công cụ hỗ trợ sinh mã nguồn, còn người học phải chịu trách nhiệm kiểm chứng tính chính xác, độ tin cậy và sự phù hợp của giải pháp trước khi sử dụng hoặc nộp bài.

Trong bài toán tài chính, việc sử dụng kiểu dữ liệu `double` có thể tạo ra sai số do cơ chế biểu diễn số thực dấu phẩy động trong máy tính. Vì vậy, người học cần chủ động tra cứu tài liệu Java chính thức, nhận biết rằng `BigDecimal` là giải pháp chuẩn cho các phép tính tiền tệ, sau đó thiết kế prompt phù hợp để AI hỗ trợ tối ưu mã nguồn. Ngoài ra, việc tự xây dựng các trường hợp kiểm thử với dữ liệu biên giúp xác minh rằng chương trình hoạt động chính xác trong các tình huống thực tế, thay vì chỉ dựa vào kết quả do AI cung cấp.

Cách làm này thể hiện năng lực "kiểm duyệt viên" (Verifier) – một kỹ năng quan trọng của lập trình viên hiện đại khi làm việc cùng AI.

## Nhược điểm của phương án A

Phương án A thể hiện sự phụ thuộc hoàn toàn vào AI và bỏ qua trách nhiệm kiểm chứng kết quả. Việc chương trình vượt qua một số bộ kiểm thử đơn giản không đảm bảo rằng giải pháp đúng trong mọi trường hợp thực tế.

Đối với các bài toán tài chính, sai số nhỏ của `double` có thể tích lũy theo thời gian và dẫn đến kết quả không chính xác. Sao chép nguyên văn mã nguồn mà không đánh giá rủi ro kỹ thuật là hành vi thiếu trách nhiệm học thuật và không phù hợp với quy trình phát triển phần mềm chuyên nghiệp.

## Nhược điểm của phương án C

Phương án C không giải quyết được vấn đề cốt lõi. Kiểu dữ liệu `float` cũng là số thực dấu phẩy động và thường có độ chính xác thấp hơn `double`, do đó vẫn tồn tại lỗi làm tròn và thậm chí có thể làm sai số lớn hơn.

Ngoài ra, việc thay đổi kiểu dữ liệu mà không nghiên cứu tài liệu kỹ thuật, không kiểm thử và không xác minh tính đúng đắn của giải pháp là cách tiếp cận thiếu cơ sở khoa học. Điều này không đáp ứng yêu cầu về chất lượng kỹ thuật cũng như tinh thần liêm chính học thuật khi sử dụng AI hỗ trợ học tập.
