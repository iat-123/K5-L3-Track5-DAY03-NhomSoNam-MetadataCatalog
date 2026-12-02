# Lineage · Doanh thu theo kênh

> Ví dụ hư cấu ở CaseCo. Owner của lineage này là owner của bảng doanh thu theo kênh (ghi trong `README.md`). Vẽ tay ở Lab 3, rồi so với `lineage-tu-dong.md` do `scripts/lineage.py --ghi` sinh ra.

Mọi tên trong sơ đồ phải có một dòng trong catalog (`README.md`).

```mermaid
flowchart LR
    su_kien_ung_dung --> chuyen_di
    chuyen_di --> stg_chuyen_di
    thanh_toan --> stg_thanh_toan
    stg_chuyen_di --> doanh_thu_theo_kenh
    stg_thanh_toan --> doanh_thu_theo_kenh
    doanh_thu_theo_kenh --> dashboard_doanh_thu
    dashboard_doanh_thu --> phan_bo_ngan_sach
```

| Bước | Bộ dữ liệu | Phép biến đổi | Có thể làm đổi con số? | Đổi thì ai phải được báo |
| --- | --- | --- | --- | --- |
| 1 | su_kien_ung_dung | Chuyển tiếp, không làm đổi con số | Không | Không áp dụng |
| 2 | chuyen_di | Chuyển tiếp, không làm đổi con số | Không | Không áp dụng |
| 3 | thanh_toan | Chuyển tiếp, không làm đổi con số | Không | Không áp dụng |
| 4 | stg_chuyen_di | stg_chuyen_di lọc trang_thai = hoan_thanh nên quyết định so_chuyen; stg_thanh_toan lọc thanh_cong nhưng giữ nguyên so_tien + don_vi, không đổi đơn vị; doanh_thu_theo_kenh ghép theo chuyen_id rồi SUM(so_tien) theo ngày kết thúc và kênh mà không đổi don_vi, dòng nghin_VND bị cộng như đồng, đây là chỗ làm doi_tac tuần 23/11 giảm 18,9% | Có | Trưởng khối Vận hành; Trưởng khối Tài chính; Trưởng Marketing; Trưởng nhóm Phân tích kinh doanh; Steward dữ liệu doanh thu |
| 5 | stg_thanh_toan | stg_chuyen_di lọc trang_thai = hoan_thanh nên quyết định so_chuyen; stg_thanh_toan lọc thanh_cong nhưng giữ nguyên so_tien + don_vi, không đổi đơn vị; doanh_thu_theo_kenh ghép theo chuyen_id rồi SUM(so_tien) theo ngày kết thúc và kênh mà không đổi don_vi, dòng nghin_VND bị cộng như đồng, đây là chỗ làm doi_tac tuần 23/11 giảm 18,9% | Có | Trưởng khối Vận hành; Trưởng khối Tài chính; Trưởng Marketing; Trưởng nhóm Phân tích kinh doanh; Steward dữ liệu doanh thu |
| 6 | doanh_thu_theo_kenh | stg_chuyen_di lọc trang_thai = hoan_thanh nên quyết định so_chuyen; stg_thanh_toan lọc thanh_cong nhưng giữ nguyên so_tien + don_vi, không đổi đơn vị; doanh_thu_theo_kenh ghép theo chuyen_id rồi SUM(so_tien) theo ngày kết thúc và kênh mà không đổi don_vi, dòng nghin_VND bị cộng như đồng, đây là chỗ làm doi_tac tuần 23/11 giảm 18,9% | Có | Trưởng khối Vận hành; Trưởng khối Tài chính; Trưởng Marketing; Trưởng nhóm Phân tích kinh doanh; Steward dữ liệu doanh thu |
| 7 | dashboard_doanh_thu | Chuyển tiếp, không làm đổi con số | Không | Không áp dụng |
| 8 | phan_bo_ngan_sach | Chuyển tiếp, không làm đổi con số | Không | Không áp dụng |

## Phân tích tác động

Nếu `thanh_toan` đổi, theo lineage của nhóm, các bộ dữ liệu bị ảnh hưởng: `stg_thanh_toan`, `doanh_thu_theo_kenh`, `dashboard_doanh_thu`, `phan_bo_ngan_sach`.

Người phải được báo trước: Trưởng khối Vận hành; Trưởng khối Tài chính; Trưởng Marketing; Trưởng nhóm Phân tích kinh doanh; Steward dữ liệu doanh thu.

## Kết quả của mảng kỹ thuật

- doi_tac 23/11 là lỗi dữ liệu: HK02 có 67 thanh toán ghi don_vi = nghin_VND (tổng so_tien 9.025), bước 03 SUM(so_tien) mà không xem don_vi nên 9.025.000đ thành 9.025đ. Giá cước 67 chuyến đó trong chuyen_di đúng bằng so_tien x 1000. Sửa lại thì doi_tac = 43.535.000, tăng 2,3%, số chuyến cũng tăng 280 -> 294. Query: SELECT don_vi, doi_tac_id, COUNT(*), SUM(so_tien) FROM thanh_toan WHERE don_vi <> 'VND' GROUP BY 1, 2 ra nghin_VND, HK02, 67, 9025. Còn doanh_nghiep 16/11 là giảm thật: số chuyến 205 -> 172, giá trung bình gần như không đổi (~149k), không có dòng sai đơn vị, tuần sau lên lại 180. Nếu không sửa thì bảng ngân sách chia doi_tac 21,4% trong khi đúng ra 25,5%

## So với lineage tự động

> Sau khi chạy `python3 scripts/lineage.py --ghi`, ghi ít nhất một điểm khác giữa sơ đồ vẽ tay ở trên
> và `lineage-tu-dong.md`, và vì sao công cụ không thấy (hoặc vì sao nhóm vẽ sai).

-
