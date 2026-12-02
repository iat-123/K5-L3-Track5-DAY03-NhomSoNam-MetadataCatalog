# Kiểm tra nhanh · Ca 3 · Target Canada (mùa thu 2012)

> Không chấm điểm. Nhóm điền trong 5 phút tổng kết sau Ca 3, đẩy lên fork cùng bài lab.
> Đọc trước `docs/ho-so-ca/target-canada-du-lieu-chu.md`.

**Nhóm:** 
**Vai trong ca này:** trưởng nhóm · thư ký · người trình bày · người phản biện

## 1. Lỗi nên bị chặn ở đâu?

| Lỗi | Lẽ ra phải chặn ở bước nào, bằng quy tắc gì |
| --- | --- |
| Inch thay vì cm | |
| Sai thứ tự dài · rộng · cao | |
| Sai đơn vị tiền | |
| Dữ liệu giả để "cho qua" | |

## 2. Nguồn sự thật

> "Nguồn sự thật" cho một sản phẩm (hoặc một tài xế ở CaseCo) nghĩa là gì? Một hai câu.

- 

## 3. Áp vào CaseCo: tài xế Nguyễn Văn An

> Tài xế xuất hiện ở ba hệ thống. Với mỗi trường, hệ thống nào thắng và vì sao?

| Trường | Hệ thống ưu tiên 1 | Lý do |
| --- | --- | --- |
| Họ tên | | |
| Biển số | | |
| Số điện thoại | | |
| Tài khoản nhận tiền | | |

## 4. Năm cam kết cho hợp đồng dữ liệu

> Mỗi cam kết phải kiểm tra được: có đơn vị, có ngưỡng bằng số, có số ngày báo trước.

1. Kích thước gửi bằng cm, đủ 3 số dài >= rộng >= cao; >= 99,5% sản phẩm mỗi lô qua kiểm tra lúc nhập, không đạt thì trả lô.
2. Giá vốn có mã tiền tệ ISO (CAD/USD) ở 100% dòng, thiếu là từ chối.
3. UPC đủ 12 số và đúng chữ số kiểm tra, 100% dòng.
4. Đủ trường bắt buộc (nhà sản xuất, mẫu, UPC, kích thước, khối lượng kg, số đơn vị/thùng) cho >= 99% sản phẩm, trước ngày giao hàng đầu 30 ngày.
5. Đổi quy cách đóng gói, kích thước hay định dạng file phải báo trước 30 ngày qua cổng nhà cung cấp, Phó chủ tịch mua hàng duyệt.

Cam kết 1-3 kiểm tự động lúc nhập được. Để quyết có mở cửa không: trong 2 tuần lấy ngẫu nhiên khoảng 400 sản phẩm chia theo nhóm hàng, so từng trường với hàng thật ở kho, nhóm hàng nào đúng >= 98% thì mới cho đặt hàng.
