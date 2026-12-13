Mô hình EventBridge Scheduler → Lambda → SNS được sử dụng để tự động kiểm tra bảo mật AWS theo CIS Benchmarks.
1. EventBridge Scheduler: Kích hoạt Lambda theo lịch đã cấu hình, ví dụ mỗi ngày lúc 15h.
2. AWS Lambda (boto3): Truy vấn cấu hình thực tế từ RDS và CloudTrail, kiểm tra 3 CIS Controls rồi phân loại PASS/FAIL.
3. Amazon SNS: Nhận kết quả tổng hợp từ Lambda và gửi thông báo đến email đã đăng ký.
4. CloudWatch Logs: Lưu nhật ký thực thi, kết quả từng control và các lỗi phát sinh.
Luồng hoạt động: Đến giờ → EventBridge gọi Lambda → Lambda kiểm tra RDS/CloudTrail → Tổng hợp kết quả → SNS gửi thông báo.


Ví dụ khi ta audit hai tiêu chí
CIS Control	Tiêu chí kiểm tra	Kết quả demo
3.2.1	RDS đã bật mã hóa dữ liệu lưu trữ (Encryption at Rest)	✅ PASS

3.2.2	RDS đã bật tự động nâng cấp phiên bản nhỏ (Auto Minor Version Upgrade)	✅ PASS

4.5	CloudTrail đã sử dụng KMS Customer Managed Key để mã hóa log	❌ FAIL
Kết quả logs:
<img width="1417" height="682" alt="Screenshot 2026-12-13 155049" src="https://github.com/user-attachments/assets/66aff30f-b868-4ec0-a523-e7ac6d1c1bf9" />
Mail gửi về cho admin
<img width="703" height="546" alt="Screenshot 2026-12-13 154842" src="https://github.com/user-attachments/assets/9ccb0468-1528-4d9f-ae4a-5f0a460e4285" />
