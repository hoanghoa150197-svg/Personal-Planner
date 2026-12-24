# V2.22 — Kiểm thử
- Node --check: toàn bộ script inline trong index.html, đạt.
- Chromium với phiên đăng nhập giả lập, dữ liệu thử và không kết nối Supabase: đạt trường hợp dữ liệu rỗng, 1/2 phiên hoàn thành, loại phiên lịch sử và ngày khác, không còn nút xác nhận phiên trùng ở Dashboard, nút mở Daily đặt ngày hôm nay và bộ lọc tất cả, Timeline và bộ lọc Daily vẫn hiện, gọi hàm cập nhật thời gian không lỗi.
- Kiểm tra viewport 390 và 1440 px: không tràn ngang; không có pageerror trong các kịch bản trên.
- Chưa kiểm thử Supabase thật, toàn bộ luồng sửa/xóa công việc, hoặc đánh giá trực quan đầy đủ trên thiết bị vật lý.
- Không sửa schema, khóa lưu, hàm đồng bộ, hay hàm renderDailyPlanner. CSS mới chỉ áp dụng Dashboard.
