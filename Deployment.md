# ⚙️ Triển khai (Deployment)

Để bot hoạt động ổn định 24/7, bạn cần triển khai nó trên một server. Dưới đây là hai phương pháp phổ biến: sử dụng **Docker** (khuyến khích) hoặc **Systemd Service**.

## Phương pháp 1: Sử dụng Docker & Docker Compose (Khuyến khích)

Đây là cách hiện đại và dễ dàng nhất để đóng gói và triển khai ứng dụng.

### Yêu cầu
* Docker và Docker Compose đã được cài đặt trên server của bạn.

### Các bước
1.  **Clone repository** và `cd` vào thư mục dự án trên server.
2.  **Tạo file `.env`** và điền `BOT_TOKEN` của bạn vào đó.
3.  **Build và chạy container** bằng một lệnh duy nhất:
    ```bash
    docker-compose up -d
    ```
    * `-d` (detached) sẽ giúp container chạy ở chế độ nền.

### Quản lý container
* **Xem logs:**
    ```bash
    docker-compose logs -f
    ```
* **Dừng bot:**
    ```bash
    docker-compose down
    ```
* **Cập nhật phiên bản mới:**
    ```bash
    git pull
    docker-compose up -d --build
    ```

## Phương pháp 2: Chạy như một Systemd Service trên Linux

Phương pháp này phù hợp nếu bạn không muốn sử dụng Docker.

### 1. Tạo file Service

Dùng `nano` hoặc trình soạn thảo khác để tạo file service:
```bash
sudo nano /etc/systemd/system/spx_bot.service
````

### 2\. Cấu hình Service

Dán nội dung sau vào file, **nhớ thay đổi `your_username` và `/path/to/your/project`**:

```ini
[Unit]
Description=SPX Tracking Telegram Bot
After=network.target

[Service]
User=your_username
Group=your_username

WorkingDirectory=/path/to/your/project
ExecStart=/path/to/your/project/.venv/bin/python main.py

Restart=on-failure
RestartSec=5s

[Install]
WantedBy=multi-user.target
```

### 3\. Quản lý Service

1.  **Tải lại systemd:**
    `sudo systemctl daemon-reload`
2.  **Kích hoạt để tự chạy khi khởi động:**
    `sudo systemctl enable spx_bot.service`
3.  **Bắt đầu service:**
    `sudo systemctl start spx_bot.service`
4.  **Kiểm tra trạng thái:**
    `sudo systemctl status spx_bot.service`
5.  **Xem logs:**
    `journalctl -u spx_bot -f`

<!-- end list -->

