# Kiểm tra nhanh · Ca 1 · Public Health England (7/2020)

> Không chấm điểm. Nhóm điền trong 5 phút tổng kết sau Ca 1, đẩy lên fork cùng bài lab.
> Đọc trước `docs/ho-so-ca/phe-dinh-nghia-tu-vong.md`.

**Nhóm:** Nhóm Số Năm
**Vai trong ca này:** trưởng nhóm daothithuphuong-1801 · thư ký CapybaraSlayer96 · người trình bày ngocsangnguyen · người phản biện doanlong9304, iat-123

## 1. Ba phương án, mỗi phương án một câu

| Phương án | Định nghĩa "ca tử vong do COVID" (sự kiện + cửa sổ thời gian + nguồn) |
| --- | --- |
| A · giữ nguyên | Người từng xét nghiệm dương tính rồi tử vong, không giới hạn thời gian, lấy từ kết quả xét nghiệm + hồ sơ tử vong |
| B · 28 ngày | Người từng dương tính tử vong trong 28 ngày kể từ mẫu dương tính đầu tiên, nguồn xét nghiệm + hồ sơ tử vong |
| C · 60 ngày | Tử vong trong 60 ngày sau mẫu dương tính đầu, hoặc lâu hơn nếu giấy chứng tử ghi COVID; nguồn xét nghiệm + hồ sơ tử vong + giấy chứng tử |

## 2. Dữ liệu sai hay định nghĩa sai?

> Một hai câu: hệ thống của PHE có ghi sai ca tử vong nào không, hay vấn đề nằm ở chỗ khác?

- Dữ liệu không sai, ca nào cũng có thật. Sai ở định nghĩa không có khoảng thời gian, nên con số đo "từng dương tính rồi mất" trong khi người đọc hiểu là "mất vì COVID".

## 3. Ai ký định nghĩa?

> Tên chức danh (không phải phòng ban) của người duyệt, và vì sao không phải đội dữ liệu.

- Bộ trưởng Y tế (sau khi PHE đề xuất), vì đây là con số cả nước dùng, đổi nó là quyết định tầng cao nhất. Đội dữ liệu chỉ viết truy vấn theo định nghĩa, không có quyền quyết con số nghĩa là gì.

## 4. Áp vào CaseCo: "chuyến hoàn thành"

> Viết một định nghĩa đủ ba thành phần cho CaseCo. Ba con số ở Phụ lục 3 (5.083, 4.894, 5.247)
> khác nhau vì sao? Định nghĩa của nhóm cho ra con số nào?

- Định nghĩa: chuyến mà tài xế bấm kết thúc (trang_thai = hoan_thanh trong chuyen_di), tính theo ket_thuc_luc giờ VN, tuần từ thứ 2 đến CN, không tính chuyến hủy.
- Con số và lý do: ra 5.083. Ba số khác nhau vì mỗi khối đếm một sự kiện khác nhau ở nguồn khác nhau, không ai nhập sai. Tài chính đếm thanh toán thành công trừ hoàn tiền 7 ngày (4.894), Marketing đếm lượt đặt không hủy trong 2 phút nên dính cả chuyến hủy muộn (5.247).
