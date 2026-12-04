# Charter quản trị dữ liệu CaseCo · v0 · Nhóm DenHong

> Charter này lớn dần qua 13 ngày. **Checkpoint 1 (Ngày 5)** chấm bốn mục: Vai trò (RACI Ngày 2), Glossary & catalog (Ngày 3), Lineage và chất lượng dữ liệu (Ngày 4), Phân loại, truy cập và vòng đời (Ngày 5). Chép ba mục đầu từ fork của các ngày trước. Các mục khác để nguyên dòng "Điền ở Ngày …".

## Phạm vi và mục tiêu

Điền ở Ngày 12.

## Vai trò

Chép từ fork Ngày 2 ([`capstone/van-hanh/raci.md`](https://github.com/dihnhuonq130104/K5-L3-Track5-DAY02-TapDoanBaChan-GovernanceCouncil/blob/main/capstone/van-hanh/raci.md)). Ngày 12 rà lại.

R người làm · A người ký, **đúng một** mỗi dòng · C hỏi ý kiến trước · I báo sau · để trống nếu không liên quan.

TGĐ tổng giám đốc · CT HĐ chủ tịch hội đồng dữ liệu · TK VH, TK TC trưởng khối Vận hành, Tài chính · MKT trưởng Marketing · Steward steward dữ liệu chuyến đi · DE trưởng Data Engineering (custodian, không bao giờ là A).

Sáu dòng đầu chép từ [`ngay-02/lab-hoi-dong.md`](https://github.com/dihnhuonq130104/K5-L3-Track5-DAY02-TapDoanBaChan-GovernanceCouncil/blob/main/ngay-02/lab-hoi-dong.md). Các dòng sau là quyết định nhóm tự tìm trong hồ sơ CaseCo.

| Quyết định | TGĐ | CT HĐ | TK VH | TK TC | MKT | Steward | DPO | DE |
|---|---|---|---|---|---|---|---|---|
| Đổi hệ số cước theo tuyến | | C | A | C | I | C | | R |
| Đổi đơn vị tiền hoặc cách tổng hợp doanh thu | I | A | C | C | C | R | | R |
| Dùng số điện thoại hành khách cho SMS khuyến mãi | | C | A | | R | C | C | R |
| Chia sẻ dữ liệu chuyến đi cho đối tác ngoài | I | A | C | | C | C | C | R |
| Mua công cụ catalog 2 tỷ đồng/năm | A | R | I | C | I | C | I | C |
| Chuẩn hoá số điện thoại sai định dạng về E.164 | | | I | | | A | | R |
| Quy tắc ai ở chăm sóc khách hàng được xem chuyến đi, khi nào | | I | A | | | C | C | R |
| Tắt hệ thống giám sát truy cập dữ liệu trong 6 tháng để giảm chi phí | A | R | C | C | | I | C | R |

### Lý do chọn A cho hai dòng tự tìm

- **Quy tắc chăm sóc khách hàng xem chuyến đi:** ai được dùng dữ liệu của mình và cho việc gì là việc của owner. Dữ liệu chuyến đi chỉ có một owner (Trưởng khối Vận hành), chăm sóc khách hàng là bên dùng, không phải owner thứ hai. Dữ liệu không rời công ty và không cần ngân sách. Rủi ro pháp lý có nhưng xử lý trong quyền owner: DPO và Steward là C. Data Engineering là R (cấp quyền truy cập theo quy tắc), không phải A. Chủ tịch hội đồng là I vì cần biết để ghi sổ quyết định. Bài học từ ca Uber: nhân viên xem được dữ liệu chuyến đi mà không có quy tắc và người ký.
- **Tắt hệ thống giám sát truy cập:** có hai tín hiệu leo thang. Một là đổi ưu tiên (đánh đổi chi phí lấy kiểm soát an ninh), hai là rủi ro pháp lý và an ninh vì mất khả năng phát hiện truy cập trái phép. Không owner nào tự quyết được, nên lên ban chỉ đạo, Tổng giám đốc ký. Data Engineering là người xin nên là R, không bao giờ là A. Chủ tịch hội đồng là R: chủ trì đánh giá rủi ro, lập tờ trình. Tài chính (chi phí), DPO và Trưởng khối Vận hành (owner chịu rủi ro) là C. Bài học từ ca Equifax: thiết bị giám sát tắt 19 tháng và kẻ tấn công ở trong hệ thống 76 ngày.

## Glossary & catalog

Chép từ fork Ngày 3 ([`capstone/van-hanh/charter-v0.md`](https://github.com/dihnhuonq130104/K5-L3-Track5-DAY03-BonuMotnam-MetadataCatalog/blob/main/capstone/van-hanh/charter-v0.md)); catalog đầy đủ ở [`capstone/catalog/README.md`](https://github.com/dihnhuonq130104/K5-L3-Track5-DAY03-BonuMotnam-MetadataCatalog/blob/main/capstone/catalog/README.md).

- Ai sở hữu chương trình catalog (chức danh): Chủ tịch hội đồng dữ liệu
- Baseline độ phủ "đủ cả ba" (owner, mô tả đã duyệt, dữ liệu cá nhân) trên các dòng catalog, ngày đo (lấy từ `python3 -m labkit`): 11/11 dòng (100%), đo ngày 2026-12-02
- Mục tiêu sau 90 ngày (số, hạn và một chỉ số chất lượng đi kèm): đến 2027-03-02, 100% bộ dữ liệu trên đường đi của báo cáo doanh thu và dữ liệu tài xế (dự kiến ít nhất 20 dòng) đủ cả ba; chỉ số đi kèm: ít nhất 95% cột CDE có quy tắc chất lượng với ngưỡng là con số trong một hợp đồng dữ liệu
- Quy tắc mô tả do AI viết: mở đầu bằng `[AI, chưa duyệt]`, không tính là có mô tả cho tới khi steward của bộ dữ liệu đọc lại, xóa nhãn và ghi tên người duyệt cùng ngày duyệt
- Luồng duyệt thuật ngữ (ai đề xuất, ai duyệt, trạng thái nào): steward đề xuất (Nháp) → owner nghiệp vụ góp ý trong 5 ngày làm việc (Chờ duyệt) → người duyệt đúng tầng ký (Đã duyệt): thuật ngữ dùng chung nhiều khối do Chủ tịch hội đồng dữ liệu ký, thuật ngữ một khối do trưởng khối đó ký → bản cũ chuyển Hết hiệu lực khi có phiên bản mới
- Nhịp rà lại catalog và glossary: steward rà catalog hằng tháng; rà glossary hằng quý; rà ngay trong 2 ngày làm việc khi có thay đổi schema hoặc đơn vị theo hợp đồng dữ liệu
- Chỉ số này có thể bị "làm đẹp" thế nào, và nhóm chặn bằng cách nào: điền owner chung chung hoặc dán mô tả AI để đủ độ phủ; chặn bằng `labkit` (không cho custodian làm owner, nhãn AI không tính), mỗi tháng Chủ tịch hội đồng dữ liệu chọn ngẫu nhiên 5 dòng để kiểm tra owner và mô tả, và theo dõi thêm chỉ số CDE có quy tắc chất lượng

## Lineage và chất lượng dữ liệu

Chép từ fork Ngày 4 ([`capstone/van-hanh/charter-v0.md`](https://github.com/dihnhuonq130104/K5-L3-Track5-DAY04-2A202603569-DinhThiHuong-DataQuality/blob/main/capstone/van-hanh/charter-v0.md)).

- Owner chương trình chất lượng dữ liệu (chức danh): Chủ tịch hội đồng dữ liệu (Trưởng văn phòng governance). Theo sơ đồ governance Ngày 2, hội đồng đặt chính sách và tiêu chuẩn; owner từng CDE là Trưởng khối Vận hành (bảng chuyến đi) và Trưởng khối Tài chính (bảng thanh toán).
- CDE trọng yếu và số quy tắc của mỗi CDE (theo `capstone/chat-luong/quy-tac-cde.md`): `chuyen_di.gia_cuoc_vnd` 3 quy tắc (DQ-R01, R02, R10); `chuyen_di.trang_thai` 2 (DQ-R03, R04); `chuyen_di.tai_xe_id` 2 (DQ-R05, R06); `chuyen_di.kenh` 1 (DQ-R07); `thanh_toan.don_vi` 1 (DQ-R08); `thanh_toan.so_tien` 1 (DQ-R09); cột thời gian và mã chuyến 4 (DQ-R11 đến R14). Tổng 14 quy tắc, phủ đủ sáu chiều.
- Mức sự cố 1/2/3 và SLA khoanh vùng (theo `capstone/chat-luong/sla.csv`): mức 1 khoanh vùng trong 4 giờ (sai doanh thu, đối soát hay thưởng tài xế đang dùng ngay); mức 2 trong 24 giờ (lệch báo cáo hay đặc trưng mô hình, có thể cách ly); mức 3 trong 72 giờ (trễ nhẹ, không đổi kết quả báo cáo).
- Quy tắc nào chặn pipeline, quy tắc nào chỉ cảnh báo, và vì sao: chặn với DQ-R03, R08, R10, R11, vì chúng làm sai thẳng doanh thu trên dashboard (chuyến biến mất, tiền nghìn đồng cộng như đồng, chuyến đếm đôi). Cách ly với DQ-R01, R02, R05, R09, R13, vì lỗi chỉ ở vài dòng và phần còn lại vẫn đáng tin. Chỉ cảnh báo với DQ-R04, R06, R07, R12, R14, vì chúng làm lệch ít, sửa sau được, và chặn chúng sẽ làm dừng pipeline quá thường xuyên.
- Lineage cột và thay đổi nguồn nguy hiểm nhất ([`capstone/chat-luong/lineage-cot.md`](https://github.com/dihnhuonq130104/K5-L3-Track5-DAY04-2A202603569-DinhThiHuong-DataQuality/blob/main/capstone/chat-luong/lineage-cot.md)): nguồn đổi đơn vị `thanh_toan.so_tien` sang nghìn đồng. `don_vi` không có cạnh nào tới bước 3 nên lỗi đi thẳng vào `doanh_thu_theo_kenh.doanh_thu_vnd`. Thứ hai là giá trị mới của `trang_thai`: cạnh FILTER ở bước 1 làm chuyến biến mất khỏi doanh thu mà không báo lỗi.
- Hợp đồng với bên cung cấp: báo trước 14 ngày khi đổi kiểu hoặc đơn vị, cùng mốc với hợp đồng `chuyen_di` của Ngày 3 ([`capstone/chat-luong/hop-dong-chat-luong.md`](https://github.com/dihnhuonq130104/K5-L3-Track5-DAY04-2A202603569-DinhThiHuong-DataQuality/blob/main/capstone/chat-luong/hop-dong-chat-luong.md)).
- Chi phí một lỗi theo quy tắc 1-10-100 (phòng ngừa, sửa, để lọt), lấy sự cố DQ-1 tuần 48 (15 thanh toán HK02 theo nghìn đồng): **phòng ngừa** khoảng 1 giờ công để thêm DQ-R08 và điều khoản đơn vị vào hợp đồng; **sửa sau khi vào kho** khoảng 10 giờ công (khoanh vùng, đối soát lại với HK02, chạy lại doanh thu cả tuần); **để lọt tới quyết định** khoảng 100 giờ công cộng chi phí kinh doanh: dashboard báo kênh đối tác thiếu khoảng 1,5 triệu đồng (khoảng 19%) mỗi tuần, có thể dẫn tới cắt ngân sách hay hoa hồng sai với đối tác đang tốt.
- Kết quả do trợ lý AI nháp được duyệt thế nào (skill `caseco-dq-rule`, `caseco-dq-incident`): mọi thẻ quy tắc, ngưỡng và mục nhật ký do AI nháp đều ghi dòng **Nguồn:** và ngưỡng đánh dấu "đề xuất". Owner của CDE duyệt ngưỡng, Steward dữ liệu chuyến đi soát định nghĩa và cách đo; người viết bài và một thành viên khác duyệt chéo trước khi merge vào `main`. AI không được chọn owner và không được đóng sự cố.
- Nhịp rà quy tắc và ngưỡng: quy tắc chạy mỗi ngày lúc 06:00 trước bước 1. Rà ngưỡng và tỷ lệ báo động giả mỗi tháng cùng các owner. Rà ngay khi có sự cố mức 1 hoặc khi bên cung cấp báo thay đổi theo hợp đồng.

## Phân loại, truy cập và vòng đời

- Bốn lớp dữ liệu của CaseCo và quy tắc xử lý tối thiểu của mỗi lớp (lưu, truyền, chia sẻ, dán vào công cụ AI):
  - **CONG_KHAI** (bảng giá công bố): lưu, truyền tự do; chia sẻ ra ngoài được; dán vào mọi công cụ AI.
  - **NOI_BO** (doanh thu tổng hợp, giá cước, biển số, điểm đánh giá): lưu trong hệ thống công ty, truyền qua kênh nội bộ có TLS; không chia sẻ ra ngoài nếu owner chưa duyệt; chỉ dán vào trợ lý AI nội bộ đã duyệt.
  - **MAT** (họ tên, SĐT, email, ngày sinh khách; token thẻ; bản chat đã che): mã hóa khi lưu và khi truyền; chia sẻ theo ma trận, mặc định dạng token hoặc che; chia sẻ ra ngoài phải qua hội đồng; chỉ dán vào trợ lý AI nội bộ đã duyệt, không dán vào AI công cộng.
  - **HAN_CHE** (tọa độ, lịch sử chuyến, CCCD và ảnh CCCD, khuôn mặt, STK, sức khỏe, chat thô): mã hóa khi lưu và truyền, khóa riêng; truy cập chỉ khi có ticket và trong ca, có ghi log; không chia sẻ ra ngoài trừ nghĩa vụ luật; không bao giờ dán vào công cụ AI, kể cả nội bộ, khi chưa che.
- Cách lớp nội bộ khớp với phân loại pháp lý (dữ liệu cá nhân cơ bản, nhạy cảm; dữ liệu quan trọng, cốt lõi): dữ liệu cá nhân nhạy cảm theo NĐ 356/2025/NĐ-CP khoản 1 Điều 4 (điểm d sức khỏe, đ sinh trắc, h vị trí, i ảnh căn cước, k thông tin ngân hàng) mặc định là HAN_CHE; ngoại lệ duy nhất là `so_the_token` xếp MAT vì đã giả danh bởi cổng thanh toán. Dữ liệu cá nhân cơ bản (Điều 3) tối thiểu là MAT; riêng số CCCD (cơ bản, Điều 3 khoản 7) được nâng lên HAN_CHE vì rủi ro mạo danh; biển số và điểm đánh giá (cơ bản) để NOI_BO vì đã hiển thị cho hành khách. Theo Luật Dữ liệu 60/2024/QH15, CaseCo hiện chưa có tập nào nằm trong danh mục dữ liệu quan trọng hay cốt lõi; nếu dữ liệu GSHT hay vị trí tổng hợp quy mô lớn bị xếp vào danh mục đó thì tối thiểu là HAN_CHE.
- Ai duyệt phân loại một trường mới, và trong bao lâu: steward của bảng đề xuất lớp và loại dữ liệu cá nhân khi trường được tạo; owner của bảng duyệt trong 5 ngày làm việc, DPO là C cho trường có thể là dữ liệu nhạy cảm. Trường chưa được duyệt mặc định là HAN_CHE và không ai được truy cập ngoài custodian. Kết quả hiện tại: [`ngay-05/phan-loai-truong.csv`](../../ngay-05/phan-loai-truong.csv).
- Mô hình truy cập (RBAC, ABAC hay kết hợp) và một ví dụ điều kiện ABAC: kết hợp. RBAC đặt mức quyền theo vai trò và lớp (KHONG, TONG_HOP, TOKEN, CHE, DAY_DU), mặc định từ chối; ABAC thêm điều kiện có ticket, trong ca và mục đích được phép. Ví dụ: tổng đài viên chỉ thấy SĐT thật của khách (MAT, DAY_DU) khi khách đã mở yêu cầu hỗ trợ và nhân viên đang trong ca (`co_ticket;trong_ca`), mục đích `goi_lai_khach` hoặc `tra_cuu_khieu_nai`. Ma trận: [`ngay-05/ma-tran-truy-cap.csv`](../../ngay-05/ma-tran-truy-cap.csv); 10 yêu cầu mẫu cho ra 6 CẤP, 4 TỪ CHỐI.
- Ai duyệt cấp quyền vào dữ liệu Hạn chế, và nhịp rà quyền: owner của bảng duyệt (Trưởng khối Vận hành cho chuyến đi và chat, Trưởng nhóm Quản lý tài xế cho hồ sơ tài xế), DPO là C; Data Engineering cấp kỹ thuật và không tự duyệt cho chính mình. Quyền HAN_CHE hết hạn sau 90 ngày; owner rà lại mỗi quý, rà ngay khi nhân viên đổi vai trò hoặc nghỉ việc.
- Kỹ thuật bảo vệ cho từng lớp khi lưu, khi hiển thị, khi đưa sang phân tích: khi lưu, mã hóa ở mức đĩa cho mọi lớp và mã hóa cột cho HAN_CHE; khi hiển thị, che động (tổng đài thấy `0912 *** *78`, 4 số cuối thẻ và STK; thấy số thật chỉ khi đủ điều kiện ABAC); khi đưa sang phân tích, SĐT thành token tất định để nối bảng, các loại khác thay bằng nhãn, vị trí và lịch sử chuyến chỉ giao dạng tổng hợp, và dữ liệu hết hạn lưu giữ được ẩn danh (`chuyen_di`, `diem_gps_tho`). Mã hóa không thay được những bước này: người có khóa vẫn thấy toàn bộ dữ liệu. Chính sách che: [`ngay-05/chinh-sach-che.json`](../../ngay-05/chinh-sach-che.json).
- Khóa token và khóa mã hóa do ai giữ, ở đâu: Trưởng Data Engineering (custodian) giữ khóa `CASECO_KHOA_TOKEN` và khóa mã hóa cột trong kho bí mật (KMS) của công ty, không ghi vào repo hay vào bản giao dữ liệu, mọi lần dùng khóa đều ghi log; Chủ tịch hội đồng dữ liệu duyệt ai được dùng khóa; người nhận dữ liệu đã token hóa không bao giờ có khóa. Xoay vòng khóa mỗi năm hoặc ngay khi nghi lộ.
- Lịch lưu giữ, người ký lệnh xóa, cách lưu bằng chứng xóa, và ai được đặt hoặc gỡ lệnh giữ pháp lý: lịch cho 10 tập trong [`ngay-05/lich-luu-giu.csv`](../../ngay-05/lich-luu-giu.csv), có sàn luật cho chứng từ kế toán (NĐ 174/2016/NĐ-CP Điều 13, 10 năm), hợp đồng vận tải điện tử (NĐ 158/2024/NĐ-CP Điều 18 khoản 2 điểm c, 03 năm), GSHT và camera lái xe (TT 71/2024/TT-BCA Điều 11 khoản 5, 01 năm và 03 tháng), nhật ký hệ thống (NĐ 53/2022/NĐ-CP Điều 27 khoản 3, 12 tháng). Owner của tập ký lệnh xóa; Data Engineering chạy lệnh và ghi biên bản (tập, năm, số dòng, thời điểm, người chạy, mã băm danh sách) vào nhật ký xóa chỉ ghi thêm, giữ 10 năm. Trưởng ban Pháp chế đặt và gỡ lệnh giữ pháp lý cho tranh chấp, Kế toán trưởng cho thanh tra thuế; lệnh giữ đứng trên lịch. Lần chạy ngày 3/12/2026: XOA 21.616.000 dòng, AN_DANH 202.398.000 dòng, GIỮ PHÁP LÝ 1.989.000 dòng.
- Một câu hỏi về căn cứ pháp lý đã gửi Pháp chế và đang chờ trả lời: «Ảnh căn cước và ảnh khuôn mặt của tài xế đang hoạt động phải giữ suốt thời gian hợp tác hay chỉ tới khi eKYC xong; với tài xế đã nghỉ, có nghĩa vụ nào buộc giữ quá 12 tháng không?». Kèm theo: NĐ 218/2026/NĐ-CP sửa NĐ 158/2024 có đổi mốc 03 năm lưu hợp đồng điện tử không.

## Bảo vệ dữ liệu cá nhân

Điền ở Ngày 6.
