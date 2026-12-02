# Lab 3 · Catalog và lineage cho CaseCo

> Ví dụ hư cấu ở CaseCo. Ghi chép của nhóm trong giờ lab, xuất từ trang lab-ngay-3.html.

**Nhóm:** Nhóm Số Năm
**Ngày:** 2026-12-02

## Phân công

| Mảng | Người làm |
| --- | --- |
| Nghiệp vụ: thuật ngữ, catalog, golden record | @daothithuphuong-1801, @ngocsangnguyen, @CapybaraSlayer96 |
| Kỹ thuật: chạy pipeline, lineage tự động, tìm lỗi | @doanlong9304, @iat-123 |

## Câu hỏi kỹ thuật

1. Kênh nào có một tuần giảm khoảng 18%? Có mấy kênh như vậy?
   - 2 kênh: `doi_tac` tuần 23/11 giảm 18,9% (42.556.000 -> 34.519.025) và `doanh_nghiep` tuần 16/11 giảm 18,4% (30.393.000 -> 24.801.000). Xem cột `thay_doi_pct` trong `dashboard_doanh_thu.csv`.
2. Nếu `thanh_toan` đổi, những bảng nào phía sau bị ảnh hưởng?
   - 4 bảng: `stg_thanh_toan`, `doanh_thu_theo_kenh`, `dashboard_doanh_thu`, `phan_bo_ngan_sach`. Chạy `lineage.py --tac-dong thanh_toan` ra đúng vậy.
3. Mức giảm nào là lỗi dữ liệu, mức nào là dao động thật? Bằng chứng:
   - `doi_tac` 23/11 là lỗi dữ liệu: HK02 có 67 thanh toán ghi `don_vi = nghin_VND` (tổng `so_tien` 9.025), bước 03 `SUM(so_tien)` mà không xem `don_vi` nên 9.025.000đ thành 9.025đ. Giá cước 67 chuyến đó trong `chuyen_di` đúng bằng `so_tien` x 1000. Sửa lại thì `doi_tac` = 43.535.000, tăng 2,3%, số chuyến cũng tăng 280 -> 294.
   - Query: `SELECT don_vi, doi_tac_id, COUNT(*), SUM(so_tien) FROM thanh_toan WHERE don_vi <> 'VND' GROUP BY 1, 2` ra `nghin_VND, HK02, 67, 9025`.
   - `doanh_nghiep` 16/11 là giảm thật: số chuyến 205 -> 172, giá trung bình gần như không đổi (~149k), không có dòng sai đơn vị, tuần sau lên lại 180.
   - Nếu không sửa thì bảng ngân sách chia `doi_tac` 21,4% trong khi đúng ra 25,5%.
4. Ba định nghĩa “chuyến hoàn thành” cho ba con số nào?
   - A (Vận hành): tài xế bấm kết thúc, bảng `chuyen_di` -> 5.083.
   - B (Tài chính): thanh toán thành công trừ hoàn tiền trong 7 ngày, bảng `thanh_toan` -> 4.894 (bớt 112 thất bại + 77 hoàn tiền).
   - C (Marketing): đặt mà không hủy trong 2 phút, nhật ký `su_kien_ung_dung` -> 5.247 (dính cả 164 chuyến hủy sau 2 phút).
   - Không ai nhập sai, mỗi bên đếm 1 thứ. Nhóm lấy A làm "Chuyến hoàn thành", B đặt tên riêng.

## Phiếu chấm của quan sát viên

| Tiêu chí | Điểm | Ghi chú |
| --- | --- | --- |
| Thuật ngữ đủ ba thành phần | 20 | Cả 2 thuật ngữ đều có sự kiện, thời gian, nguồn, có cả cột không tính |
| Người duyệt đúng tầng | 20 | Thuật ngữ dùng chung thì Chủ tịch hội đồng dữ liệu ký, không ghi hội đồng |
| Catalog có owner nghiệp vụ | 20 | 8/8 dòng owner là chức danh nghiệp vụ, DE chỉ là custodian |
| Lineage và lỗi | 20 | Đủ 7 cạnh, không cạnh sai; tách được lỗi (doi_tac) với giảm thật (doanh_nghiep) |
| Hợp đồng kiểm tra được | 20 | Có VND, ngưỡng là số, báo trước 14 ngày |
| Tổng | 100/100 | |
