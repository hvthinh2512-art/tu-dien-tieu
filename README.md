# Từ điển Tiếng Tiều

Website tra từ tiếng Triều Châu (Tiều): tra theo chữ Hán, phiên âm chuẩn, phiên âm bồi, nghĩa tiếng Việt hoặc tiếng Phổ Thông.

Toàn bộ dữ liệu nằm trong file **`tu-dien.xlsx`**. Website đọc thẳng file này, nên muốn bổ sung từ thì chỉ cần thay file.

## Cập nhật từ điển

Vào mục **Quản trị** ở thanh dưới, đăng nhập bằng mật khẩu quản trị, chọn file Excel, xem trước rồi bấm **Đăng lên website**. Lần đầu vào Quản trị, trang hỏi tạo mật khẩu và mã GitHub; mã được mã hoá bằng mật khẩu và lưu trong `admin.json`.

- *Thêm vào dữ liệu hiện có*: chỉ thêm từ mới (trùng chữ Hán + phiên âm + nghĩa 1 thì bỏ qua).
- *Thay toàn bộ bằng file này*: khi file là bản đầy đủ nhất.
- File nhiều sheet: chỉ đọc sheet có dòng tiêu đề từ điển, bỏ qua sheet ghi chú.

Các file dữ liệu: `tu-dien.xlsx` (bản gốc) và `tu-dien.json` (bản gọn để trang tải nhanh, tự tạo lại mỗi lần đăng). Nếu thay `tu-dien.xlsx` bằng tay trên GitHub, trang tự nhận ra và đọc file Excel.

## Cấu trúc cột trong file Excel

Dòng đầu là tiêu đề. Các cột lần lượt là:

Mục lục · Tiếng Tiều · Phiên âm chuẩn · Phiên âm đã đổi dấu · Phiên âm bồi đã đổi dấu · (cột F: phiên âm bồi gốc) · Nghĩa tiếng Việt 1 · Nghĩa tiếng Việt 2 · Tiếng Trung Phổ Thông · Từ loại · Lượng từ · Ví dụ tiếng Tiều · Phiên âm bồi ví dụ · Dịch nghĩa ví dụ · Ví dụ bằng tiếng Phổ Thông · Xem thêm · Ghi chú

- Trong câu ví dụ, dùng `~` để thay cho từ chính.
- Website đọc mọi sheet trong file. Dòng không có chữ Hán, phiên âm hay nghĩa sẽ bị bỏ qua.
