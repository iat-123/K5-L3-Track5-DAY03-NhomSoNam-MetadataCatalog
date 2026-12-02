# Kiểm tra nhanh · Ca 2 · Citigroup (7/2024)

> Không chấm điểm. Nhóm điền trong 5 phút tổng kết sau Ca 2, đẩy lên fork cùng bài lab.
> Đọc trước `docs/ho-so-ca/citigroup-lineage.md`.

**Nhóm:** Nhóm Số Năm
**Vai trong ca này:** trưởng nhóm doanlong9304 · thư ký iat-123 · người trình bày CapybaraSlayer96 · người phản biện ngocsangnguyen, daothithuphuong-1801

## 1. Catalog khác lineage ở đâu?

> Mỗi thứ trả lời câu hỏi gì? Một câu cho mỗi thứ.

- Catalog: có dữ liệu gì, ở đâu, của ai, nghĩa là gì.
- Lineage: dữ liệu đi qua những bước nào, bị đổi ở đâu, lỗi ở nguồn thì ảnh hưởng tới báo cáo nào.

## 2. Chọn phạm vi

> Nhóm chọn hướng A (từ dưới lên), B (từ trên xuống, bắt đầu từ dữ liệu trọng yếu) hay
> C (kiểm soát bù trước)? Bắt đầu với bao nhiêu phần tử dữ liệu trọng yếu, và là những cái nào?

- Chọn B. OCC hỏi lỗi dữ liệu ảnh hưởng báo cáo nào nên phải đi từ báo cáo ngược về. A thì quá lâu, C thì đã bị chê không hiệu quả năm 2023. Với CaseCo bắt đầu bằng 6 CDE: gia_cuoc_vnd, trang_thai, ket_thuc_luc, kenh (chuyen_di) và so_tien, don_vi (thanh_toan), vì sai mấy cột này là dashboard và ngân sách sai.

## 3. Ai sở hữu lineage?

> Chức danh chịu trách nhiệm khi lineage sai hoặc lỗi thời.

- Owner của báo cáo cuối. Ở CaseCo là Trưởng khối Tài chính (owner doanh_thu_theo_kenh), steward doanh thu cập nhật, DE báo khi sửa SQL. Các owner cãi nhau thì Chủ tịch hội đồng dữ liệu quyết.

## 4. Áp vào CaseCo: lineage doanh thu theo kênh

> Năm bước từ nguồn tới con số trên dashboard. Đánh dấu bước làm thay đổi con số và
> ghi ai cần được báo khi bước đó đổi.

| # | Bước | Đổi con số? | Báo cho ai |
| --- | --- | --- | --- |
| 1 | Nhật ký sự kiện app (su_kien_ung_dung) | Có, đổi cách ghi sự kiện thì đổi trạng thái chuyến | Trưởng khối Vận hành, Trưởng đội ứng dụng đặt xe |
| 2 | Bảng chuyến đi (chuyen_di -> stg_chuyen_di), lọc chuyến hoàn thành | Có, lọc quyết định số chuyến | Trưởng khối Vận hành, Steward dữ liệu chuyến đi |
| 3 | Bảng thanh toán (thanh_toan -> stg_thanh_toan), lọc thành công | Có, đơn vị tiền lọt qua đây | Trưởng khối Tài chính, Steward dữ liệu doanh thu |
| 4 | Doanh thu theo kênh: join + cộng theo ngày, kênh | Có, chỗ gây lỗi 18% (không đổi don_vi) | Trưởng khối Tài chính, Trưởng Marketing, Trưởng nhóm Phân tích kinh doanh |
| 5 | Dashboard (rồi phan_bo_ngan_sach): cộng tuần, % so tuần trước | Có | Trưởng Marketing, Trưởng khối Tài chính, Tổng giám đốc |
