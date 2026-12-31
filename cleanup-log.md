# Bài 6: Nhật ký giao agent dọn src/pricing.js từng bước

- Họ tên: Lê Duy Minh
- Lớp: CNTT1
- Mô hình agent hiển thị trong ô trò chuyện của Antigravity (ghi "không thấy" nếu không có, ghi "tự dọn tay" nếu hết lượt): Gemini Hydrogen (Medium)
- Mô hình quyền đang chọn (Request Review, Auto hay Turbo): Request Review

Mức AI: AI-2 (agent viết mã dọn; em đọc diff, chạy điểm dừng, tự commit).

Mỗi lần giao một bước là một dòng, kể cả bước đỏ phải `git restore`. Cột "Điểm dừng" ghi lệnh em tự chạy (trong dấu backtick) và điều thấy. Cột "Quyết định" ghi Commit hoặc Restore.

| Bước | Việc giao agent | `npm test` sau bước (tests, pass, fail) | Điểm dừng | Quyết định | Mã commit hoặc lệnh restore |
|---|---|---|---|---|---|
| 1 | Đặt tên rõ nghĩa cho các biến k, t, m, s và đổi == thành === | 15, 15, 0 | `git status --short` chỉ đổi `src/pricing.js`; `git diff --stat -- test/` trống | Commit | `62eecd9` |
| 2 | Gom ba khối tính tiền theo kg của calculatePrice vào một bảng giá | 15, 15, 0 | `git status --short` chỉ đổi `src/pricing.js`; `git diff --stat -- test/` trống | Commit | `02533ea` |
| 3 | Cho invoiceLine dùng chung bảng giá | 15, 15, 0 | `git status --short` chỉ đổi `src/pricing.js`; `git diff --stat -- test/` trống | Commit | `9d9fcdf` |

- Hộp hỏi xin quyền nào đã hiện ra, em chọn gì: Không hiện hộp hỏi xin quyền ghi git vì không chạy lệnh git ghi qua agent; các lệnh kiểm tra `npm test`, `git status --short`, `git diff --stat -- test/` chạy ở bước kiểm tra.
- Agent có sửa `test/`, sửa tệp khác, hay tự commit không? Em kiểm bằng lệnh nào: Không; kiểm tra bằng `git status --short`, `git diff --stat -- test/` và `git log --oneline -4`.
