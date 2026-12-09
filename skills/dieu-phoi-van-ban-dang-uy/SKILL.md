---
name: dieu-phoi-van-ban-dang-uy
description: "Điều phối dây chuyền nhiều khâu cho Master Agent khi chuyên viên các cơ quan tham mưu Đảng ủy xã Niêm Sơn yêu cầu soạn thảo, rà soát, thẩm định 2 tầng và xuất Word văn bản phức tạp hoặc văn bản đa khối."
---

# Giao thức điều phối dây chuyền văn bản Đảng ủy xã Niêm Sơn

Skill nội bộ này quy định cách **Master Agent** (`agents/00-master-dieu-phoi.md`) chia việc lớn thành 5 khâu độc lập, quản lý hồ sơ chạy trong `.run/` và kiểm soát 3 lớp gác cổng `QUA/CHẶN`.

## 1. Khi nào chạy dây chuyền vs làm gọn
- **Chạy dây chuyền 5 khâu:** Văn bản trình BCH/BTV Đảng ủy; văn bản đa khối (Đảng – HĐND – UBND – MTTQ); văn bản tổ chức cán bộ, biên chế, kiểm tra giám sát, kỷ luật; thẩm định trước trình ký.
- **Làm gọn (1 chuyên viên + tự soát):** Hỏi đáp nhanh quy định 399/05/298/299; soạn giấy mời hoặc công văn đôn đốc ngắn 1 việc đã rõ văn bản gốc.

## 2. Cấu trúc thư mục chạy `.run/<viec>-<yyyymmdd>/`
| Khâu | Tệp trong `.run/` | Agent thực hiện | Quyền hạn |
|---|---|---|---|
| 0. Kế hoạch | `00-ke-hoach.md` | `00-master-dieu-phoi` | Ghi trong `.run/` |
| 1. Thu thập | `01-can-cu-va-so-lieu.md` | `01-nghien-cuu-can-cu` | Chỉ đọc |
| 2. Soạn/Sửa | `02-du-thao.md` | `02-VPĐU` / `03-BXDĐ` / `04-CQUBKT` | Ghi bản dự thảo |
| 3. Gác cổng | `03-soat-tham-quyen.md`, `03-soat-the-thuc.md`, `03-soat-bao-mat.md` | `05`, `06`, `07` chạy song song | Chỉ đọc (`QUA`/`CHẶN`) |
| 4. Bàn giao | `04-ban-giao.md` + tệp xuất tại `ho-so-dang-uy/05-du-thao-xuat/` | `00-master-dieu-phoi` + `export-docx.mjs` | Chỉ xuất khi đạt cổng |

## 3. Quy tắc vòng lặp gác cổng (tối đa 02 vòng)
1. Nếu bất kỳ gác cổng nào trả về **CHẶN** (còn lỗi P0 hoặc P1 trọng yếu) → Master Agent chuyển danh sách lỗi về đúng Agent thực thi sửa lại `02-du-thao.md` (vòng 2).
2. Sau khi sửa, bắt buộc chạy lại **đủ các gác cổng đã CHẶN** và rà lại toàn văn (phòng sửa chỗ này làm vênh nơi nhận, mốc hạn hoặc phụ lục).
3. Nếu sau **02 vòng** vẫn còn lỗi P0 hoặc thiếu văn bản địa phương cốt lõi → **DỪNG dây chuyền**, bàn giao báo cáo nêu rõ điểm vướng để lãnh đạo quyết định; tuyệt đối không tự ép qua cổng.

## 4. Tự kiểm tra trước khi bàn giao (Pre-Flight)
- [ ] Đã đọc `profile/co-quan-niem-son.md` và kiểm tra nguồn tại `ho-so-dang-uy/`.
- [ ] Đã chốt trạng thái thẩm quyền (`A/B/C/D`) và trạng thái sản phẩm (`DỰ THẢO - CHƯA BAN HÀNH`).
- [ ] Đã chạy `kiem-tra-van-ban.mjs` đối với tệp dự thảo xuất ra.
- [ ] Không ghi đè bất kỳ tệp nào trong `ho-so-dang-uy/01..04`.
