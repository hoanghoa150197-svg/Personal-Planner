# Báo cáo kiểm thử V2.21

- Node.js: kiểm tra cú pháp JavaScript nhúng chính bằng `node --check`: PASS.
- Chromium headless / Playwright: dữ liệu mẫu cô lập, thay phần khởi tạo xác thực chỉ trong bản fixture tạm thời (không có trong index.html phát hành), chặn mạng. 34 kiểm tra bên dưới PASS. Các kiểm tra render chỉ xác nhận trang dựng được với fixture, không đồng nghĩa toàn bộ chức năng được nghiệm thu.

```text
PASS state registry
PASS pending semantics
PASS history fixed
PASS scheduler eligibility
PASS date overlap and undated
PASS filtered tree ancestors
PASS list breadcrumbs descriptions
PASS description toggle
PASS kanban status filter
PASS custom dropdown
PASS render dashboard
PASS render daily
PASS render tasks
PASS render goals
PASS render projects
PASS render calendar
PASS render allocation
PASS render history
PASS render scheduler
PASS render journal
PASS render knowledge
PASS render reports
PASS render settings
PASS render account
PASS calendar year
PASS calendar month
PASS calendar week
PASS calendar day
PASS calendar timeline
PASS goal tree
PASS goal calendar
PASS goal allocation
PASS project detail
PASS daily partial

```

Chưa thực hiện: đăng nhập/đồng bộ Supabase thật, kiểm thử dữ liệu thật, sao lưu/khôi phục, đầy đủ luồng ghi dữ liệu, kiểm thử nhiều thiết bị, mobile và Dark Mode toàn diện.
