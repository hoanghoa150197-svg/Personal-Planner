# Personal Planner V2.21 — Unified Status, Task Display & Cross-Tab Consistency

## Phạm vi
Nâng cấp trên index.html V2.20 đang chạy thực tế. Giữ schema, khóa dữ liệu, Supabase, quy tắc công việc lá có một lịch hiện hành, tiến độ đầu ra và lịch sử. Không thay đổi các file index phiên bản cũ; app.js và styles.css legacy được giữ nguyên. Không viết lại toàn bộ ứng dụng.

## Quy tắc
- Registry trạng thái duy nhất: chưa xếp lịch #9ca3af; chưa đến #3b82f6; đang thực hiện #8b5cf6; hoàn thành #22c55e; chưa hoàn thành #eab308; quá giờ chưa xác nhận #ef4444; bỏ lỡ #991b1b; đã dời lịch #f59e0b (lịch sử). current/running giữ mã nội bộ cũ nhưng chung nhãn và màu. Quá hạn chót vẫn độc lập. Không chuyển quá giờ thành bỏ lỡ tự động.
- Chưa xong = đang thực hiện, quá giờ chưa xác nhận, chưa hoàn thành, bỏ lỡ. Chưa đến và chưa xếp lịch không thuộc nhóm này.
- Mô tả lấy từ description, một dòng theo chiều rộng thực tế, mở/thu gọn; dữ liệu được escape HTML. Breadcrumb dùng màu xanh xám, cỡ chữ nhỏ, dấu phân cấp. Tree View không lặp breadcrumb. Lịch sử lưu trữ không chèn mô tả hiện tại vào bản ghi lịch sử.
- Bộ lọc thời gian chỉ ở Tất cả; Dropdown Không giới hạn, Hôm nay, 3/7/30 ngày gần đây, tháng/năm này, khoảng tùy chỉnh. Giao nhau giữa start/due và khoảng chọn. Bao gồm việc chưa đặt ngày mặc định bật. Nếu chỉ có một ngày, dùng ngày đó làm hai đầu; khoảng tùy chỉnh đảo ngược được chuẩn hóa. Khoảng tùy chỉnh giữ trong phiên, tải lại trở về 7 ngày; các mốc khác giữ thiết lập cũ.
- Bộ lọc kết hợp trạng thái/dự án/từ khóa/ngày; tìm cả tên, mô tả và breadcrumb. Tree giữ nhánh cha phù hợp, không đổi chế độ; Kanban theo trạng thái phiên, nhóm có cột riêng.
- Thống kê giữ ba loại: đầu ra, phiên lịch, thời lượng thực tế. Phạm vi ngày/đối tượng khác nhau có thể cho số khác nhau hợp lệ. Lịch sử dời không tính như một phiên hoàn thành. Không suy thời gian cần làm tiếp từ thời lượng lịch chưa xong.

## Module / Task / Traceability
| ID | Thành phần / hàm | Phạm vi | Kiểm thử |
|---|---|---|---|
| M01/T01 | explorerStates, statusInfo, phaseKey, v28State, taskSchedulePhase, statusBadge | Trạng thái, màu, chú thích | state registry; pending semantics; history fixed |
| M02/T02 | taskDescription, taskBreadcrumb, bindSharedUI | Tree/List/Kanban/Daily, danh sách mục tiêu, dự án, phân bổ, tổng quan, lịch hiện hành, scheduler | list breadcrumbs descriptions; description toggle |
| M03/T03 | taskRangeToolbar, taskMatchesRange, taskVisibleBranches, renderTasks | Dropdown, lọc kết hợp, bảo toàn chế độ | date overlap and undated; filtered tree ancestors; custom dropdown; kanban status filter |
| M04/T04 | renderDailyPlanner, renderDashboard, dailySummary, v28Tick | Trạng thái, số phiên, cập nhật theo giờ | render daily/dashboard; daily partial |
| M05/T05 | eventHTML, renderDayBlock, renderTimeline, v28MiniTimeline, allocationList/Timeline | Calendar, phân bổ, mục tiêu/dự án | calendar five modes; goal three modes; project detail |
| M06/T06 | isSchedulable, v28ReportUI, allocationStats, outcomeBadge | Lịch thông minh, thống kê, lịch sử | scheduler eligibility; history fixed; render reports/history |
| M07/T07 | schema, account, local storage, sync | Không sửa cấu trúc lưu trữ hoặc cơ chế xác thực | render account/settings; đồng bộ thật chưa kiểm thử |

## Dependency Map
Dữ liệu db.tasks/db.blocks/db.sessionHistory → logic kết quả/tiến độ hiện hữu + v28State/taskSchedulePhase → registry chung → giao diện trạng thái và bộ lọc. taskDescription/taskBreadcrumb → các trình kết xuất danh sách. taskRangeBounds/taskMatchesRange → renderTasks → tree/list/kanban. Các hàm lưu dữ liệu gốc giữ nguyên. Các module được phân chia logic bên trong index.html, chưa tách thành file JS riêng.

## Giới hạn và nghiệm thu tiếp
Kiểm thử dùng Chromium với fixture cô lập, không kết nối Supabase. Chưa xác nhận đăng nhập thật, ghi/đọc cloud, import/export trên dữ liệu người dùng, xung đột nhiều thiết bị, toàn bộ thao tác lưu/xóa/dời/tạo tiếp nối, giao diện mobile/dark đầy đủ. Màu ở Calendar năm chỉ biểu thị ngày có lịch, không biểu thị từng phiên; Calendar tháng/tuần/ngày/timeline dùng màu chung. Những nhãn lịch sử cũ tại hộp thoại chi tiết có thể còn thuật ngữ cũ. Service worker vốn bị tắt trong index.html; không bật lại trong bản này. Cần kiểm thử nghiệp vụ toàn diện trước khi thay thế bản đang vận hành.
