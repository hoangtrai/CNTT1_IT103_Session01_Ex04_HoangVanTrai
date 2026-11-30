**Bước 1: Liệt kê 4 lỗi thiết kế trong bản wireframe cũ**

1.  **Thanh tiêu đề thiếu nút Quay lại (Back) & dùng tiếng Anh ("Order Tracking"):** Vi phạm nguyên tắc **Heuristic #3 (Quyền kiểm soát và sự tự do của người dùng)** vì không có lối thoát quay về trang chủ, đồng thời sai quy chuẩn nội dung tiếng Việt thực tế.
    
2.  **Tiến trình đơn hàng chỉ hiện dòng chữ tĩnh "Processing...":** Vi phạm nguyên tắc **Heuristic #1 (Hiển thị trạng thái hệ thống)** do người dùng không biết đơn đang ở chặng mấy, ai đang xử lý và bao lâu nữa nhận được hàng.
    
3.  **Nút Hủy đơn đặt sát nút Liên hệ hỗ trợ và cho phép bấm tự do khi quán đã nấu:** Vi phạm nguyên tắc **Heuristic #5 (Phòng ngừa lỗi)** và sai quy tắc nghiệp vụ (từ chặng 2 trở đi phải khóa nút hủy, đặt sát dễ gây bấm nhầm).
    
4.  **Nút Gọi điện / Nhắn tin kích thước nhỏ ($32 \times 32$ dp), dùng màu cam và chữ giả ("Lorem Ipsum"):** Vi phạm **quy chuẩn thiết kế di động** (vùng chạm tối thiểu phải đạt $48 \times 48$ dp) và sai quy chuẩn Wireframe Low-Fidelity (chỉ dùng trắng - đen - xám, không dùng chữ giả).
5. **Bước 3: Phân biệt UI và UX**

Việc khóa nút Hủy đơn và đặt tách xa nút Liên hệ hỗ trợ thuộc phạm vi **UX (Trải nghiệm người dùng)** vì nó giải quyết luồng nghiệp vụ, bảo vệ quyền lợi của quán ăn và ngăn chặn hành vi bấm nhầm gây lỗi cho người dùng trong quá trình sử dụng.
