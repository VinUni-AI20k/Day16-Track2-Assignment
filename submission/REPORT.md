# Báo cáo Day 16 · Triển khai chatbot trên cloud

## Lượt chạy

| Trường | Giá trị |
| --- | --- |
| Họ tên và MSSV | Phạm Ngọc Trung Quân - 2A202603626|
| Cloud và cách triển khai | AWS CLi, CloudFormation|
| Tên lab và Region | `day16-2a202603626` · `ap-southeast-2` |
| Release, provider và model | `v1` · `openrouter` · `openai/gpt-4.1-mini` |
| Image digest | `sha256:9c956f9d3ccc5b607484c2589e78b6084582cf53f085d4a8006f311c2dcea6f7` |

## Deploy và kiểm chứng API

- Xác nhận deploy & trạng thái dịch vụ ECS Fargate (`chatbot` `ACTIVE`, `desired: 1`, `running: 1`):

```text
Deployed v1 (sha256:9c956f9d3ccc5b607484c2589e78b6084582cf53f085d4a8006f311c2dcea6f7)
TaskDefinition: day16-2a202603626:1 (status: ACTIVE, desiredCount: 1, runningCount: 1)
```

- Kết quả chạy `python app/smoke.py` (`/healthz`, `/version`, `/chat`):

```text
DAY16_SMOKE {"status": "ok", "version": "v1", "model": "openai/gpt-4.1-mini", "provider": "openrouter", "request_id": "455d5f8a774f4dcf9b1624a6a0280280", "reply": "Theo ghi chú Day 16, triển khai chatbot trên cloud gồm các bước chính sau:\n\n- Với AWS: Lưu trữ image trên ECR, sử dụng ECS để lập lịch service, Fargate cung cấp compute, và CloudWatch nhận log.\n- Với Google Cloud: Lưu trữ image trong Artifact Registry, sử dụng Cloud Run để chạy container, và Cloud Logging nhận log.\n- Về xử lý secrets: Cung cấp credentials khi container khởi động, tránh lưu trữ giá trị secret trong image và logs ứng dụng."}
```

## Đối chiếu log

Log lấy từ AWS CloudWatch Log Group `/ecs/day16-2a202603626` khớp đúng `request_id=455d5f8a774f4dcf9b1624a6a0280280`:

```text
INFO:     agent_ready version=v1 provider=openrouter model=openai/gpt-4.1-mini
INFO:     chat_ok request_id=455d5f8a774f4dcf9b1624a6a0280280 version=v1 latency_ms=6360 tool_calls=3
```

- **Release trong log:** `v1`
- **Latency:** `6360 ms`
- **Số `tool_calls`:** `3` (agent gọi `lookup_lab_topic` cho 3 chủ đề `aws`, `gcp`, `secret`)


## Danh tính, đường request và secret

- **Danh tính deploy:** Phiên IAM của học viên (`AccountFullAccessRole` đăng nhập qua AWS CLI `aws login`), có quyền tạo/cập nhật CloudFormation stack, VPC, Security Group, ECR repository, ECS cluster/service, CloudWatch Log Group, IAM Execution Role và tạo secret trong Secrets Manager.
- **Danh tính runtime:** ECS **Task Execution Role** (`ecs-tasks.amazonaws.com` assume role), tách biệt với danh tính deploy và chỉ được cấp quyền tối thiểu: kéo image từ đúng ECR repo `day16-2a202603626`, ghi log vào `/ecs/day16-2a202603626`, và `secretsmanager:GetSecretValue` trên đúng ARN secret của lab. Container ứng dụng không gắn ECS Task Role riêng vì chỉ gọi HTTP API ngoài qua Internet.
- **Đường đi request:** Máy học viên (IPv4 `/32` trong `StudentCidr`) → gửi HTTP tới cổng `8080` qua Internet Gateway → Public Subnet & Security Group (`ChatbotSecurityGroup` chỉ cho phép ingress TCP `8080` từ `StudentCidr`) → Public IP của ECS Fargate task → FastAPI `uvicorn` (`:8080`) → container mở kết nối HTTPS outbound (`:443`) gọi OpenRouter API → trả response về máy gọi và đẩy stdout/stderr về CloudWatch Logs.
- **Nơi chứa key & cách runtime nhận key:** API key OpenRouter được lưu trong **AWS Secrets Manager** (`day16/day16-2a202603626/llm-api-key/openrouter`) do học viên tự tạo. Khi task khởi động, ECS đọc giá trị secret theo ARN qua mục `Secrets` (`ValueFrom`) trong Task Definition và inject vào container dưới biến môi trường `LLM_API_KEY`; giá trị key không nằm trong Docker image, code hay log.


## Dọn tài nguyên

- **Tên lab:** `day16-2a202603626`
- **Lệnh thu hồi stack:** `aws cloudformation delete-stack` + `aws cloudformation wait stack-delete-complete` (tương đương nhánh CLI `./aws/lab.sh destroy`)
- **Xác nhận hoàn tất dọn stack:**

```text
cleanup_ok lab=day16-2a202603626
```

- **Kết quả xóa secret tự tạo (`aws secretsmanager delete-secret`):**

```json
{
    "ARN": "arn:aws:secretsmanager:ap-southeast-2:918703587726:secret:day16/day16-2a202603626/llm-api-key/openrouter-WtqPNv",
    "Name": "day16/day16-2a202603626/llm-api-key/openrouter",
    "DeletionDate": "2026-12-01T01:22:06.831000+07:00"
}
```

## Phần tự chọn hoặc lỗi còn gặp

- Trong quá trình làm trên windows:
  1. Đặt `LAB_NAME` ban đầu có chữ hoa (`2A...`) làm ECR repository từ chối do quy tắc chữ thường `[a-z0-9-]`; đã xóa stack rollback và đổi sang `day16-2a202603626`.
  2. Docker Desktop Windows (`credsStore: desktop`) báo lỗi `The stub received bad data.` khi lưu token ECR dài > 2.560 bytes; đã cấu hình `credHelpers` bypass riêng cho domain ECR trong phiên làm việc và `docker logout` sau khi hoàn thành.
