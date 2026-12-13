Mô hình EventBridge → Lambda Remediation → CloudTrail → SNS dùng để tự động khắc phục cấu hình AWS không tuân thủ CIS Benchmarks.
1. EventBridge: Phát hiện sự kiện thay đổi cấu hình CloudTrail và kích hoạt Lambda.
2. Lambda Remediation (boto3): Kiểm tra KmsKeyId; nếu chưa có, tự động cấu hình KMS key cho CloudTrail.
3. CloudTrail: Được cập nhật cấu hình mã hóa bằng KMS.
4. SNS: Gửi thông báo kết quả khắc phục qua email.
Ta sử dụng phương pháp trên để auto remediate và gửi thông báo về mail cho tiêu chí cloudtrail bị fail:
<img width="850" height="242" alt="Screenshot 2026-12-13 163055" src="https://github.com/user-attachments/assets/2d834fc5-3318-4d5a-9ff9-762561d3f822" />
<img width="1135" height="438" alt="Screenshot 2026-12-13 163144" src="https://github.com/user-attachments/assets/e5952edf-0669-4246-8a40-b0cd2e0f0e5b" />
