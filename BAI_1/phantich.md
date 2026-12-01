Code cũ bị lỗi 
+ bỏ sót đơn cuối cùng , danh sách có 4 đơn thì chỉ chạy đến 3 
len(orders) - 1  , 
+ vòng lặp vô hạn khi gặp đơn có trạng thái đã hủy 
không tăng "i" mà chạy continue 
+ Không tìm thấy trả về None chứ không phải -1