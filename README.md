# Hũ chi tiêu

Trang web ghi chép chi tiêu theo hũ, giao diện dành cho người yêu mèo. Mỗi hũ là một bé mèo, bụng đầy vơi và nét mặt thay đổi theo số tiền còn lại.

## Tính năng

- Tạo nhiều hũ, chọn màu, đặt mục tiêu
- Nạp tiền, tiêu tiền kèm ghi chú và ngày
- Chuyển tiền giữa các hũ
- Sửa, xóa, hoàn tác giao dịch
- Lọc theo tháng, theo loại, tìm theo ghi chú
- Tải lịch sử ra file CSV
- Sao lưu và khôi phục bằng file JSON
- Tự đổi giao diện sáng, tối theo máy

## Cách dùng

Toàn bộ trang nằm trong một file `index.html`, không cần cài đặt gì thêm. Tải file về rồi mở bằng trình duyệt là chạy. Khi có mạng, trang tải thêm phông chữ từ Google Fonts.

## Đưa lên GitHub Pages

1. Tạo một repository mới trên GitHub.
2. Chọn **Add file**, **Upload files**, rồi tải lên `index.html` và `README.md`.
3. Vào **Settings**, **Pages**. Ở mục **Branch**, chọn `main`, thư mục `/ (root)`, rồi bấm **Save**.
4. Đợi vài phút, trang sẽ có ở địa chỉ `https://<tên-tài-khoản>.github.io/<tên-repository>/`.

GitHub Pages với tài khoản miễn phí cần repository ở chế độ công khai.

## Dữ liệu nằm ở đâu

Khi chạy trên GitHub Pages hoặc mở từ máy, dữ liệu chỉ nằm trong trình duyệt đang dùng (`localStorage`). Dữ liệu không được gửi lên GitHub và không tự đồng bộ giữa các thiết bị. Nếu xóa dữ liệu duyệt web, sổ cũng mất theo.

Để giữ an toàn hoặc chuyển sang máy khác, bấm **Sao lưu** để tải file JSON, rồi bấm **Khôi phục** ở máy mới. Khôi phục chỉ thêm những mục còn thiếu, không ghi đè mục đang có.

Không tải file sao lưu lên repository công khai, vì trong đó có toàn bộ chi tiêu của bạn.
