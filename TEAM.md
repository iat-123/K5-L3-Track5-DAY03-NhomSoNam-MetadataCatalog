# TEAM · Track 5 · Day 03

- **Tên nhóm:** Nhóm Số Năm  
- **Lớp:** L3 \- Track 5  
- **Phạm vi phân công:** Ca 3 · Target Canada và Lab 3 · Catalog, lineage cho CaseCo.

## Thành viên và mảng trong Lab 3

Phân công theo [lab-ngay-3.html](http://docs/lab/lab-ngay-3.html): mảng nghiệp vụ làm mục 2, 3, 6; mảng kỹ thuật chạy pipeline và trả lời bốn câu hỏi ở mục 1; cả nhóm ghép phần lineage ở mục 4\. Mục 5 (golden record tài xế) làm sau buổi, trước Ngày 4\.

| STT | Tên GitHub | Họ và tên (bản riêng) | MSSV (bản riêng) | Mảng trong lab | Phần việc phụ trách |
| ----: | :---- | :---- | :---- | :---- | :---- |
| 1 | ngocsangnguyen | Nguyễn Ngọc Sang | 2A202603444 | Nghiệp vụ: catalog, golden record | Phụ trách mục 3 và `capstone/catalog/README.md`: trong giờ hoàn thiện tám bảng doanh thu, mô tả một dòng đại diện cho gì, owner, steward, custodian, Có/Không cho dữ liệu cá nhân và tên cột CDE. Trước Ngày 4: hoàn thiện ba dòng tài xế đã có sẵn trên trang để đủ 11; làm mục 5 bằng cách đối chiếu TX0023 trong ba file `tai_xe_*.csv`, chọn hai nguồn ưu tiên, quy tắc mâu thuẫn hoặc thiếu giá trị và gộp mã \-B; xuất golden record, cập nhật dòng Metadata và glossary trong bảng trưởng thành. |
| 2 | daothithuphuong-1801 | Đào Thị Thu Phương | 2A202603457| Nghiệp vụ: thuật ngữ, đối chiếu cách đếm | Phụ trách mục 2 và `capstone/thuat-ngu.md`: hoàn thiện hai thuật ngữ có sẵn, gồm sự kiện, kỳ tính, bảng nguồn, loại trừ, steward, chức danh duyệt, phiên bản và ngày hiệu lực. Đối chiếu `du-lieu/sql/phan-tich/` với kết quả Long chạy để giải thích ba cách đếm ở câu 4 mục 1\. Trước Ngày 4: dùng nút Thêm thuật ngữ để đủ ít nhất 10 và cập nhật mục Glossary & catalog trong charter. |
| 3 | doanlong9304 |Đoàn Gia Long | 2A202603443 | Kỹ thuật: pipeline, tìm lỗi; tổng hợp bài | Phụ trách mục 1: chạy `tao_du_lieu.py`, `chay_pipeline.py`, đọc SQL và trả lời câu 1, 3 bằng bằng chứng truy được. Nhận câu 2 từ iat-123, phối hợp daothithuphuong-1801 đối chiếu kết quả ba cách đếm ở câu 4\. Tổng hợp bốn câu trả lời và phiếu chấm vào `ngay-03/lab-catalog.md`; phụ trách mục 7: gom file, chạy tự kiểm và kiểm tra bản trên fork. Demo kết luận và bằng chứng. |
| 4 | CapybaraSlayer96 |Đoàn Xuân Duy Bảo | 2A202603858 | Nghiệp vụ: hợp đồng; quan sát viên | Phụ trách mục 6 và `capstone/catalog/hop-dong-chuyen-di.md`: owner, phiên bản, ngày hiệu lực, ý nghĩa và đơn vị của `gia_cuoc_vnd`; ít nhất một quy tắc có ngưỡng số và cách đo; số ngày báo trước, kênh báo, người duyệt; mục đích sử dụng và người nhận thông báo cho từng bên dùng. Điền ô quan sát viên ở mục 1; trước phút 45, chấm năm tiêu chí 0/10/20 kèm bằng chứng hoặc chỗ cần sửa, bàn giao phiếu chấm cho Long. Trước Ngày 4 hỗ trợ Sang rà golden record. |
| 5 | iat-123 | Trần Văn Tài | 2A202603506 | Kỹ thuật: lineage, phân tích tác động | Phụ trách mục 4 và `capstone/catalog/lineage-doanh-thu-theo-kenh.md`: điều phối cả nhóm vẽ tay trước, đối chiếu SQL sau; đánh dấu bước đổi số và viết giải thích riêng cho từng bước trong các ô mới. Chạy phân tích tác động của `thanh_toan`, trả lời câu 2 mục 1; chọn chức danh cần báo và điền chức danh khác nếu cần. Trước Ngày 4: chạy `lineage.py --ghi`, bàn giao `lineage-tu-dong.md`, điền ít nhất một khác biệt có lý do vào ô so sánh. Demo lineage và người cần được báo. |

Người phụ trách tổng hợp phần được giao; cả nhóm cùng quyết định định nghĩa, owner, steward, CDE, quy tắc chọn nguồn và kết luận lỗi dữ liệu. Phân công trên là việc dự kiến, không phải xác nhận đã hoàn thành.

### Điền mục 1 trên trang lab

- **Mảng nghiệp vụ:** `daothithuphuong-1801, ngocsangnguyen, CapybaraSlayer96`.  
- **Mảng kỹ thuật:** `doanlong9304, iat-123`.  
- **Quan sát viên giữ phiếu chấm:** `CapybaraSlayer96`.

## Tiến độ Lab 3 theo trang HTML

| Thời gian từ lúc bắt đầu | Việc cần làm | Người phụ trách |
| :---- | :---- | :---- |
| 0–3 phút | Xác nhận hai mảng, điền tên GitHub và ô quan sát viên trong mục 1 | ngocsangnguyen điều phối; CapybaraSlayer96 nhận phiếu chấm |
| 3–12 phút | Soạn hai thuật ngữ, đối chiếu ba cách đếm; song song chạy pipeline, chuẩn bị catalog và schema hợp đồng | daothithuphuong-1801 phối hợp doanlong9304; ngocsangnguyen chuẩn bị catalog; CapybaraSlayer96 chuẩn bị hợp đồng; iat-123 chuẩn bị lineage |
| 12–27 phút | Hoàn thiện tám bảng doanh thu; cả nhóm vẽ lineage tay, ghi giải thích từng bước rồi đối chiếu SQL và phân tích tác động | ngocsangnguyen phụ trách catalog; iat-123 điều phối lineage; cả nhóm cung cấp và rà bằng chứng |
| 27–39 phút | Hoàn thiện hợp đồng; kết luận mức giảm nào là lỗi, mức nào là thật bằng bằng chứng truy được | CapybaraSlayer96 phụ trách hợp đồng; doanlong9304, iat-123 phụ trách bằng chứng; cả nhóm thống nhất |
| 39–45 phút | Xuất năm file Lab 3 vào đúng đường dẫn; rà phiếu các ca đã làm, ghi điểm 0/10/20 kèm bằng chứng và chạy `python -m labkit` | Mỗi người xuất file mình phụ trách; CapybaraSlayer96 ghi phiếu chấm; doanlong9304 gộp bản cuối, chạy kiểm tra và kiểm bản trên fork |
| 45–60 phút | Demo khoảng hai phút mỗi nhóm: kết luận, bằng chứng và ai phải được báo | doanlong9304 trình bày kết luận, bằng chứng; iat-123 trình bày lineage; cả nhóm trả lời câu hỏi |
| Sau buổi, trước Ngày 4 | Golden record, catalog 11 dòng, glossary ít nhất 10 thuật ngữ, so sánh lineage, charter và mức trưởng thành; chạy `python -m labkit --ngay-4` | Theo bảng phân công; doanlong9304 tổng hợp và chạy kiểm tra |

## Bàn giao file Lab 3

- `daothithuphuong-1801`: `capstone/thuat-ngu.md`, kết quả đối chiếu cho câu 4; trước Ngày 4 thêm mục Glossary & catalog trong `capstone/van-hanh/charter-v0.md`.  
- `ngocsangnguyen`: `capstone/catalog/README.md`; trước Ngày 4 thêm `capstone/catalog/golden-record-tai-xe.md` và dòng Metadata và glossary trong `capstone/van-hanh/muc-truong-thanh.md`.  
- `CapybaraSlayer96`: `capstone/catalog/hop-dong-chuyen-di.md` và nội dung phiếu chấm có bằng chứng để Long gộp vào bản cuối.  
- `iat-123`: `capstone/catalog/lineage-doanh-thu-theo-kenh.md`, câu trả lời kỹ thuật số 2; trước Ngày 4 thêm `capstone/catalog/lineage-tu-dong.md` và phần so sánh.  
- `doanlong9304`: câu trả lời kỹ thuật số 1, 3; tổng hợp bốn câu và phiếu chấm thành `ngay-03/lab-catalog.md`; kết quả tự kiểm ở từng mốc.

Trang HTML lưu nháp riêng trên từng trình duyệt. Mỗi người chỉ xuất file mình phụ trách rồi gộp vào fork. Riêng `lab-catalog.md`, Long nhận câu trả lời từ Phương, Tài và phiếu chấm từ Bảo, điền đủ trên bản nháp dùng tổng hợp rồi xuất một bản cuối. Nếu trang báo chưa lưu được nháp, tải file trước khi đóng.

Bản HTML mới có sẵn 11 dòng catalog; Sang điền tám dòng doanh thu trong giờ và ba dòng tài xế trước Ngày 4\. Các ô thêm thuật ngữ, giải thích từng bước lineage và so sánh tự động đều nằm trên trang, nên điền trực tiếp rồi đọc lại Markdown đã xuất. Long kiểm đủ năm file lab và các phiếu ca theo [SUBMISSION.md](http://SUBMISSION.md), gộp lên `main` của fork; mỗi thành viên nộp cùng link fork trên LMS. Các thành viên tự làm phiếu ra lớp và bài viết cá nhân.

## Thành viên và phân công Ca 3 · Target Canada

Cả nhóm đọc [hồ sơ Ca 3](http://docs/ho-so-ca/target-canada-du-lieu-chu.md). Bảng dưới giữ phân công thảo luận Target Canada đã thống nhất; các lựa chọn, quy tắc và kết luận do nhóm thảo luận quyết định.

| STT | Tên GitHub | Mảng trong lab | Phần việc phụ trách |
| ---: | --- | --- | --- |
| 1 | ngocsangnguyen | Dẫn thảo luận; tổng hợp | Tóm tắt bối cảnh và điểm quyết định; chuẩn bị câu hỏi thảo luận 1–2: so sánh A/B/C và lập luận về owner dữ liệu sản phẩm; điều phối nhóm chọn phương án, tổng hợp lập luận và chốt bản nộp sau rà soát. |
| 2 | daothithuphuong-1801 | Phân tích lỗi; phản biện | Phân tích bốn lỗi: inch/cm, thứ tự kích thước, đơn vị tiền, dữ liệu giả; đề xuất bước kiểm soát và quy tắc để nhóm xem xét; phụ trách mục 1 của `ngay-03/ca-3-du-lieu-chu.md`; chỉ ra dẫn chứng trong hồ sơ ca cho từng nhận định. |
| 3 | doanlong9304 | Nguồn sự thật, golden record; ghi biên bản | Chuẩn bị câu hỏi thảo luận 3 về bốn trường dữ liệu sản phẩm trong Phụ lục 2; phụ trách mục 2–3 của phiếu kiểm tra nhanh về nguồn sự thật và hồ sơ tài xế CaseCo; ghi nguồn ưu tiên, lý do và cách xử lý mâu thuẫn theo ý kiến nhóm. Với trường chưa đủ thông tin nguồn, ghi rõ cần xác minh. Tổng hợp nội dung nhóm vào phiếu. |
| 4 | CapybaraSlayer96 | Data contract; phản biện | Chuẩn bị câu hỏi thảo luận 4 và 6: năm cam kết dữ liệu nhà cung cấp và hợp đồng bảng chuyến đi CaseCo; phụ trách mục 4 của phiếu kiểm tra nhanh; rà schema, ý nghĩa, đơn vị, ngưỡng bằng số, thời hạn báo thay đổi và khả năng kiểm tra tự động. |
| 5 | iat-123 | Đo chất lượng; kiểm tra chéo; trình bày | Chuẩn bị câu hỏi thảo luận 5: cách đo độ chính xác trong hai tuần, phạm vi hoặc mẫu kiểm tra, cách tính chỉ số và ngưỡng đề xuất; đối chiếu ngưỡng với lập luận chọn A/B/C của nhóm; rà đủ bốn mục của phiếu, chuẩn bị trình bày kết luận và câu hỏi phản biện. |



## Cách phối hợp và file đầu ra

1. Mỗi người đọc hồ sơ ca và chuẩn bị phần được giao, kèm dẫn chứng hoặc câu hỏi cần xác minh.  
2. Thảo luận theo vai đã phân công ở bảng trên; người phụ trách từng phần giải thích lập luận và bằng chứng cho cả nhóm.  
3. `doanlong9304` tổng hợp đủ bốn mục trong [phiếu Ca 3](http://ngay-03/ca-3-du-lieu-chu.md); `daothithuphuong-1801` rà mục 1, `doanlong9304` rà mục 2–3, `CapybaraSlayer96` rà mục 4; `iat-123` kiểm tra chéo toàn bài; `ngocsangnguyen` chốt bản cuối cùng cùng nhóm.  
4. Các câu hỏi thảo luận 1–6 được chuẩn bị để trao đổi trên lớp. File đầu ra chính là `ngay-03/ca-3-du-lieu-chu.md`, gồm bốn mục theo mẫu.

## Kiểm tra trước khi chốt bài Ca 3

- [x] Mục 1: đủ bốn lỗi; mỗi lỗi nêu bước chặn và quy tắc kiểm soát.  
- [x] Mục 2: giải thích nguồn sự thật bằng lời của nhóm.  
- [x] Mục 3: đủ bốn trường tài xế; mỗi trường có nguồn ưu tiên và lý do, nêu rõ nếu cần xác minh thêm.  
- [x] Mục 4: đủ năm cam kết có thể kiểm tra; đơn vị, ngưỡng số và thời hạn được ghi cụ thể ở điều khoản tương ứng.  
- [x] Lựa chọn A/B/C, trách nhiệm owner và đề xuất đo chất lượng nhất quán với nhau.  
- [x] Cả nhóm đọc lại bản tổng hợp; mỗi người tự cập nhật mục INDIVIDUAL sau khi thực hiện.

Phân công này dành riêng cho Ca 3\. Các đầu ra Lab 3 và mốc trước Ngày 4 được hướng dẫn riêng trong `README.md` và `SUBMISSION.md`.

## INDIVIDUAL

Mỗi bạn sao chép mục dưới đây và ghi một việc cụ thể mình đã làm cùng một điều mình học được. Bài viết cá nhân nộp riêng trên LMS.

### @ngocsangnguyen

- **Phần tôi đã đóng góp:** Điền catalog 8 bảng doanh thu (mô tả, owner, steward, custodian, dữ liệu cá nhân, CDE) và làm golden record tài xế: so TX0023 ở 3 file, chọn nguồn ưu tiên cho 4 trường, viết quy tắc gộp 5 mã -B. Cập nhật dòng Metadata trong bảng mức trưởng thành. Ca 3 thì dẫn thảo luận.
- **Điều tôi học được:** Owner không phải chỗ đang chứa dữ liệu. tai_xe_thanh_toan nằm trong hệ thống thanh toán nhưng sai tài khoản là tiền đi nhầm người, nên phải có người nghiệp vụ duyệt chứ không gộp tự động được. "Lấy bản mới nhất" nghe hợp lý nhưng với biển số của TX0023 thì sai.

### @daothithuphuong-1801

- **Phần tôi đã đóng góp**: Viết 2 thuật ngữ chính "Chuyến hoàn thành", "Doanh thu theo kênh" và thêm cho đủ 11 thuật ngữ. Đối chiếu 3 file trong du-lieu/sql/phan-tich/ với số Long chạy để giải thích câu 4. Điền mục Glossary & catalog trong charter. Ca 1 làm trưởng nhóm.
- **Điều tôi học được**: Ba con số 5.083, 4.894, 5.247 đều đúng, chỉ là ba khối đếm ba sự kiện khác nhau. Giống ca PHE, dữ liệu không sai mà định nghĩa thiếu khoảng thời gian. Cách xử lý là đặt tên riêng cho từng cách đếm, không ép ai đổi số.

### @doanlong9304

- **Phần tôi đã đóng góp:** Chạy tao_du_lieu.py, chay_pipeline.py, đọc SQL và trả lời câu 1, 3: tìm ra 67 thanh toán HK02 ghi nghin_VND làm doi_tac tuần 23/11 "giảm" 18,9%, còn doanh_nghiep tuần 16/11 là giảm thật. Gộp 4 câu và phiếu chấm vào lab-catalog.md, chạy labkit ở 2 mốc. Ca 2 làm trưởng nhóm, Ca 3 làm thư ký.
- **Điều tôi học được:** Hai mức giảm gần bằng nhau (18,9% và 18,4%) nhưng một cái là lỗi, một cái là thật. Phải nhìn thêm số chuyến và đơn vị tiền mới phân biệt được, nhìn mỗi doanh thu thì không thấy gì.

### @CapybaraSlayer96

- **Phần tôi đã đóng góp** Viết hợp đồng dữ liệu chuyen_di: ý nghĩa và đơn vị của gia_cuoc_vnd, 3 quy tắc chất lượng có ngưỡng số, báo trước 14 ngày, người duyệt và người nhận thông báo của 4 bên dùng. Làm quan sát viên, chấm phiếu 5 tiêu chí. Ca 2 trình bày.
- **Điều tôi học được** Quy tắc "gia_cuoc_vnd từ 10.000 đến 5.000.000" nghe đơn giản nhưng đủ bắt được lỗi ghi theo nghìn đồng. Nhưng lỗi tuần này lại nằm ở thanh_toan chứ không phải chuyen_di, nên bảng nào bên khác dùng thì đều cần hợp đồng.

### @iat-123

- **Phần tôi đã đóng góp** Điều phối vẽ lineage tay, đánh dấu bước làm đổi số và người cần báo. Chạy lineage.py --tac-dong thanh_toan để trả lời câu 2, chạy --ghi và ghi khác biệt giữa bản tự động với bản vẽ tay. Ca 3 trình bày.
- **Điều tôi học được** Lineage tự động thiếu cạnh su_kien_ung_dung -> chuyen_di vì bước đó do app làm, không có trong SQL. Tool cũng chỉ vẽ mức bảng nên không thấy cột don_vi bị bỏ qua. Giống ca Citigroup, có công cụ rồi vẫn cần người hiểu nghiệp vụ.


Fork của bài lab hiển thị công khai. Dùng tên GitHub và để trống hai cột họ tên, MSSV trong bản đẩy lên fork. Nếu lớp cần các thông tin này, điền vào bản riêng và gửi qua kênh do giảng viên chỉ định.