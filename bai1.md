- Bài 1: Phân tích & Lựa chọn - Thiết kế mô tả Tool (Metadata Description) tối ưu

- Phương án lựa chọn:
    - Phương án B (Mô tả chi tiết và tường minh)

- Phân tích phương án chọn:
    - Cơ chế hoạt động của Function Calling trong Spring AI:
        - Khi một công cụ được đăng ký qua @Tool hoặc @Bean Function, Spring AI sẽ đọc tên hàm, kiểu dữ liệu tham số và giá trị trong description để sinh ra một bản đặc tả JSON Schema gửi kèm tới mô hình ngôn ngữ lớn (LLM).
        - LLM không trực tiếp chạy hoặc đọc code Java bên trong, mà nó hoàn toàn dựa vào đoạn mô tả (Metadata Description) để hiểu xem công cụ này dùng làm gì, khi nào cần gọi và các tham số cần truyền theo định dạng nào.
    - Lý do Phương án B tối ưu nhất:
        - Ràng buộc định dạng ngày tháng rõ ràng: Mô tả nêu rõ định dạng chuẩn ISO yyyy-MM-dd cho cả checkInDate và checkOutDate. Điều này giúp LLM chủ động chuẩn hóa các từ chỉ thời gian trong câu chat của người dùng (như "ngày mai", "hôm nay", "thứ 6 tới") về đúng định dạng ngày số chuẩn trước khi truyền vào hàm, tránh gây lỗi DateTimeParseException ở tầng backend Java.
        - Cung cấp giá trị mẫu cho tham số: Việc đưa ví dụ cụ thể như roomType gồm Deluxe, Standard giúp LLM ánh xạ chính xác từ ngôn ngữ tự nhiên của khách hàng về đúng tên loại phòng mà hệ thống quản lý.
        - Làm rõ cấu trúc kết quả trả về: Mô tả chỉ rõ công cụ sẽ trả về trạng thái còn phòng và đơn giá mỗi đêm, giúp LLM nắm bắt được dữ liệu để phản hồi tự nhiên cho khách.
        - Thiết lập rõ ràng điều kiện tiền đề: Với tool calculateTotalPrice, mô tả quy định rõ chỉ được gọi sau khi đã xác định được loại phòng và tổng số ngày lưu trú thực tế lớn hơn 0. Điều này ngăn LLM tự ý gọi tắt công cụ tính giá khi chưa kiểm tra phòng trống hoặc khi chưa có đủ thông tin ngày ở.

- Phân tích các phương án loại trừ:
    - Phương án A (Mô tả tối giản):
        - Thiếu hoàn toàn quy định về định dạng tham số: Các mô tả như "Check phòng trống khách sạn" hay "Tính toán giá tiền phòng" quá ngắn gọn, không giải thích ý nghĩa và định dạng của các tham số. LLM sẽ dễ truyền chuỗi ngày tháng lộn xộn (như 15-07-2026, 2026/07/15 hoặc truyền nguyên chữ "ngày mai"), khiến hàm parse ngày ở backend bị nổ exception.
        - Nguy cơ nhầm lẫn và gọi sai công cụ: Do cả 2 tool đều liên quan đến phòng và giá phòng nhưng không có ràng buộc thứ tự, LLM có thể gọi nhầm calculateTotalPrice trước khi kiểm tra getRoomAvailability.
        - Nguy cơ ảo tưởng tham số: Không có ràng buộc giá trị hợp lệ cho numberOfDays, LLM có thể truyền giá trị null hoặc số âm, gây lỗi NullPointerException hoặc lỗi logic tính toán.
    - Phương án C (Mô tả kỹ thuật nội bộ):
        - Gây nhiễu ngữ cảnh cho mô hình: Đưa các thông tin triển khai kỹ thuật tầng backend như "class BookingService", "kết nối tới bảng room_status trong MySQL DB qua JPA", "kiểu double" vào mô tả là không phù hợp. LLM không phải là trình thông dịch Java hay SQL, những chi tiết này làm loãng context và khiến mô hình khó nhận biết ý định thực sự của người dùng.
        - Tiêu tốn chi phí token và tăng độ trễ: Đoạn mô tả kỹ thuật dài dòng làm tăng số lượng token trong mỗi request, gây lãng phí chi phí gọi API và làm chậm tốc độ phản hồi.
        - Vi phạm tính đóng gói và an toàn hệ thống: Việc để lộ tên bảng database và cấu trúc lớp nội bộ ra ngoài prompt của AI tạo ra nguy cơ rò rỉ kiến trúc hệ thống, dễ bị khai thác bởi các kỹ thuật tấn công prompt injection.
        - Nguy cơ hành vi sai lệch: LLM có thể hiểu nhầm rằng nó có quyền tự sinh câu lệnh truy vấn SQL trực tiếp thay vì chỉ đóng vai trò trích xuất tham số gọi hàm.