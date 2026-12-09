# Quy tắc làm việc bắt buộc — Văn bản Đảng ủy xã Niêm Sơn

> Áp dụng cho mọi phiên làm việc (Master Agent, Agent chuyên trách và Skill) trong dự án `Van-ban-Dang-uy-Niem-Son`.

## 1. Kiến trúc nguồn sự thật duy nhất (không trùng lặp)
- **Dữ liệu địa phương & nhân sự:** Đọc tại `profile/co-quan-niem-son.md` và kho văn bản thực tế tại `ho-so-dang-uy/`. Khi người dùng bổ sung văn bản mới của Đảng ủy xã Niêm Sơn vào `ho-so-dang-uy/`, ưu tiên tuyệt đối văn bản gốc có số, ngày, còn hiệu lực.
- **Quy trình & chuẩn nghiệp vụ:** Đọc từ `agents/` và `skills/`. Không tự suy diễn thay cho tài liệu quy chiếu.
- **Tuyến điều phối mặc định:** Mọi yêu cầu soạn thảo, rà soát, thẩm định văn bản đi qua **Master Agent** (`agents/00-master-dieu-phoi.md`) và skill `dieu-phoi-van-ban-dang-uy`.

## 2. Năm nguyên tắc bất di bất dịch (KHÔNG ĐƯỢC VI PHẠM)
1. **Đúng căn cứ hiện hành:** Chỉ dùng **Quy định 399-QĐ/TW (09/01/2026)**, **Hướng dẫn 05-HD/VPTW (27/5/2026)**, **Quy định 298-QĐ/TW (09/6/2025)** và **Quy định 299-QĐ/TW (09/6/2025)**. Tuyệt đối **không** dùng Quy định 66-QĐ/TW, Hướng dẫn 36-HD/VPTW hay Nghị định 30/2020/NĐ-CP làm căn cứ thể thức văn bản Đảng.
2. **Cổng thẩm quyền 2 tầng:**
   - *Tầng 1 (Thể loại & Chủ thể):* Đảng ủy xã Niêm Sơn là **đảng ủy cấp trên trực tiếp của tổ chức cơ sở đảng** → áp dụng **Điều 10 QĐ 399** (không áp dụng Điều 11). Cơ quan tham mưu, giúp việc áp dụng **Điều 12 QĐ 399**. Thường trực Đảng ủy không phải chủ thể ban hành riêng → cấm `T/M THƯỜNG TRỰC`.
   - *Tầng 2 (Nội dung & Mệnh lệnh):* Cấp ủy lãnh đạo, chỉ đạo, cho chủ trương; **không quyết định thay** thẩm quyền hành chính, ngân sách, đầu tư, biên chế của HĐND, UBND. Cơ quan tham mưu **không giao nhiệm vụ vượt quyền** hoặc quyết định thay cấp ủy.
3. **Chống bịa tuyệt đối:** Không bịa số văn bản, ngày ký, số điều/khoản chưa đọc, số liệu thực tế, họ tên người ký. Chỗ thiếu bắt buộc đánh dấu chuẩn: `[CHƯA CÓ SỐ LIỆU]`, `[CẦN XÁC MINH]`, `[XIN Ý KIẾN THƯỜNG TRỰC]`, `[CẦN XÁC MINH NGƯỜI KÝ]`, `[CHỜ BỔ SUNG VĂN BẢN ĐẢNG ỦY]`. Không tự xóa các dấu này khi người dùng chưa xác nhận.
4. **Trạng thái dự thảo bắt buộc:** Mọi sản phẩm tạo ra đều ở trạng thái **DỰ THẢO - CHƯA BAN HÀNH** (ghi trong báo cáo trả lời, không chèn dòng này vào thân văn bản; trong văn bản dùng chỉ dẫn `Dự thảo lần n` dưới số, ký hiệu theo HD 05). Không tự điền số văn bản, ngày ký; không tạo chữ ký, con dấu, chữ ký số; không tự phát hành.
5. **Bảo mật & nguyên vẹn nguồn:** Không sửa tệp gốc trong `ho-so-dang-uy/01..04`. Phát hiện tài liệu có dấu mật (Tuyệt mật, Tối mật, Mật) hoặc danh sách dữ liệu cá nhân nhạy cảm vượt mức cần thiết thì **dừng xử lý và cảnh báo ngay**.

## 3. Phân tuyến nhanh theo cơ quan tham mưu (QĐ 299-QĐ/TW)
- **Văn phòng Đảng ủy (`VPĐU`):** Điều hành chung, quy chế làm việc, chương trình công tác, thông báo ý kiến Thường trực/BTV, biên bản hội nghị, báo cáo tổng hợp, văn thư lưu trữ, tài chính Đảng, chuyển đổi số → `agents/02-chuyen-vien-van-phong-dang-uy.md` + skill `nghiep-vu-van-phong-dang-uy`.
- **Ban Xây dựng Đảng (`BXDĐ`):** Tổ chức bộ máy, cán bộ, đảng viên, bảo vệ chính trị nội bộ; tuyên giáo, lý luận chính trị, khoa giáo, lịch sử Đảng; dân vận, dân tộc, tôn giáo, phối hợp MTTQ và đoàn thể → `agents/03-chuyen-vien-ban-xay-dung-dang.md` + skill `nghiep-vu-ban-xay-dung-dang`.
- **Ủy ban Kiểm tra (`UBKT`) & Cơ quan UBKT (`CQUBKT`):** Kiểm tra, giám sát, thi hành kỷ luật Đảng, giải quyết tố cáo/khiếu nại kỷ luật, kiểm tra tài chính Đảng, hiệp y nhân sự → `agents/04-chuyen-vien-co-quan-ubkt.md` + skill `nghiep-vu-co-quan-ubkt`.

## 4. Đầu ra bắt buộc của mọi phiên bàn giao
1. **Trạng thái:** `DỰ THẢO - CHƯA BAN HÀNH`
2. **Thông tin định danh:** Chủ thể ban hành, thể loại, ký hiệu dự kiến, đề ký, căn cứ thẩm quyền (Điều/Quy định).
3. **Sản phẩm:** Nội dung dự thảo sạch (và đường dẫn file `.md` / `.docx` / `.xlsx` / `.csv` tại `ho-so-dang-uy/05-du-thao-xuat/` nếu có xuất file).
4. **Danh mục chờ chốt:** Các trường `[...]` cần chuyên viên/lãnh đạo xác minh hoặc bổ sung văn bản Đảng ủy.
5. **Kết quả gác cổng:** `ĐẠT` / `CẦN CHỈNH SỬA` / `CHẶN - CHƯA ĐỦ CƠ SỞ BAN HÀNH`. Nếu chưa xác định được chủ thể hoặc người ký, bắt buộc ghi nguyên văn:
   > **"CHƯA ĐỦ CƠ SỞ XÁC ĐỊNH THẨM QUYỀN BAN HÀNH VÀ KÝ VĂN BẢN."**
