# Từ điển Tiếng Tiều

Website tra từ tiếng Triều Châu (Tiều): tra theo chữ Hán, phiên âm chuẩn, phiên âm bồi, nghĩa tiếng Việt hoặc tiếng Phổ Thông.

Toàn bộ dữ liệu nằm trong file **`tu-dien.xlsx`**. Website đọc thẳng file này, nên muốn bổ sung từ thì chỉ cần thay file.

## Cập nhật từ điển

**Cách nhanh (ngay trên website):** mở trang **Cập nhật dữ liệu** (biểu tượng mũi tên lên), chọn file Excel, xem trước rồi bấm **Đăng lên website**. Lần đầu cần dán một mã truy cập GitHub; cách tạo mã có hướng dẫn ngay trên trang đó.

- *Thêm vào dữ liệu hiện có*: chỉ thêm từ mới, bỏ qua từ đã có (trùng chữ Hán + phiên âm + nghĩa 1).
- *Thay toàn bộ bằng file này*: dùng khi file là bản đầy đủ nhất, kể cả các chỗ đã sửa.

**Cách thủ công:** đổi tên file thành đúng `tu-dien.xlsx`, vào kho này bấm **Add file → Upload files**, kéo file vào rồi bấm **Commit changes**.

Website hiện dữ liệu mới sau khoảng 1–2 phút (bấm Ctrl + F5 nếu chưa thấy).

## Cấu trúc cột trong file Excel

Dòng đầu là tiêu đề. Các cột lần lượt là:

Mục lục · Tiếng Tiều · Phiên âm chuẩn · Phiên âm đã đổi dấu · Phiên âm bồi đã đổi dấu · (cột F: phiên âm bồi gốc) · Nghĩa tiếng Việt 1 · Nghĩa tiếng Việt 2 · Tiếng Trung Phổ Thông · Từ loại · Lượng từ · Ví dụ tiếng Tiều · Phiên âm bồi ví dụ · Dịch nghĩa ví dụ · Ví dụ bằng tiếng Phổ Thông · Xem thêm · Ghi chú

- Trong câu ví dụ, dùng `~` để thay cho từ chính.
- Website đọc mọi sheet trong file. Dòng không có chữ Hán, phiên âm hay nghĩa sẽ bị bỏ qua.
