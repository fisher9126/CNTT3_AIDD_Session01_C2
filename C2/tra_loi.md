# C2. Mở lại việc đã xong

## Giải thích bản agent đề xuất

- `function reopen(list, id) {`: Khai báo hàm nhận danh sách và mã việc cần mở lại; đúng với đầu vào yêu cầu.
- `const task = list.find((t) => t.id === id);`: Tìm việc có mã trùng; nếu không có mã đó thì `task` là `undefined`, nên chưa xử lý an toàn trường hợp T9.
- `task.done = false;`: Đổi trạng thái trực tiếp trên việc trong danh sách gốc, vi phạm yêu cầu giữ nguyên danh sách gốc.
- `console.log("list: ", list);`: In danh sách ra console ngoài yêu cầu và có thể gây nhiễu khi dùng hàm.
- `return list;`: Trả lại chính danh sách gốc thay vì mảng mới; cũng có thể lỗi trước đó nếu mã không tồn tại.
- `}`: Kết thúc hàm.

## Cách sửa

Hàm đã sửa dùng `map` để luôn tạo mảng mới. Với mã khớp, nó tạo một đối tượng mới có `done: false`; các việc khác được giữ nguyên và không sửa danh sách gốc. Nếu mã không có trong danh sách, kết quả vẫn là mảng mới có cùng nội dung.

| Lời gọi | Bản trả về | Danh sách gốc sau lời gọi |
|---|---|---|
| `reopen(tasks, 'T3')` | 8 việc; T3 chưa xong | T3 vẫn đã xong |
| `reopen(tasks, 'T9')` | 8 việc như cũ, không báo lỗi | Không đổi |
