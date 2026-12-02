# Kiểm tra nhanh · Ca 3 · Target Canada (mùa thu 2012)

> Không chấm điểm. Nhóm điền trong 5 phút tổng kết sau Ca 3, đẩy lên fork cùng bài lab.
> Đọc trước `docs/ho-so-ca/target-canada-du-lieu-chu.md`.

**Nhóm:** Nhóm Số Năm
**Vai trong ca này:** trưởng nhóm ngocsangnguyen · thư ký doanlong9304 · người trình bày iat-123 · người phản biện daothithuphuong-1801, CapybaraSlayer96

Nhóm chọn C (mở có điều kiện). Owner dữ liệu sản phẩm nên là Phó chủ tịch phụ trách mua hàng vì khối mua hàng quyết bán gì và chịu hậu quả khi sai. IT chỉ vận hành SAP (custodian). Nhà cung cấp tạo dữ liệu, ràng buộc bằng hợp đồng, nhưng không làm owner được.

## 1. Lỗi nên bị chặn ở đâu?

| Lỗi | Lẽ ra phải chặn ở bước nào, bằng quy tắc gì |
| --- | --- |
| Inch thay vì cm | Lúc nhà cung cấp gửi và lúc nhập SAP: bắt buộc có cột đơn vị, chỉ nhận cm; kích thước lệch bất thường so với các mặt hàng cùng nhóm thì giữ lại cho người mua hàng xác nhận |
| Sai thứ tự dài · rộng · cao | Lúc nhập: bắt dài >= rộng >= cao, thể tích phải khớp với thùng và số đơn vị/thùng (sai số 5%), sai thì không cho lưu |
| Sai đơn vị tiền | Lúc gửi: bắt buộc mã tiền tệ (CAD/USD), không tự đoán; lúc nhập: giá vốn lệch hơn 30% so với giá bên Mỹ đã quy đổi thì giữ lại |
| Dữ liệu giả để "cho qua" | Lúc nhập và trước khi đặt hàng: chặn giá trị kiểu 0, 999, TBD, test, UPC toàn số 0, kiểm chữ số kiểm tra của UPC; chưa "đã kiểm chứng" thì không cho đặt hàng |

## 2. Nguồn sự thật

> "Nguồn sự thật" cho một sản phẩm (hoặc một tài xế ở CaseCo) nghĩa là gì? Một hai câu.

- Là bản ghi đã kiểm chứng mà mọi bộ phận phải dùng chung, mỗi trường lấy từ nơi nó được xác minh hoặc sinh ra theo quy tắc viết sẵn. Gọi theo bài hôm nay là golden record. Không phải cứ bản mới nhất là đúng.

## 3. Áp vào CaseCo: tài xế Nguyễn Văn An

> Tài xế xuất hiện ở ba hệ thống. Với mỗi trường, hệ thống nào thắng và vì sao?

| Trường | Hệ thống ưu tiên 1 | Lý do |
| --- | --- | --- |
| Họ tên | Hồ sơ tài xế | Đã kiểm giấy tờ, có dấu. 3 bản bỏ dấu thì giống nhau |
| Biển số | Hồ sơ tài xế | Đã kiểm giấy đăng ký xe, cập nhật 9/2026 |
| Số điện thoại | Ứng dụng tài xế (có OTP) | Tài xế tự sửa ở đây và khớp hồ sơ. Số 0938 bên thanh toán khác thì phải hỏi lại, không lấy chỉ vì mới hơn |
| Tài khoản nhận tiền | Hệ thống thanh toán | Chỉ ở đây có, tiền cũng đi ra từ đây. Không gộp tự động, tên chủ tài khoản phải khớp hồ sơ |

## 4. Năm cam kết cho hợp đồng dữ liệu

> Mỗi cam kết phải kiểm tra được: có đơn vị, có ngưỡng bằng số, có số ngày báo trước.

1. Kích thước gửi bằng cm, đủ 3 số dài >= rộng >= cao; >= 99,5% sản phẩm mỗi lô qua kiểm tra lúc nhập, không đạt thì trả lô.
2. Giá vốn có mã tiền tệ ISO (CAD/USD) ở 100% dòng, thiếu là từ chối.
3. UPC đủ 12 số và đúng chữ số kiểm tra, 100% dòng.
4. Đủ trường bắt buộc (nhà sản xuất, mẫu, UPC, kích thước, khối lượng kg, số đơn vị/thùng) cho >= 99% sản phẩm, trước ngày giao hàng đầu 30 ngày.
5. Đổi quy cách đóng gói, kích thước hay định dạng file phải báo trước 30 ngày qua cổng nhà cung cấp, Phó chủ tịch mua hàng duyệt.

Cam kết 1-3 kiểm tự động lúc nhập được. Để quyết có mở cửa không: trong 2 tuần lấy ngẫu nhiên khoảng 400 sản phẩm chia theo nhóm hàng, so từng trường với hàng thật ở kho, nhóm hàng nào đúng >= 98% thì mới cho đặt hàng.
