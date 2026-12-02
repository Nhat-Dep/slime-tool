# Slime Tool — Addon Xúc Tu Rig Sẵn cho Blender

[![Blender](https://img.shields.io/badge/Blender-5.0%2B-orange?logo=blender&logoColor=white)](https://www.blender.org/)
[![Release](https://img.shields.io/github/v/release/Nhat-Dep/slime-tool?label=Phi%C3%AAn%20b%E1%BA%A3n&color=blue)](https://github.com/Nhat-Dep/slime-tool/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/Nhat-Dep/slime-tool/total?label=L%C6%B0%E1%BB%A3t%20t%E1%BA%A3i&color=brightgreen)](https://github.com/Nhat-Dep/slime-tool/releases)
[![License: GPL v2+](https://img.shields.io/badge/License-GPL%20v2%2B-green.svg)](LICENSE)

**Slime Tool** là bộ công cụ slime cho **Blender 5.0+**, khởi đầu với công cụ tạo **xúc tu rig sẵn (Pre-rigged Tentacles)** có vòng điều khiển bám theo thân, mở rộng chiều dài vô hạn, kéo giãn, mọc dọc theo đường cong, tự động uốn sóng 3D và hỗ trợ bake xương xuất FBX.

*Phát triển từ công cụ xúc tu tích hợp của **DaskToon** và tương thích ngược dữ liệu (`Armature.dasktoon_tentacle`) giữa file DaskToon và file Blender.*

---

## Tải về

**[Tải bản mới nhất tại trang Releases (`slime_tool-1.0.0.zip`)](https://github.com/Nhat-Dep/slime-tool/releases/latest)**

> **Nhận thông báo khi có bản cập nhật:** Bấm **Watch → Custom → Releases** ở góc trên bên phải trang GitHub này.

---

## Video Demo

- **[Slime Tool — Demo 1 (`slime_tool_demo_1.mp4`)](https://github.com/Nhat-Dep/slime-tool/releases/download/v1.0.0/slime_tool_demo_1.mp4)**
- **[Slime Tool — Demo 2 (`slime_tool_demo_2.mp4`)](https://github.com/Nhat-Dep/slime-tool/releases/download/v1.0.0/slime_tool_demo_2.mp4)**

*(Xem đầy đủ các tệp tải về tại trang [Releases v1.0.0](https://github.com/Nhat-Dep/slime-tool/releases/tag/v1.0.0).)*

---

## Hướng dẫn cài đặt

**Yêu cầu:** Blender **5.0.0** trở lên.

### Cách 1: Kéo thả nhanh (Khuyên dùng)
1. Tải file **`slime_tool-1.0.0.zip`** từ trang [Releases](https://github.com/Nhat-Dep/slime-tool/releases/latest) *(không giải nén)*.
2. Mở Blender và **kéo thả trực tiếp file `.zip`** vào cửa sổ Blender → bấm **OK** để cài đặt.

### Cách 2: Cài qua Preferences
1. Trong Blender, vào **Edit → Preferences → Get Extensions**.
2. Bấm biểu tượng mũi tên xuống (`⌄`) ở góc trên bên phải → chọn **Install from Disk...**
3. Chọn file **`slime_tool-1.0.0.zip`** → bấm **Install from Disk**.

*(Lưu ý: Nếu dùng trực tiếp phần mềm **DaskToon**, addon sẽ tự phát hiện và không xung đột với công cụ xúc tu tích hợp sẵn.)*

---

## Cách sử dụng

Xem video là biết =]]

---

## Ủng hộ phát triển tool (Donate tùy tâm)

**Slime Tool** được chia sẻ miễn phí và tiếp tục được cập nhật thêm tính năng mới. Nếu tool giúp bạn tiết kiệm thời gian làm việc, bạn có thể ủng hộ tác giả tùy tâm (0% phí trung gian):

<p align="center">
  <img src="assets/vietqr.png" alt="Mã MoMo / VietQR ủng hộ Slime Tool - HUYNH NHAT NAM" width="380" />
</p>

<p align="center">
  <sub>Quét trực tiếp bằng app <b>MoMo</b> hoặc bất kỳ app ngân hàng nào (VietQR / Napas 247) · Nội dung CK gợi ý: <code>Ung ho Slime Tool</code></sub>
</p>

---

## Lịch sử cập nhật (Changelog)

### `v1.0.0`
- Ra mắt bản phát hành đầu tiên của **Slime Tool** cho **Blender 5.0+**.
- Hỗ trợ tạo xúc tu rig sẵn (`Add > Tentacle`), mở rộng Path vô hạn, `Tip Pulls Body`, `Base Stiffness`, khóa đốt (`Lock Segments`), chế độ `Stretch` & `Grow Along Path`, `Smooth Tube` / `Custom Segment`, `Auto Wave` 3D, và `Bake to Bones`.
- Tương thích ngược dữ liệu xúc tu và tự động xử lý Keying Set cho file từ **DaskToon**.

---

## Báo lỗi & Góp ý

Nếu gặp lỗi hoặc muốn đề xuất tính năng mới, hãy mở ticket tại mục **[Issues](https://github.com/Nhat-Dep/slime-tool/issues)** (kèm phiên bản Blender đang dùng).

## Bản quyền

Phát hành theo giấy phép **GNU General Public License v2.0 or later (`GPL-2.0-or-later`)** — xem chi tiết tại file [LICENSE](LICENSE).  
Copyright © 2026 **DaskToon Authors**.
