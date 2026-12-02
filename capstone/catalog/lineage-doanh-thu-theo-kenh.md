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
| 1 | su_kien_ung_dung | App đọc sự kiện đặt/nhận/kết thúc/hủy rồi ghi trang_thai và ket_thuc_luc vào chuyen_di. Bước này nằm trong app, không có trong SQL. App đổi cách ghi sự kiện thì chuyến nào được tính hoàn thành cũng đổi theo | Có | Trưởng khối Vận hành; Trưởng đội ứng dụng đặt xe; Steward dữ liệu chuyến đi |
| 2 | chuyen_di | Bảng gốc, stg_chuyen_di đọc thẳng từ đây, không có phép biến đổi | Không | Không áp dụng |
| 3 | thanh_toan | Bảng gốc, stg_thanh_toan đọc thẳng từ đây, không có phép biến đổi (so_tien luôn đi kèm don_vi: VND hoặc nghin_VND) | Không | Không áp dụng |
| 4 | stg_chuyen_di | Lọc trang_thai = hoan_thanh. Bước này quyết định so_chuyen, chuyến hủy bị bỏ ở đây | Có | Trưởng khối Vận hành; Steward dữ liệu chuyến đi; Trưởng nhóm Phân tích kinh doanh |
| 5 | stg_thanh_toan | Lọc trang_thai = thanh_cong, bỏ thanh toán thất bại. Giữ nguyên so_tien và don_vi, không quy về VND, nên dòng nghin_VND đi tiếp xuống bước 6. Hoàn tiền cũng không bị trừ | Có | Trưởng khối Tài chính; Steward dữ liệu doanh thu |
| 6 | doanh_thu_theo_kenh | Ghép stg_chuyen_di với stg_thanh_toan theo chuyen_id, nhóm theo ngày ket_thuc_luc và kenh, SUM(so_tien) mà không xem don_vi. 67 dòng nghin_VND của HK02 bị cộng như đồng, đây là chỗ làm doi_tac tuần 23/11 giảm 18,9% | Có | Trưởng khối Tài chính; Trưởng Marketing; Trưởng nhóm Phân tích kinh doanh; Steward dữ liệu doanh thu |
| 7 | dashboard_doanh_thu | Cộng theo tuần (tuần bắt đầu thứ 2) và tính thay_doi_pct so với tuần trước. Đổi cách cắt tuần là số tuần và % đổi hết | Có | Trưởng nhóm Phân tích kinh doanh; Trưởng Marketing; Trưởng khối Tài chính |
| 8 | phan_bo_ngan_sach | Lấy tuần mới nhất trên dashboard, chia doanh thu từng kênh cho tổng ra ty_le_ngan_sach_pct. Sai từ bước 6 thì doi_tac còn 21,4% thay vì 25,5% | Có | Trưởng Marketing; Trưởng khối Tài chính |

## Phân tích tác động

Nếu `thanh_toan` đổi, theo lineage của nhóm, các bộ dữ liệu bị ảnh hưởng: `stg_thanh_toan`, `doanh_thu_theo_kenh`, `dashboard_doanh_thu`, `phan_bo_ngan_sach`.

Người phải được báo trước: Trưởng khối Tài chính; Trưởng Marketing; Trưởng nhóm Phân tích kinh doanh; Steward dữ liệu doanh thu.

## Kết quả của mảng kỹ thuật

- doi_tac 23/11 là lỗi dữ liệu: HK02 có 67 thanh toán ghi don_vi = nghin_VND (tổng so_tien 9.025), bước 03 SUM(so_tien) mà không xem don_vi nên 9.025.000đ thành 9.025đ. Giá cước 67 chuyến đó trong chuyen_di đúng bằng so_tien x 1000. Sửa lại thì doi_tac = 43.535.000, tăng 2,3%, số chuyến cũng tăng 280 -> 294. Query: SELECT don_vi, doi_tac_id, COUNT(*), SUM(so_tien) FROM thanh_toan WHERE don_vi <> 'VND' GROUP BY 1, 2 ra nghin_VND, HK02, 67, 9025. Còn doanh_nghiep 16/11 là giảm thật: số chuyến 205 -> 172, giá trung bình gần như không đổi (~149k), không có dòng sai đơn vị, tuần sau lên lại 180. Nếu không sửa thì bảng ngân sách chia doi_tac 21,4% trong khi đúng ra 25,5%.

## So với lineage tự động

> Sau khi chạy `python3 scripts/lineage.py --ghi`, ghi ít nhất một điểm khác giữa sơ đồ vẽ tay ở trên
> và `lineage-tu-dong.md`, và vì sao công cụ không thấy (hoặc vì sao nhóm vẽ sai).

- Bản tự động thiếu cạnh su_kien_ung_dung -> chuyen_di. chuyen_di do app ghi ra từ sự kiện, không qua file SQL nào nên lineage.py không thấy. Nếu chỉ tin bản tự động thì sẽ quên báo Trưởng đội ứng dụng đặt xe khi app đổi cách ghi sự kiện.
- Tool chỉ vẽ mức bảng nên 6 cạnh còn lại giống hệt bản vẽ tay, nhưng không thấy bước 6 cộng so_tien mà bỏ qua don_vi. Lỗi doi_tac 23/11 nằm trong cạnh stg_thanh_toan -> doanh_thu_theo_kenh, nhìn sơ đồ tự động thì không biết. Phải đọc SQL 03 mới ra.
