# Báo cáo Day 16 · Triển khai chatbot trên cloud

## Lượt chạy

| Trường | Giá trị |
| --- | --- |
| Họ tên và MSSV | Nguyễn Đức Minh · 2A202603563 |
| Cloud và cách triển khai | Không triển khai được lên cloud (AWS và Google Cloud đều bị chặn, xem mục cuối). Kết quả dưới đây là chạy **local bằng Docker** trong GitHub Codespaces. Dự định ban đầu: AWS + CLI (`./aws/lab.sh deploy v1`) |
| Tên lab và Region | Dự định `day16-2a202603563`, `us-east-1`. Chưa có tài nguyên nào được tạo |
| Release, provider và model | `local`, `gemini`, `gemini-3.1-flash-lite` |
| Image digest | Không có digest từ registry (không push lên ECR). ID image local: `sha256:37b8b1f211809ec029fcab06527ff45f522e1bd1a376eb9a66a5251892a4e0cd` |

## Deploy và kiểm chứng API

Đây là chạy local, không phải cloud. Cùng mã trong `app/`, cùng `app/smoke.py` của lab.

```bash
docker buildx build --load -t day16-chatbot:local app
docker run -d --name day16-local -p 127.0.0.1:8080:8080 \
  --env LLM_PROVIDER --env LLM_MODEL --env LLM_API_KEY day16-chatbot:local
DAY16_SERVICE_URL=http://127.0.0.1:8080 python3 app/smoke.py
```

Health và version:

```
{"status":"ok"}
{"version":"local","provider":"gemini","model":"gemini-3.1-flash-lite"}
```

Kết quả `smoke.py`:

```
DAY16_SMOKE {"status": "ok", "version": "local", "model": "gemini-3.1-flash-lite", "provider": "gemini", "request_id": "585ad004569e44719ec8cce107bd9f50", "reply": "Dựa trên ghi chú Day 16, việc triển khai chatbot trên cloud thường bao gồm các bước chính sau:\n\n1. **Thiết lập môi trường Cloud:** Tạo tài nguyên (như AWS Lambda/Google Cloud Functions hoặc EC2/Compute Engine) để chạy backend của chatbot.\n2. **Cấu hình xác thực và bảo mật:** Sử dụng các dịch vụ quản lý bảo mật (như AWS Secrets Manager hoặc Google Secret Manager) để lưu trữ các khóa API (API keys) và thông tin nhạy cảm thay vì mã hóa cứng (hard-code) trong code.\n3. **Triển khai Code:** Đẩy mã nguồn chatbot lên dịch vụ hosting đã chọn.\n4. **Kết nối API/Webhook:** Thiết lập kết nối giữa chatbot và các nền tảng nhắn tin (như Telegram, Slack, hoặc Facebook Messenger) thông qua Webhook hoặc API.\n5. **Kiểm tra và giám sát:** Kiểm tra luồng hoạt động của bot và thiết lập các công cụ giám sát (logging/monitoring) để theo dõi lỗi.\n\nNếu bạn cần chi tiết cụ thể cho AWS hay GCP, hãy cho mình biết nhé!"}
```

## Đối chiếu log

Log lấy từ `docker logs` của container local (không phải CloudWatch):

```
INFO:     chat_ok request_id=585ad004569e44719ec8cce107bd9f50 version=local latency_ms=3823 tool_calls=1
```

`request_id` khớp response của `/chat`. Release `local`, `tool_calls=1`.

## Danh tính, đường request và secret

Phần AWS dưới đây tôi mô tả theo `aws/README.md` và `aws/lab.sh`. Tôi **chưa quan sát** trên một hệ thống AWS thật đang chạy.

- **Người deploy.** Trên AWS dự định: IAM user `day16-lab` chạy `./aws/lab.sh deploy v1`, cần quyền CloudFormation và tạo VPC, ECR, ECS, CloudWatch Logs, IAM execution role, Secrets Manager. Ở lượt local: tôi build và chạy Docker bằng tài khoản Codespace của mình, không cần quyền cloud.
- **Danh tính runtime.** Trên AWS: ECS task execution role (không có task role). Role này kéo image từ ECR của stack, ghi log stream và chỉ đọc đúng ARN secret chứa key. Container chỉ gọi LLM qua HTTPS nên không cần quyền AWS. Ở lượt local: container không có danh tính cloud, chỉ nhận biến môi trường.
- **Đường request.** Trên AWS: máy gọi (IPv4 `/32` trong `STUDENT_CIDR`) → public IPv4 của task Fargate, cổng 8080 (security group chỉ cho `/32` đó) → container (`/healthz`, `/version`, `/chat`) → HTTPS tới Gemini. Ở lượt local: `curl` và `smoke.py` → `127.0.0.1:8080` (Docker map cổng) → container → HTTPS tới Gemini.
- **Nơi chứa key.** Trên AWS: secret trong Secrets Manager do học viên tạo bằng `./aws/lab.sh create-secret`; ECS đọc theo ARN khi khởi động và đưa vào container qua trường `Secrets` của task definition. Ở lượt local: `app/read_key.py` đọc `.env` (không commit, không in ra terminal), truyền vào `docker run --env LLM_API_KEY`; key không nằm trong image.

## Dọn tài nguyên

- Cloud: không có tài nguyên nào được tạo (bước `create-secret` bị từ chối, `deploy` chưa chạy), nên không có `cleanup_ok` và không có secret để xóa.
- Local: `docker rm -f day16-local` in ra `day16-local`, sau đó `docker ps -a --filter name=day16-local` không còn container nào.

## Phần tự chọn hoặc lỗi còn gặp

Không làm được L4 (`v1 → v2 → v1`). Các bước bị chặn:

1. **AWS, 30/11/2026, bước `./aws/lab.sh create-secret`** (trước khi deploy). Lỗi:
   `AccessDeniedException ... User: arn:aws:iam::<ACCOUNT>:user/day16-lab is not authorized to perform: secretsmanager:CreateSecret ... with an explicit deny in a service control policy`
   Trong console có banner "Actions are currently unavailable. To protect your account, some actions have been disabled." AWS gửi email "AWS Accounts On Hold" (Fraud Prevention), yêu cầu giấy tờ tùy thân và sao kê thẻ trước 01/12/2026. Ngày 01/12/2026 banner đổi thành "Management account closed ... Your management account has been closed by AWS, pending review. All projects are closed." Tôi đã phản hồi AWS bằng ảnh chụp email yêu cầu, nhưng đến 01/12/2026 tài khoản vẫn ở trạng thái đóng chờ xem xét, nên không deploy được.
2. **Google Cloud, 01/12/2026, bước kích hoạt dùng thử** (Step 2 of 2, Payment Information Verification) báo: "Billing setup can't be completed. This action couldn't be completed. Try again with a different payment method. [OR_BACR2_31]". Tôi dùng cùng một thẻ Visa ngân hàng mới phát hành nên không tạo được billing.
3. **Đã xác minh được:** health, version, `/chat` trả lời thật, `request_id`, dòng `chat_ok` với `tool_calls`, container chạy và dọn ở local. **Chưa xác minh được:** deploy lên ECS/Cloud Run, log trên CloudWatch/Cloud Logging, `cleanup_ok`.

