# Lab 5 · Ai được xem, ở dạng nào, trong bao lâu · Nhóm DenHong

> Điền trong giờ. Mỗi ô "…" phải được thay bằng nội dung thật trước khi chạy `python3 -m labkit`.
> Ghi đúng kết quả máy in ra; không chạy lại cho tới khi đẹp.

## Chặng 1 · Nhận diện dữ liệu cá nhân trong chat (tập dev)

| Lần chạy | Bộ nhận diện đã có | Precision | Recall | F1 | Báo nhầm đáng chú ý nhất |
|---|---|---:|---:|---:|---|
| Khởi đầu | EMAIL, SDT đơn giản | 1.00 | 0.14 | 0.25 | Không có báo nhầm (0); vấn đề là bỏ sót 72 giá trị, kể cả SDT viết `0889.666.374` hay `+84 37 255 4472` |
| Sau khi sửa | EMAIL, SDT (3 mẫu: di động 0x, +84, cố định 02x), CCCD (kiểm mã tỉnh), BIEN_SO, STK (cần ngữ cảnh), THE (kiểm Luhn), HO_TEN, DIA_CHI | 1.00 | 1.00 | 1.00 | Không có trên tập dev. Thử riêng `--van-ban`: tên phố đặt theo tên người («12 Nguyễn Trãi») bị bắt là HO_TEN |

- Bộ nhận diện nào khó nhất, vì sao: CCCD. Số khiếu nại cũng là 12 số bắt đầu bằng 0 và ba số đầu (`017`, `053`) lại là mã tỉnh hợp lệ, nên kiểm mã tỉnh không loại được; phải thêm `loai_tru` («khiếu nại», «mã hồ sơ», «stk», «tài khoản»). Lần chạy giữa chừng CCCD còn bỏ sót 3 (F1 tổng 0.98) vì regex chặn dấu chấm đứng sau dãy số, làm hỏng các câu kết thúc bằng «căn cước 075222787582.»; nhóm đổi thành chỉ chặn dấu chấm nối tiếp bằng chữ số.
- Một báo nhầm nhóm cố ý chấp nhận (và vì sao chấp nhận được): tên phố trùng tên người («Nguyễn Trãi», «Trần Hưng Đạo» khi không có «số/ngõ» đứng trước) bị che thành `<HO_TEN>`. Khi che trước lúc chia sẻ, che oan một tên phố chỉ làm mất chút ngữ cảnh, còn bỏ sót một họ tên là lộ dữ liệu cá nhân; HO_TEN cũng không tính điểm.
- Nguồn của các mẫu regex (`Nhóm` hoặc tên công cụ AI và phần nhóm sửa): Claude (trợ lý AI của Anthropic) viết nháp mẫu cho cả 8 loại theo bảng regex trong handout 13. Nhóm thử từng bẫy (hotline `1900 6868`, số khiếu nại 12 số, mã giao dịch 16 số, mã chuyến `CX48xxx`, mã khuyến mãi, tiền, ngày, km) bằng `--van-ban`, sửa lookahead dấu chấm cuối câu, thêm `loai_tru` cho CCCD, và chỉ chỉnh theo tập dev.

## Chặng 2 · Che theo người nhận

| Loại | Toán tử trong `chinh-sach-che.json` | Người nhận bản đã che | Vì sao chọn toán tử này |
|---|---|---|---|
| SDT | `token` | Nhà khoa học dữ liệu | Cần nối chat với chuyến theo khách và đếm theo khách mà không thấy số; là loại duy nhất thật sự cần nối nên là loại duy nhất dùng token |
| CCCD | `thay:<CCCD>` | Nhà khoa học dữ liệu, tổng đài tra cứu | Không vai trò nào cần số căn cước trong chat; chỉ cần biết «ở đây có một số căn cước». Không dùng token vì token tất định cho phép nối hồ sơ một người qua nhiều tập |
| STK | `che:4` | Tổng đài tra cứu khiếu nại về tiền thưởng | Tổng đài chỉ cần đối chiếu 4 số cuối với tài xế; nhà khoa học dữ liệu không cần giá trị này |
| THE | `che:4` | Tổng đài tra cứu khiếu nại «thẻ bị trừ hai lần» | Khớp với `thanh_toan.so_the_4_so_cuoi` mà cổng thanh toán đã trả; không giữ được đủ 16 số để dùng thẻ |
| HO_TEN | `thay:<HO_TEN>` | Nhà khoa học dữ liệu, trợ lý AI nội bộ | Tên không cần cho phân tích; khách đã được nối bằng token SDT |

- Nhà khoa học dữ liệu cần nối chat với chuyến theo khách mà không thấy số điện thoại. Toán tử nào làm được, và vì sao `thay` không làm được: `token`. Token là HMAC-SHA256 của số đã chuẩn hóa nên cùng một số (dù viết `0912 345 678` hay `+84 912 345 678`) luôn ra cùng `TK_SDT_xxxx`, nối được với bảng chuyến đã token hóa bằng cùng khóa. `thay` biến mọi số thành cùng nhãn `<SDT>` nên không phân biệt được khách nào với khách nào. Đổi lại, token vẫn là dữ liệu cá nhân đã giả danh, nên chỉ dùng cho SDT.
- Ai giữ khóa `CASECO_KHOA_TOKEN` (không phải người nhận dữ liệu), và nhân viên tổng đài được thấy số thật trong trường hợp nào: Trưởng Data Engineering (custodian) giữ khóa trong kho bí mật của công ty, mọi lần dùng khóa đều ghi log; Chủ tịch hội đồng dữ liệu duyệt ai được dùng khóa. Nhà khoa học dữ liệu, Marketing và các bên nhận bản token hóa không bao giờ có khóa. Tổng đài làm việc trên bản che và chỉ thấy số thật khi khách đã mở yêu cầu hỗ trợ (có ticket) và đang trong ca, đúng điều kiện `co_ticket;trong_ca` của ô `tong_dai_vien × MAT` trong ma trận.
- Bản `ket-qua/chat_kiem_da_che.csv` có được dán vào trợ lý AI công cộng không? Trả lời theo lớp dữ liệu của bản đã che: Không. Bản đã che vẫn chứa token SDT (dữ liệu cá nhân đã giả danh) và regex không bảo đảm bắt hết họ tên, nên nhóm xếp bản này vào lớp MAT. Lớp MAT chỉ được dán vào trợ lý AI nội bộ đã được duyệt; trợ lý AI công cộng chỉ nhận dữ liệu CONG_KHAI.

## Chặng 3 · Ma trận truy cập trên 10 yêu cầu

| Yêu cầu | Kết quả máy in | Nhóm có đồng ý không | Nếu không, nhóm sửa gì trong ma trận |
|---|---|---|---|
| Y01 | CẤP (ho_ten, so_dien_thoai: DAY_DU) | Đồng ý: gọi lại khách cần số thật, có ticket và trong ca | Không sửa |
| Y02 | TỪ CHỐI (so_cccd HAN_CHE: mục đích goi_lai_khach không được phép) | Đồng ý: gọi lại khách không cần số căn cước tài xế | Không sửa; nhóm đã thêm danh sách mục đích cho ô tong_dai_vien × HAN_CHE để chặn đúng ca này |
| Y03 | CẤP (tọa độ: TONG_HOP, giá: DAY_DU) | Đồng ý: mô hình giá dùng tọa độ gộp theo ô lưới là đủ, không cần điểm đón chính xác của từng người | Không sửa |
| Y04 | CẤP (so_dien_thoai: TOKEN, lich_su_chuyen: TONG_HOP) | Đồng ý: nối theo khách bằng token, lịch sử chuyến giao dạng gộp theo token (số chuyến, tổng cước) | Không sửa; nếu cần từng chuyến thì yêu cầu mới phải qua owner duyệt |
| Y05 | CẤP (email: TOKEN, dong_y_tiep_thi: DAY_DU) | Đồng ý: Marketing chọn tệp theo token, hệ thống gửi thư giải token; chỉ gửi cho dòng `dong_y_tiep_thi = true` | Không sửa |
| Y06 | TỪ CHỐI (tọa độ HAN_CHE: KHONG) | Đồng ý: dùng vị trí để gửi khuyến mãi là mục đích mới, cần sự đồng ý riêng | Không sửa |
| Y07 | CẤP (anh_cccd, so_cccd: DAY_DU) | Đồng ý: duyệt hồ sơ tài xế cần đối chiếu ảnh và số căn cước, có ticket và trong ca | Không sửa |
| Y08 | TỪ CHỐI (khai_bao_suc_khoe: thiếu co_ticket, trong_ca) | Đồng ý: dữ liệu sức khỏe, ngoài ca, không ticket; xếp ca chỉ cần cờ «đủ điều kiện lái» | Không sửa |
| Y09 | TỪ CHỐI (noi_dung_chat: thiếu trong_ca) | Đồng ý: chat thô thuộc HAN_CHE, tra cứu ngoài ca phải chờ ca trực hoặc xin cấp khẩn có ghi log | Không sửa |
| Y10 | CẤP (doanh_thu_theo_kenh_tuan: DAY_DU) | Đồng ý: số liệu tổng hợp, không gắn người | Không sửa |

- Một chỗ cần tách nhiệm vụ (segregation of duties) trong CaseCo: nhân viên vận hành tài xế được sửa số tài khoản nhận thu nhập của tài xế thì không được duyệt lệnh chi thưởng vào tài khoản đó; lệnh chi do Tài chính duyệt. Tương tự, người giữ khóa token (Data Engineering, custodian) không được là người nhận dữ liệu đã token hóa, và người duyệt quyền vào dữ liệu Hạn chế (owner) tách khỏi người cấp quyền kỹ thuật (Data Engineering).

## Chặng 4 · Lịch lưu giữ

| Việc | Tổng số dòng (từ `kiem_luu_giu.py`) |
|---|---:|
| XOA | 21.616.000 |
| AN_DANH | 202.398.000 |
| LUU_TRU_LANH | 0 |
| GIỮ PHÁP LÝ | 1.989.000 |

- Ba tập có sàn luật vận tải (`chuyen_di`, `du_lieu_gsht`, `hinh_anh_lai_xe`): văn bản, điều, số tháng tối thiểu; và vì sao `diem_gps_tho` không theo sàn GSHT: `chuyen_di` theo NĐ 158/2024/NĐ-CP Điều 18 khoản 2 điểm c (dữ liệu hợp đồng điện tử tối thiểu 03 năm, nhóm đặt 36 tháng). `du_lieu_gsht` theo TT 71/2024/TT-BCA Điều 11 khoản 5 (tối thiểu 01 năm, nhóm đặt 12 tháng). `hinh_anh_lai_xe` cùng khoản (tối thiểu 03 tháng, nhóm đặt 3 tháng tính từ cuối năm tạo nên ảnh nào cũng được giữ ít nhất 3 tháng). `diem_gps_tho` đến từ app tài xế, không phải thiết bị GSHT, nên không thuộc phạm vi TT 71/2024; hạn do CaseCo đặt (6 tháng rồi ẩn danh) theo mục đích điều phối và tính cước.
- Tập dữ liệu nhóm chưa chắc căn cứ pháp lý, và câu hỏi gửi Pháp chế: `anh_cccd_tai_xe`. Câu hỏi: «Ảnh căn cước của tài xế đang hoạt động phải giữ suốt thời gian hợp tác hay chỉ tới khi eKYC xong? Với tài xế đã nghỉ, có nghĩa vụ nào (thuế, lao động, vận tải) buộc giữ quá 12 tháng không?». Kèm theo: NĐ 218/2026/NĐ-CP sửa NĐ 158/2024 có đổi mốc 03 năm lưu hợp đồng điện tử không.
- Vì sao dữ liệu đang giữ pháp lý không được xóa dù đã hết hạn, và ai được gỡ lệnh giữ: dữ liệu đó là chứng cứ của vụ kiện tai nạn 8/2022 đang xét xử; xóa sẽ là hủy chứng cứ. Lệnh giữ đứng trên lịch lưu giữ. Chỉ người đặt lệnh (Trưởng ban Pháp chế cho vụ kiện, Kế toán trưởng cho thanh tra thuế) được gỡ và phải ghi ngày hết hiệu lực vào `giu_phap_ly.csv`. Ví dụ: lệnh giữ ảnh CCCD năm 2020 đã hết hiệu lực 30/6/2025 nên năm 2020 trở lại lịch bình thường và bị xóa.
- Ai ký lệnh xóa, và bằng chứng xóa lưu ở đâu: owner của từng tập ký lệnh (Trưởng khối Vận hành, Trưởng khối Tài chính, Trưởng nhóm Quản lý tài xế, Chủ tịch hội đồng dữ liệu cho nhật ký đăng nhập), Trưởng ban Pháp chế xác nhận không còn lệnh giữ. Data Engineering (custodian) chạy lệnh và ghi biên bản xóa (tập, năm, số dòng, thời điểm, người chạy, mã băm danh sách đã xóa) vào nhật ký xóa chỉ ghi thêm; biên bản giữ 10 năm cùng chứng từ kế toán.

**Kết luận:** Nhóm đã phân loại 20 trường, viết ma trận mặc định từ chối có điều kiện cho dữ liệu Hạn chế, nhận diện đủ 6 loại bắt buộc (F1 tập dev 1.00) và lập lịch lưu giữ tôn trọng ba lệnh giữ pháp lý đang hiệu lực. Mã hóa không giải quyết được quyền riêng tư: người có khóa vẫn thấy hết, nên điều quyết định là ai được thấy, ở dạng nào (token, che, gộp) và trong bao lâu. Điểm yếu nhất còn lại là lịch lưu giữ tính theo năm tạo nên xóa cả ảnh căn cước của tài xế đang hoạt động; cần thêm cột ngày nghỉ việc vào kho và chờ Pháp chế trả lời.
