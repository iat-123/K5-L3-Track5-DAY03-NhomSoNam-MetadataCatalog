# Golden record · Tài xế

> Ví dụ hư cấu ở CaseCo. Ba hệ thống cùng giữ thông tin tài xế: `tai_xe_ung_dung`, `tai_xe_ho_so`, `tai_xe_thanh_toan`. File này ghi quy tắc chọn nguồn (survivorship) cho từng trường.

**Owner của dữ liệu tài xế:** Trưởng nhóm Quản lý tài xế
**Steward:** Steward dữ liệu tài xế

| Trường | Nguồn ưu tiên 1 | Nguồn ưu tiên 2 | Khi hai nguồn mâu thuẫn |
| :---- | :---- | :---- | :---- |
| Họ tên | Hồ sơ giấy tờ | Ứng dụng tài xế | Bỏ dấu \+ viết thường rồi so. Giống thì lấy bản có dấu của hồ sơ. Khác thì vẫn giữ hồ sơ, đánh dấu chờ xác minh, steward kiểm lại giấy tờ trong 3 ngày làm việc. Không lấy bản nào chỉ vì nó mới hơn |
| Số điện thoại liên lạc | Ứng dụng tài xế | Hồ sơ giấy tờ | Lấy số trên app nếu đã xác thực OTP và mới hơn hồ sơ, không thì giữ hồ sơ. Số bên thanh toán (TX0023 là 802\) không dùng để liên lạc, khác thì báo Tài chính kiểm |
| Biển số xe | Hồ sơ giấy tờ | Ứng dụng tài xế | Giữ hồ sơ (TX0023: 51A-xxx.12, hồ sơ 6/2025 mới hơn app 12/2024). App khác hồ sơ thì Nhóm QLTX yêu cầu tài xế nộp giấy đăng ký xe trong 7 ngày. Biển số sai định dạng (vd 29D--xxx.87) thì loại |
| Tài khoản nhận tiền | Hệ thống thanh toán | Hồ sơ giấy tờ | Chỉ thanh toán có tài khoản nên không gộp tự động. Tên chủ tài khoản phải khớp họ tên golden record, không khớp thì tạm giữ tiền, steward gọi xác nhận, Trưởng khối Tài chính duyệt rồi mới chi. Đổi tài khoản phải có OTP và chờ 24h mới chi lần đầu |

## Bản ghi trùng

Ứng dụng tài xế có các mã kết thúc bằng `-B`: cùng một người đăng ký hai lần. Quy tắc gộp của nhóm:

- Coi là 1 người khi mã \-B và mã gốc trùng sđt và trùng tên (sau khi bỏ dấu), biển số để kiểm thêm; 5 cặp TX0007, TX0031, TX0058, TX0084, TX0102 đều khớp. Giữ mã gốc vì hồ sơ và thanh toán chỉ biết mã gốc, mã \-B khóa lại chứ không xóa, lưu bảng map mã cũ \-\> mã giữ lại. Chuyến cũ của mã \-B map sang mã gốc qua bảng map (hiện chưa có chuyến nào dùng mã \-B). Steward dữ liệu tài xế đề xuất, Trưởng nhóm Quản lý tài xế duyệt; cặp nào lệch sđt hoặc tên thì phải gọi hỏi tài xế, không gộp tự động
