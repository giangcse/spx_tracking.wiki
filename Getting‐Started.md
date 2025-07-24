# 🚀 Hướng dẫn Bắt đầu (Getting Started)

Phần này hướng dẫn bạn cách cài đặt và chạy một phiên bản của bot trên máy tính cá nhân.

## 1. Yêu cầu hệ thống

* **Python 3.10+**
* **Git**
* Một **Token của Telegram Bot**. Nếu chưa có, hãy trò chuyện với [@BotFather](https://t.me/BotFather) trên Telegram để tạo một bot mới.

## 2. Các bước cài đặt

### Bước 2.1: Lấy mã nguồn

Mở terminal và clone repository về máy:
```bash
git clone [https://github.com/giangcse/spx_tracking.git](https://github.com/giangcse/spx_tracking.git)
cd spx_tracking
````

### Bước 2.2: Thiết lập môi trường ảo

Chúng tôi khuyến khích sử dụng môi trường ảo để quản lý các thư viện một cách độc lập.

  * **Trên macOS/Linux:**
    ```bash
    python3 -m venv .venv
    source .venv/bin/activate
    ```
  * **Trên Windows:**
    ```bash
    python -m venv .venv
    .venv\Scripts\activate
    ```

### Bước 2.3: Cài đặt thư viện

Cài đặt tất cả các gói phụ thuộc từ file `requirements.txt`:

```bash
pip install -r requirements.txt
```

### Bước 2.4: Cấu hình Token

Đây là bước quan trọng để bot có thể hoạt động.

1.  Tạo một file mới tên là `.env` trong thư mục gốc của dự án.
2.  Mở file `.env` và thêm vào dòng sau, thay thế bằng token thật của bạn:
    ```env
    BOT_TOKEN="123456:ABC-DEF1234ghIkl-zyx57W2v1u123ew11"
    ```

## 3\. Chạy Bot

Sau khi hoàn tất các bước trên, khởi chạy bot bằng lệnh:

```bash
python main.py
```

Nếu bạn thấy thông báo `Bot đang chạy...`, nghĩa là mọi thứ đã thành công. Hãy mở Telegram và bắt đầu trò chuyện với bot của bạn\!
