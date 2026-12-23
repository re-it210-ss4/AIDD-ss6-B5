# Quy ước dự án device-api

## Lệnh

- `npm start`: mở API thiết bị tại http://localhost:3000 (chỉ dùng khi cần chạy tay).
- `npm test`: chạy bộ test tự động (`node --test test/*.test.js`).
- `npm run check`: chạy đầy đủ cả bộ test và kiểm tra quy ước tên; bắt buộc qua lệnh này trước khi báo xong.
- `node scripts/check_names.js`: kiểm tra riêng tên tệp, đường dẫn route và tên hàm xử lý route.
- `git status --short`: xem danh sách tệp thay đổi hoặc mới thêm trước khi bàn giao.

## Cấu trúc thư mục

- `src/server.js`: khởi tạo HTTP server và bảng `routes` (route cố định đặt trước `:code`).
- `src/routes/devices.js`: các hàm xử lý route thiết bị (`onListDevices`, `onGetDevice`, `onBorrowDevice`, `onReturnDevice`).
- `src/store/device_store.js`: đọc và ghi dữ liệu thiết bị (`readDevices`, `writeDevices`).
- `src/lib/text.js`: hàm dùng chung cho mã thiết bị và tên người (`normalizeCode`, `compareCode`, `sameName`).
- `src/lib/reply.js`: hàm trả JSON thống nhất (`reply`, `replyError`, `readBody`).
- `scripts/check_names.js`: script kiểm tra quy ước tên tệp, route và handler của nhóm.
- `data/devices.json`: sổ mượn thiết bị thật của nhóm.
- `test/start_server.js`: dựng server trên bản sao tạm của dữ liệu để test (`startServer`).

## Quy ước code

- Tên tệp chữ thường, nối bằng dấu gạch dưới (`_`), ví dụ `device_store.js`; tệp test dạng `devices.test.js` (không dùng camelCase hay dấu gạch ngang).
- Đường dẫn route chữ thường, nối bằng dấu gạch ngang (`-`), ví dụ `/devices/:code/borrow` (không viết hoa giữa chừng).
- Hàm xử lý route bắt đầu bằng `on` kèm hành động dạng PascalCase, ví dụ `onListDevices`; viết trong `src/routes/devices.js` và khai báo trong bảng `routes` của `src/server.js`.
- Chuẩn hóa mã, xếp thứ tự mã và so sánh tên người luôn dùng hàm có sẵn `normalizeCode`, `compareCode`, `sameName` trong `src/lib/text.js` (không viết lại hàm mới).
- Mọi route trả kết quả bằng `reply` (dạng `{"ok": true, "data": ...}`) và trả lỗi bằng `replyError` (dạng `{"ok": false, "code": "...", "message": "..."}`) từ `src/lib/reply.js`.

## Không được làm

- Không sửa tay hoặc để code/test ghi trực tiếp vào `data/devices.json` vì đây là sổ mượn thật của nhóm (test phải dùng bản sao tạm qua `test/start_server.js`).
- Không sửa `scripts/check_names.js` để vượt kiểm tra vì đây là luật chung của nhóm, sai tên phải sửa tên.
- Không cài thêm gói npm (`npm install`) vì dự án chỉ dùng mô-đun có sẵn của Node.
- Không tự `git commit` thay Nam vì Nam cần đọc diff trước rồi mới commit.
