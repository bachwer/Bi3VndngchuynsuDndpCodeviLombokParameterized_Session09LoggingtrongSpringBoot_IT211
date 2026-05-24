# Vì sao Parameterized Logging ({}) tối ưu hơn dùng dấu +

- Khi dùng dấu +:
    - Java sẽ nối chuỗi ngay lập tức trước khi gọi logger.
    - Dù log level bị tắt (ví dụ INFO disabled), CPU vẫn phải tốn tài nguyên để cộng chuỗi.

- Khi dùng Parameterized Logging {}:
    - Logger chỉ format chuỗi khi log level thực sự được bật.
    - Giảm tạo object String tạm thời.
    - Tối ưu CPU và bộ nhớ cho hệ thống lớn có nhiều log.