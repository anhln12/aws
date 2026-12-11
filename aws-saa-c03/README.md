1. Cấu trúc chi tiết cho từng domain SAA-C03

**Đề thi bao gồm 65 câu hỏi, 130 phút làm bài, điểm đỗ: 720/1000**

* Security, Compliance, and Identity: Khoảng 30%
* Design Resilient Architectures: Khoảng 20%
* Design High-Performing Architectures: khoảng 24%
* Design Cost-Optimized Architectures: khoảng 20%

Ý nghĩa chính từng domain:
* Security: IAM, KMS, encryption, security groups, NACL, WAF, Shield, Secrets Manager, Organizations, SCP.
* Resilient: Multi-AZ, Multi-Region, backup/restore, RDS failover, S3 versioning, Route 53 health check, Auto Scaling, DR strategies.
* High-performing: EC2 sizing, EBS/EFS/FSx, CloudFront, ElasticCache, RDS read replica, DynamoDB partitioning, SQS/SNS, Lambda.
* Cost-optimized: right sizing, Spot Instances, Saving Plans, S3 lifecycle, storage class, serverless, managed services, scaling đúng nhu cầu

2. Lộ trình học SAA-C03
Giai đoạn 1: Nắm nền tảng AWS core services
Giai đoạn 2: Học theo domain, mỗi domain gắn với use case thực tế
Giai đoạn 3: Làm đề practice, ưu tiên giải thích vì sao đáp án đúng/sai
Giai đoạn 4: Ôn lại các dịch vụ hay nhâm như RDS và DynamoDB, EBS vs EFS, ALB, SQS vs SNS, CloudFront vs Accelerator.
Giai đoạn 5: Làm mook exam, rà lại các điểm yếu và ghi chú các patterm thường gặp

Nếu hoạc nhanh, có thể đi theo thứ tự:
* IAM, VPC, EC2, S3, RDS, Router 53
* ELB, Auto Scaling, CloudFront, CloudWatch
* Lambda, SQS, SNS, DynamoDB, ElastiCache
* KMS, Secrets Manager, Organizations, Backup/DR

3. Bộ câu hỏi mẫu theo từng chủ đề
* Security:
- Khi nào dùng KMS thay vì Secrets Manager?
- Làm sao giới hạn quyền ở cấp tài khoản AWS Organization?
- Dùng Security Group hay NACL khi cần kiểm soát traffic stateful/stateless?
- Cách bảo vệ API public trước DDoS là gì?
* Resilient
- Làm sao để thiết kế RDS có failover tự động?
- Khi một AZ lỗi, kiến trúc nào vẫn chạy tiếp?
- Dùng S3 versioning và lifecycle trong tình huống nào?
- Cách thiết kế DR với RTO/RPO thấp là gì?
* High performing
- Khi nào chọn CloudFront thay vì ALB?
- Dùng EFS hay EBS cho workload nào?
- Khi nào nên dùng ElastiCache?
- DynamoDB cần tối ưu hiệu năng thì chú ý gì?
* Cost-optimized
- Khi nào chọn Spot Instances?
- Dùng Savings Plans hay Reserved Instances trong trường hợp nào?
- Làm sao giảm chi phí lưu trữ S3?
- Khi nào serverless rẻ hơn EC2

4. AI/ML
4.1. Dịch vụ AI/ML có thể gặp trong SAA-C03
- Amazon SageMaker: huấn luyện, triển khai, quản lý ML model.
- Amazon Bedrock: dùng foundation models/LLM qua API.
- Amazon Rekognition: phân tích ảnh/video
- Amazon Comprehend: NLP, trích xuất ý nghĩa từ văn bản
- Amazon Textract: OCR, trích xuất text từ tài liệu scan/PDF
- Amazon Transcribe: speech to text
- Amazon Polly: text to speed
- Amazon Translate: dịch ngôn ngữ
- Amazon Lex: chatbot/voice bot
- Amazon Kendra: tìm kiếm thông minh trong tài liệu
4.2. Cách nhận biết câu hỏi AI/ML
- Có từ khóa như image, video, text, speech, OCR, chatbot, translation, sentiment, entity extraction.
- Câu hỏi thường hỏi “dịch vụ AWS nào phù hợp nhất” thay vì hỏi thuật toán.
- Hay mô tả use case business, ví dụ:
- “trích xuất dữ liệu từ hóa đơn scan”
- “phân tích cảm xúc từ review”
- “chuyển giọng nói thành văn bản”
- “xây chatbot trả lời khách hàng”
- “tìm kiếm nội dung trong kho tài liệu”
