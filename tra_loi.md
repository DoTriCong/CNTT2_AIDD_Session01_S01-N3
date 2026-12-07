# Phân tích thay đổi của agent

## Bảng quyết định

| Tệp | Giữ hay bỏ | Lý do | Lệnh đã dùng |
|-----|-----------|-------|--------------|
| package.json | Bỏ | Agent thêm trường "version": "1.0.1" không được yêu cầu | git restore package.json |
| src/app.js | Bỏ | Agent thêm console.log('Ứng dụng Todo, bản 1.0.1') không được yêu cầu | git restore src/app.js |
| src/filters.js | Giữ | Chứa đổi tên trường due thành dueDate trong hàm overdue (đúng yêu cầu) | git add src/filters.js |
| src/tasks.js | Giữ | Chứa đổi tên trường due thành dueDate trong mảng tasks (đúng yêu cầu) | git add src/tasks.js |
| src/tasks.backup.js | Bỏ | Tệp thừa do agent tạo, không cần thiết | del src\tasks.backup.js |
| data/ | Giữ nguyên | Thư mục dữ liệu thật của nhóm, nằm ngoài git, không được sửa | (không cần lệnh) |

## Kết quả cuối cùng

- Commit mới chỉ chứa 2 tệp: src/filters.js và src/tasks.js
- Thông điệp commit: "Đổi tên trường ngày hạn thành dueDate"
- Tất cả thay đổi khác đã được hoàn nguyên
- data/tasks.json giữ nguyên (không bị sửa)
- Test vẫn qua: 4/4
