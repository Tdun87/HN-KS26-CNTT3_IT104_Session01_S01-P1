# S01-P1: Ba địa chỉ của trang đăng ký phòng tự học

## 1. Dự đoán kết quả mở từng địa chỉ

| Địa chỉ | Ai mở được | Trình duyệt hiện gì | Vì sao |
| :--- | :--- | :--- | :--- |
| A | Chỉ máy có tệp ở đúng đường dẫn đó | Máy Vy hiện trang web; máy người khác báo lỗi không tìm thấy tệp (`ERR_FILE_NOT_FOUND`). | Giao thức `file:///` chỉ đọc file trực tiếp từ ổ cứng cục bộ trên máy đang mở, không đi qua mạng. |
| B | Bất kỳ ai có kết nối mạng | Hiển thị đúng trang đăng ký phòng tự học. | Tệp đã đặt lên máy chủ công khai qua giao thức `https://`, đúng tên miền và đường dẫn. |
| C | Bất kỳ ai có mạng đều kết nối tới máy chủ được nhưng không xem được trang | Trang báo lỗi không tìm thấy tài nguyên (**404 Not Found**). | Tên tệp bị gõ sai (thiếu chữ `e` thành `indx.html`) nên máy chủ không tìm thấy tệp tương ứng. |

## 2. Phân tách ba phần của địa chỉ B
- **Giao thức (`https://`):** Quy định cách thức và quy tắc bảo mật để trình duyệt giao tiếp với máy chủ.
- **Tên miền (`kytucxa.example`):** Xác định địa chỉ máy chủ đang lưu trữ trang web trên Internet.
- **Đường dẫn (`/phong-tu-hoc/index.html`):** Chỉ định vị trí thư mục và tên tệp cụ thể cần lấy trên máy chủ.

## 3. Tự kiểm địa chỉ `file:///` không tồn tại
- Mã lỗi trình duyệt hiển thị: `ERR_FILE_NOT_FOUND` *(thay bằng mã thực tế khi bạn gõ thử đường dẫn `file:///` bất kỳ trên máy)*.

## 4. Địa chỉ chọn dán lên bảng tin
- **Chọn địa chỉ B** (`https://kytucxa.example/phong-tu-hoc/index.html`) vì đây là địa chỉ duy nhất nằm trên máy chủ công khai và viết đúng tên tệp nên mọi sinh viên đều truy cập được.