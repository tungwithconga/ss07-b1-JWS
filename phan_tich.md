# Phân tích bài toán

Việc chèn logic đo thời gian thực thi bằng `System.currentTimeMillis()` trực tiếp vào từng method đã vi phạm nguyên tắc:

## Single Responsibility Principle (SRP)

Mỗi class chỉ nên có một trách nhiệm duy nhất.

Trong ví dụ:
- `TransactionService` nên chỉ tập trung xử lý nghiệp vụ giao dịch.
- Nhưng hiện tại class còn phải xử lý thêm việc đo thời gian và ghi log hiệu năng.

=> Class đang mang nhiều trách nhiệm:
1. Xử lý thanh toán
2. Đo thời gian thực thi
3. Ghi log

Điều này làm:
- Code bị lặp lại (Code Duplication)
- Khó bảo trì
- Khó mở rộng
- Gây Code Tangling (logic nghiệp vụ bị trộn với logging)

## Giải pháp

Sử dụng Spring AOP với `@Around Advice` để tách riêng logic đo hiệu năng ra khỏi business logic.

Aspect sẽ:
- Tự động chặn các method trong package service
- Đo thời gian thực thi
- In log hiệu năng

=> Service chỉ còn xử lý nghiệp vụ.