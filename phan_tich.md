Phân tích: Vì sao nên dùng Parameterized Logging thay vì dấu +?

## 1. Tối ưu hiệu năng
Khi dùng dấu +, Java sẽ nối chuỗi ngay cả khi log level không được bật, gây tốn CPU và tạo String không cần thiết.

Với Parameterized Logging, framework chỉ thay thế giá trị khi log level được bật, giúp giảm xử lý dư thừa.

## 2. Giảm tạo object rác
Dùng + tạo nhiều String tạm trong bộ nhớ Heap, làm tăng áp lực cho Garbage Collector.

Parameterized Logging hạn chế việc tạo object không cần thiết, giúp ứng dụng hoạt động hiệu quả hơn.

## 3. Code gọn và dễ đọc
Cú pháp {} giúp tách phần message và dữ liệu rõ ràng, làm code ngắn gọn và dễ bảo trì hơn.

Ví dụ:


log.info("Cập nhật kho cho SP: {}, SL: {}", productId, qty);