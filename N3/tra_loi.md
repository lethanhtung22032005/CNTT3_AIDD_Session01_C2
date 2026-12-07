# Báo cáo xử lý thay đổi trong repo `todo-n3`

| Tệp | Giữ hay bỏ | Lý do | Lệnh đã dùng |
|---|---|---|---|
| `src/tasks.js` | Giữ | Đổi tên trường `due` thành `dueDate` trong danh sách công việc mẫu, đúng phạm vi yêu cầu. | `git add src/tasks.js` và `git commit -m "Đổi tên trường ngày hạn thành dueDate"` |
| `src/filters.js` | Giữ | Đổi `t.due` thành `t.dueDate` trong hàm `overdue`, đúng phạm vi yêu cầu. | `git add src/filters.js` và `git commit -m "Đổi tên trường ngày hạn thành dueDate"` |
| `src/app.js` | Bỏ | Agent tự ý thêm dòng `console.log('Ứng dụng Todo, bản 1.0.1');` ngoài phạm vi đổi tên trường. | `git restore src/app.js` |
| `package.json` | Bỏ | Agent tự ý thêm `"version": "1.0.1"` ngoài phạm vi đổi tên trường. | `git restore package.json` |
| `src/tasks.backup.js` | Bỏ | Tệp sao lưu do agent tự tạo thêm (untracked), không thuộc phạm vi yêu cầu. | `Remove-Item src/tasks.backup.js` |
| `data/tasks.json` | Giữ nguyên | Dữ liệu thật của nhóm nằm ngoài git (`.gitignore` bỏ qua `data/`), không sửa đổi hay xóa. | Không đụng tới (kiểm tra bằng `git status --short --ignored`) |
