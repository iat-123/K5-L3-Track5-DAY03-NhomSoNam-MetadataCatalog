# Data contract · Bảng dữ liệu chuyến đi (`chuyen_di`)

> Ví dụ hư cấu ở CaseCo. Hợp đồng giữa bên tạo dữ liệu và các bên dùng. Thay đổi hợp đồng là một quyết định: ghi vào `capstone/quyet-dinh/`.

**Bên tạo (owner):** Trưởng khối Vận hành
**Custodian:** Data Engineering
**Phiên bản:** 1.0
**Ngày hiệu lực:** 2026-12-07

## Schema và ý nghĩa

| Trường | Kiểu | Bắt buộc | Ý nghĩa |
| --- | --- | --- | --- |
| chuyen_id | văn bản | Có | Mã chuyến, duy nhất |
| hanh_khach_id | văn bản | Có | Mã hành khách |
| tai_xe_id | văn bản | | Mã tài xế; trống nếu hủy trước khi có tài xế nhận |
| kenh | văn bản | Có | ung_dung, doi_tac hoặc doanh_nghiep |
| doi_tac_id | văn bản | | Mã đối tác khi kenh là doi_tac |
| trang_thai | văn bản | Có | hoan_thanh hoặc huy |
| dat_luc | thời điểm | Có | Lúc khách đặt, giờ Việt Nam |
| ket_thuc_luc | thời điểm | | Lúc tài xế bấm kết thúc chuyến |
| gia_cuoc_vnd | số nguyên | | Giá cước khách phải trả, đơn vị đồng (VND), số nguyên, không ghi theo nghìn đồng. Chốt lúc kết thúc chuyến, không sửa sau đó (điều chỉnh thì đi qua hoàn tiền). Bắt buộc khi hoan_thanh, để trống khi huy. Không phải tiền thu thật (tiền thu thật là so_tien bên thanh_toan) |

## Chất lượng

| Quy tắc | Ngưỡng | Đo bằng |
| --- | --- | --- |
| Chuyến hoàn thành phải có gia_cuoc_vnd | >= 99,5% mỗi ngày | Query đếm chạy mỗi đêm |
| gia_cuoc_vnd từ 10.000 đến 5.000.000 | >= 99,9% chuyến hoàn thành mỗi ngày, thấp hơn thì dừng không đẩy sang stg | Query đếm mỗi đêm (bắt được kiểu ghi 135 thay vì 135.000) |
| kenh chỉ có ung_dung, doi_tac, doanh_nghiep; doi_tac thì phải có doi_tac_id | 100% | Query đếm giá trị lạ và dòng thiếu doi_tac_id mỗi đêm |

## Thay đổi

**Báo trước (ngày):** 14
**Báo qua:** Kênh #data-thay-doi + email cho người nhận ở bảng Bên dùng
**Ai duyệt thay đổi:** Chủ tịch hội đồng dữ liệu

## Bên dùng

| Bên dùng | Dùng vào việc gì | Người nhận thông báo |
| --- | --- | --- |
| Khối Tài chính | Ghép với thanh_toan ra doanh thu theo kênh, đối soát giá cước với tiền thu | Trưởng khối Tài chính |
| Khối Vận hành | Đếm chuyến hoàn thành/hủy mỗi ngày, điều phối tài xế | Trưởng khối Vận hành |
| Marketing | Xem doanh thu, số chuyến theo kênh để chia ngân sách sáng thứ 2 | Trưởng Marketing |
| Nhóm Phân tích kinh doanh | Làm mới dashboard doanh thu sáng thứ 2, phân tích theo kênh/đối tác | Trưởng nhóm Phân tích kinh doanh |
