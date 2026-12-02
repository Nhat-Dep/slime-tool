# 🐙 Slime Tool — Addon Xúc Tu Rig Sẵn cho Blender

[![Blender](https://img.shields.io/badge/Blender-5.0%2B-orange?logo=blender&logoColor=white)](https://www.blender.org/)
[![Release](https://img.shields.io/github/v/release/Nhat-Dep/slime-tool?label=Phi%C3%AAn%20b%E1%BA%A3n&color=blue)](https://github.com/Nhat-Dep/slime-tool/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/Nhat-Dep/slime-tool/total?label=L%C6%B0%E1%BB%A3t%20t%E1%BA%A3i&color=brightgreen)](https://github.com/Nhat-Dep/slime-tool/releases)
[![License: GPL v2+](https://img.shields.io/badge/License-GPL%20v2%2B-green.svg)](LICENSE)

> **Slime Tool** là bộ công cụ slime cho **Blender 5.0+**, khởi đầu với công cụ tạo **xúc tu rig sẵn (Pre-rigged Tentacles)** có vòng điều khiển bám theo thân, mở rộng chiều dài vô hạn, kéo giãn, mọc dọc theo đường cong, tự động uốn sóng 3D và hỗ trợ bake xương xuất FBX.
>
> *Phát triển từ công cụ xúc tu tích hợp của **DaskToon** và tương thích ngược dữ liệu (`Armature.dasktoon_tentacle`) giữa file DaskToon và file Blender.*

---

## 📥 Tải về (Miễn phí)

👉 **[Tải bản mới nhất tại trang Releases (`slime_tool-1.0.0.zip`)](https://github.com/Nhat-Dep/slime-tool/releases/latest)**

> **Mẹo nhận thông báo khi có bản cập nhật mới:** Bấm nút **Watch → Custom → Releases** ở góc trên cùng bên phải trang GitHub này để nhận email tự động mỗi khi ra bản update!

---

## 🎬 Video Demo

- 🎥 **Demo 1:** Tải/xem `Screen Recording 2026-12-02 193140.mp4` trong mục **[Releases v1.0.0](https://github.com/Nhat-Dep/slime-tool/releases/tag/v1.0.0)**
- 🎥 **Demo 2:** Tải/xem `Screen Recording 2026-12-02 193439.mp4` trong mục **[Releases v1.0.0](https://github.com/Nhat-Dep/slime-tool/releases/tag/v1.0.0)**

<!-- Nếu sau này bạn up video lên YouTube, bỏ comment dòng dưới và thay VIDEO_ID để hiện thumbnail bấm xem ngay trên GitHub:
[![Xem Demo trên YouTube](https://img.youtube.com/vi/VIDEO_ID/maxresdefault.jpg)](https://www.youtube.com/watch?v=VIDEO_ID)
-->

---

## ✨ Tính năng chính (v1.0.0)

- **Tạo nhanh 1 click (`Add > Tentacle`):** Tự động sinh trọn bộ **Path Curve + Rig điều khiển (`CTRL_*`) + Chuỗi xương Spline IK (`DEF_*`) + Mesh xúc tu**.
- **Mở rộng Path vô hạn:** Chuyển nhanh sang `Edit Path` để vẽ hoặc extrude dài tùy ý, sau đó bấm `Finish Path and Sync` để đồng bộ lại toàn bộ xương và mesh.
- **Điều khiển trực quan:**
  - Chỉnh nhanh **Length** (chiều dài) và **Level** (số vòng điều khiển tăng theo cấp số nhân: 1, 2, 4, 8...).
  - **Tip Pulls Body & Base Stiffness:** Chỉ cần kéo/xoay xương đầu mút (`Tip`) là cả thân xúc tu uốn cong tự nhiên theo.
  - **Lock Segments:** Khóa cố định từng đốt hoặc khóa từ gốc (`Lock Selected`, `Lock From Root`, `Unlock All`) để tạo dáng chính xác mà không bị xô lệch phần thân.
- **2 chế độ chiều dài:**
  - **Stretch to Path:** Kéo giãn mượt theo đường cong (hỗ trợ bật/tắt `Stretch` kiểu dây thừng và `Preserve Volume` giữ thể tích).
  - **Grow Along Path:** Tạo hiệu ứng xúc tu mọc/trượt dọc theo đường cong từ `0%` đến `100%`.
- **Tùy biến hình dáng & giữ nguyên vật liệu:**
  - **Smooth Tube:** Tạo ống thuôn mượt (tùy chỉnh số cạnh tròn `Radial Sides`, bán kính gốc/ngọn, độ thuôn `Taper Curve`, bo tròn đầu `Round Ends`).
  - **Custom Segment:** Lặp bất kỳ mesh tự thiết kế nào dọc theo thân xúc tu (hỗ trợ trục `+X / +Y / +Z` và hàn mí `Weld Segment Seams`).
  - **Giữ nguyên Material** khi bạn kéo dài hoặc Sync lại path.
- **Auto Wave (Tự uốn sóng 3D):** Cộng thêm chuyển động uốn lượn tự động (`Amplitude`, `Speed`, `Frequency`, `3D Swirl`) chồng mượt lên pose điều khiển bằng tay.
- **Bake & Xuất FBX:** Tích hợp nút **Bake to Bones** để nướng chuyển động Spline IK, Growth và Auto Wave thành keyframe trên xương deform (`Root` + `DEF_*`), sẵn sàng xuất sang game engine / FBX.

---

## 🛠️ Hướng dẫn cài đặt

**Yêu cầu:** Blender **5.0.0** trở lên.

### Cách 1: Kéo thả nhanh (Khuyên dùng)
1. Tải file **`slime_tool-1.0.0.zip`** từ trang [Releases](https://github.com/Nhat-Dep/slime-tool/releases/latest) *(không giải nén)*.
2. Mở Blender và **kéo thả trực tiếp file `.zip`** vào cửa sổ Blender → bấm **OK** để cài đặt.

### Cách 2: Cài qua Preferences
1. Trong Blender, vào **Edit → Preferences → Get Extensions**.
2. Bấm biểu tượng mũi tên xuống (`⌄`) ở góc trên bên phải → chọn **Install from Disk...**
3. Chọn file **`slime_tool-1.0.0.zip`** → bấm **Install from Disk**.

*(Lưu ý: Nếu bạn đang dùng trực tiếp phần mềm **DaskToon**, addon sẽ tự phát hiện và không xung đột với công cụ xúc tu tích hợp sẵn.)*

---

## 📖 Hướng dẫn sử dụng nhanh

1. Ở **Object Mode**, nhấn `Shift + A` → chọn **Tentacle** *(hoặc `Shift + A` → Armature → Tentacle)*.
2. Chọn xúc tu (Armature, Mesh hoặc Path đều được), mở bảng điều khiển tại:
   **Properties (cột bên phải) → Object Data (biểu tượng xanh lá) → mục `Tentacle`**.
3. **Tạo dáng nhanh:** Bấm **Pose Controls** (vào Pose Mode và chọn sẵn xương đầu mút) → nhấn `G` hoặc `R` để kéo cả thân xúc tu uốn cong theo.
4. **Sửa / Kéo dài đường cong:** Bấm **Edit Path** → chọn điểm cuối rồi nhấn `E` để kéo dài path → bấm **Finish Path and Sync** để cập nhật rig và mesh.
5. **Bật sóng tự động:** Tick vào tiêu đề mục **Auto Wave** rồi nhấn `Space` để xem chuyển động.
6. **Xuất animation:** Mở mục **Export and Bake** → bấm **Bake to Bones** chọn khung hình đầu/cuối trước khi xuất FBX.

---

## ☕ Ủng hộ phát triển tool (Donate tùy tâm)

**Slime Tool** được chia sẻ **miễn phí** và sẽ tiếp tục được cập nhật thêm tính năng mới. Nếu tool giúp bạn tiết kiệm thời gian làm việc, bạn có thể ủng hộ tác giả một ly cà phê (tùy tâm, 0% phí trung gian):

### 🇻🇳 Ủng hộ tại Việt Nam (Chuyển khoản / VietQR)

<!--
HƯỚNG DẪN THÊM ẢNH VIETQR (chỉ mất 30 giây trên web GitHub):
1. Vào thư mục `assets/` trên repo này -> bấm "Add file" -> "Upload files" -> tải ảnh QR tài khoản ngân hàng phụ của bạn lên với tên `vietqr.png` rồi Commit.
2. Mở sửa file `README.md` này, xóa dòng dấu comment `<!--` và `-->` quanh thẻ <img> bên dưới, rồi điền thông tin tài khoản phụ nếu muốn.
-->

<!--
<p align="center">
  <img src="assets/vietqr.png" alt="Mã VietQR ủng hộ tác giả" width="260" />
</p>
-->

| Thông tin | Chi tiết |
| :--- | :--- |
| **Ngân hàng** | *(Đang cập nhật — bạn điền tên ngân hàng vào đây)* |
| **Số tài khoản** | *(Đang cập nhật — nên dùng tài khoản phụ)* |
| **Chủ tài khoản** | *(Đang cập nhật)* |
| **Nội dung CK** | `Ung ho Slime Tool` |

<!-- Nếu sau này bạn bật GitHub Sponsors hoặc PayPal.Me cho khách quốc tế, mở comment bên dưới:
### 🌍 Quốc tế
- **GitHub Sponsors:** https://github.com/sponsors/Nhat-Dep
-->

---

## 📋 Lịch sử cập nhật (Changelog)

### `v1.0.0`
- Ra mắt bản phát hành đầu tiên của **Slime Tool** cho **Blender 5.0+**.
- Hỗ trợ tạo xúc tu rig sẵn (`Add > Tentacle`), mở rộng Path vô hạn, `Tip Pulls Body`, `Base Stiffness`, khóa đốt (`Lock Segments`), chế độ `Stretch` & `Grow Along Path`, `Smooth Tube` / `Custom Segment`, `Auto Wave` 3D, và `Bake to Bones`.
- Tương thích ngược dữ liệu xúc tu và tự động xử lý Keying Set cho file từ **DaskToon**.

---

## 🐛 Báo lỗi & Góp ý tính năng

Nếu gặp lỗi hoặc muốn đề xuất tính năng mới cho bản cập nhật tiếp theo, hãy mở một ticket tại mục **[Issues](https://github.com/Nhat-Dep/slime-tool/issues)** (nhớ ghi kèm phiên bản Blender bạn đang dùng).

## 📄 Bản quyền

Phát hành theo giấy phép **GNU General Public License v2.0 or later (`GPL-2.0-or-later`)** — xem chi tiết tại file [LICENSE](LICENSE).  
Copyright © 2026 **DaskToon Authors**.
