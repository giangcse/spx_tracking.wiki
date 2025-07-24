# ✨ Giới thiệu & Tính năng

## Giới thiệu

**SPX Tracking Bot** là một giải pháp tự động hóa được thiết kế để giải quyết sự bất tiện của việc theo dõi thủ công các đơn hàng Shopee Express (SPX). Thay vì phải truy cập trang web `spx.vn` và nhập mã nhiều lần, bot cho phép người dùng đăng ký mã vận đơn một lần và nhận thông báo tự động mỗi khi có cập nhật mới.

Dự án được xây dựng với mục tiêu đơn giản, hiệu quả và dễ dàng mở rộng.

## Các tính năng chính

* ✅ **Theo dõi tự động nền**
    * Bot sử dụng một tác vụ chạy nền (`APScheduler`) để kiểm tra định kỳ tất cả các đơn hàng đang được theo dõi. Tần suất mặc định là 15 phút, có thể tùy chỉnh trong file `config.py`.
    * Cơ chế này đảm bảo người dùng không bỏ lỡ bất kỳ cập nhật nào mà không cần tương tác thủ công.

* 🔔 **Thông báo trạng thái mới tức thì**
    * Để tránh gửi thông báo trùng lặp, bot lưu lại thời gian của trạng thái cuối cùng (`last_update_time`) trong database.
    * Chỉ khi API trả về một trạng thái có thời gian mới hơn, bot mới gửi thông báo đến người dùng. Điều này đảm bảo bạn chỉ nhận được thông tin thực sự mới.

* 📜 **Lịch sử vận đơn chi tiết**
    * Lệnh `/history` không chỉ hiển thị mô tả trạng thái mà còn cung cấp thông tin chi tiết về địa điểm (vị trí hiện tại và điểm đến tiếp theo) nếu có, giúp người dùng có cái nhìn toàn cảnh về hành trình đơn hàng.

* 📈 **Tra cứu nhanh**
    * Lệnh `/status` cho phép người dùng tra cứu nhanh trạng thái của bất kỳ mã vận đơn SPX nào, ngay cả khi mã đó chưa được theo dõi.

* 🎉 **Tự động ngừng theo dõi**
    * Khi một đơn hàng được cập nhật với trạng thái "Giao hàng thành công" (milestone_code: 8), bot sẽ tự động gửi một thông báo cuối cùng và xóa mã vận đơn đó khỏi danh sách theo dõi, giúp giữ cho danh sách của người dùng luôn gọn gàng.