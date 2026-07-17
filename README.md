# Bài 1: Phân Tích & Lựa Chọn Phương Án Tạo Mã Nguồn

## Đáp án được chọn

**Phương án B**

---

## Lý do lựa chọn Phương án B

Phương án B là lựa chọn tối ưu nhất vì tuân thủ đầy đủ cấu trúc Prompt 5 thành phần đã học:

### 1. Vai trò (Role)

* Prompt xác định rõ AI đóng vai **Senior Java Developer**.
* Giúp AI sinh mã nguồn theo tư duy của một lập trình viên có kinh nghiệm.
* Tăng khả năng áp dụng các thực hành lập trình tốt và xử lý ngoại lệ phù hợp.

### 2. Mục tiêu (Goal)

* Xác định chính xác nhiệm vụ:

  * Viết class `PaymentValidator`.
  * Kiểm tra tính hợp lệ của thẻ tín dụng bằng thuật toán Luhn.
* AI không bị phân tán sang các nhiệm vụ không liên quan.

### 3. Ngữ cảnh (Context)

* Cung cấp bối cảnh:

  * Hệ thống E-commerce.
  * Kiểm tra dữ liệu trước khi gửi API thanh toán.
* Giúp AI hiểu mục đích nghiệp vụ của đoạn code.

### 4. Ràng buộc (Constraints)

* Chỉ rõ:

  * Sử dụng Java 17.
  * Bắt buộc triển khai thuật toán Luhn.
  * Ném `IllegalArgumentException` khi dữ liệu không hợp lệ.
* Giảm nguy cơ AI tự suy đoán hoặc tạo giải pháp không phù hợp.

### 5. Định dạng đầu ra (Output Format)

* Chỉ trả về mã nguồn Java trong một code block.
* Không giải thích thêm.
* Đảm bảo kết quả dễ sử dụng và có thể đưa vào dự án ngay.

### Kết luận

* Prompt đầy đủ, rõ ràng và có tính kiểm soát cao.
* Giảm nguy cơ sai lệch yêu cầu.
* Tăng độ chính xác của mã nguồn được sinh ra.
* Thể hiện đúng phương pháp thiết kế Prompt theo cấu trúc 5 thành phần.

---

## Phân tích và loại trừ Phương án A

### Hạn chế

* Không xác định vai trò cho AI.
* Không cung cấp ngữ cảnh nghiệp vụ.
* Không có ràng buộc kỹ thuật.
* Không quy định cách xử lý lỗi.
* Không quy định định dạng đầu ra.

### Rủi ro Hallucination

* AI có thể:

  * Dùng phiên bản Java bất kỳ.
  * Cài đặt thuật toán Luhn chưa đầy đủ.
  * Không xử lý trường hợp dữ liệu rỗng hoặc chứa ký tự không hợp lệ.
  * Sinh mã nguồn quá đơn giản, không đáp ứng tiêu chuẩn dự án.

### Kết luận

* Prompt quá ngắn và thiếu thông tin.
* Kết quả phụ thuộc nhiều vào suy đoán của AI.
* Không phù hợp với môi trường phát triển phần mềm chuyên nghiệp.

---

## Phân tích và loại trừ Phương án C

### Hạn chế

* Yêu cầu quá nhiều nhiệm vụ trong cùng một prompt:

  * Viết mã Java.
  * Thiết kế cơ sở dữ liệu.
  * Sinh SQL.
  * Hướng dẫn cài đặt Database.
  * Hướng dẫn JDBC.

### Sai lệch ngữ cảnh

* Nhu cầu thực tế chỉ là:

  * Tạo class `PaymentValidator`.

* Prompt lại mở rộng sang:

  * Lưu thông tin thẻ.
  * Kết nối cơ sở dữ liệu.
  * Hạ tầng triển khai.

### Rủi ro Hallucination

* AI có thể tự suy diễn:

  * Thiết kế bảng dữ liệu không cần thiết.
  * Đề xuất cấu trúc cơ sở dữ liệu không phù hợp với dự án.
  * Sinh thêm nhiều nội dung không liên quan đến yêu cầu ban đầu.

### Kết luận

* Prompt bị mở rộng phạm vi ngoài mục tiêu chính.
* Làm giảm độ tập trung và độ chính xác của kết quả.
* Tăng khả năng phát sinh thông tin dư thừa hoặc không chính xác.

---

## Kết luận cuối cùng

**Phương án B là lựa chọn tối ưu nhất** vì đáp ứng đầy đủ cấu trúc Prompt gồm **Vai trò – Mục tiêu – Ngữ cảnh – Ràng buộc – Định dạng đầu ra**, giúp AI tạo mã nguồn chính xác, nhất quán và phù hợp với tiêu chuẩn dự án, đồng thời giảm thiểu rủi ro hallucination và sai lệch ngữ cảnh.
