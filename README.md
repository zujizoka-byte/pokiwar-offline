<div align="center">

# ⚡ Pokiwar Offline

[![Download](https://img.shields.io/badge/📥%20Tải%20Full%20Source-Tại%20đây-22c55e?style=for-the-badge)](#-tải-full-source-client--server--godot)
[![Windows](https://img.shields.io/badge/Windows-10%20%2F%2011-0078D6?style=for-the-badge&logo=windows&logoColor=white)](#-hướng-dẫn-cài-đặt--chạy-cho-người-mới)
[![Node.js](https://img.shields.io/badge/Node.js-20%2B%20LTS-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)](https://nodejs.org/)
[![Godot](https://img.shields.io/badge/Godot-4.7.2%20·%20120%20FPS-478CBF?style=for-the-badge&logo=godotengine&logoColor=white)](https://godotengine.org/download/archive/4.7.2-stable/)

**Bản chơi Pokiwar / Pokiverse Offline 100% trên Windows · 120 FPS · Bot Siêu AI · 150 Boss (2 Vũ Trụ) · Trang Admin**

</div>

---

## 📥 Tải Full Source (Client + Server + Godot)

> **Tải 1 lần, giải nén là chơi offline hoàn toàn không cần mạng!**

| Gói cần tải | Bao gồm | Link tải |
| :--- | :--- | :--- |
| **📦 Full Source Pokiwar Offline** | Client game + Server offline + file chạy 1-Click | 🔗 [Link: 1 ](https://gofile.io/d/9kKLvf8C)  --- [Link 2](https://drive.google.com/file/d/1eQDLzhqRHCSLjhdO5QwPH_A02PCL9qGD/view?usp=sharing)  |
| 📦 Bản đóng gói đầy đủ kèm server và trang quản trị | chỉ cần tải về rồi chơi | 🔗 **[Link 1](https://www.mediafire.com/file/gocho8psiiiy6di/PokiwarOffline_Release.rar/file)**  --- [Link 2 - giới hạn 24h - 100 luọt tải ](https://wormhole.app/LKDyor#pvQ5Y31PaGUNXQggpth82g) |
| **🎮 Godot Engine 4.7.2 (Win64)** *(Dùng để chạy game)* | Bản chuẩn Windows 64-bit (`Godot_v4.7.2-stable_win64.exe`) | 🔗 **[Tải trực tiếp (.zip)](https://github.com/godotengine/godot/releases/download/4.7.2-stable/Godot_v4.7.2-stable_win64.exe.zip)** · [Trang chính thức](https://godotengine.org/download/archive/4.7.2-stable/) |
| **⚙️ Node.js 20+ (Bản LTS)** *(Bắt buộc cài 1 lần)* | Môi trường chạy Server local trên Windows | 🔗 **[Tải Node.js LTS chính thức](https://nodejs.org/)** |

---

## 🚀 Hướng dẫn cài đặt & chạy (cho người mới)

### Bước 1 — Cài đặt Node.js *(chỉ làm 1 lần duy nhất)*
1. Tải **Node.js (bản LTS)** tại https://nodejs.org/ rồi mở file cài đặt, bấm **Next** liên tục cho tới **Finish**.
2. Kiểm tra đã cài thành công: nhấn phím **Windows**, gõ `cmd`, mở **Command Prompt**, gõ:
   ```cmd
   node -v
   ```
   Thấy hiện số phiên bản từ `v20.x.x` trở lên (ví dụ `v22.14.0`) là xong.

### Bước 2 — Giải nén thư mục game
1. Giải nén file **Full Source** vào một thư mục bất kỳ (ví dụ `D:\PokiwarOffline\`).
2. Kiểm tra bên trong thư mục có đủ các mục sau:
   - `Choi_Pokiverse_Offline.bat` *(File nhấn đúp để chơi game)*
   - `Mo_Trang_Admin.bat` *(File nhấn đúp để mở Trang Admin)*
   - `Pokiverse_Project\` *(Client game)*
   - `Pokiverse_Server\` *(Máy chủ offline)*
   - File (hoặc thư mục giải nén) `Godot_v4.7.2-stable_win64.exe` — nếu chưa có sẵn trong gói tải về, tải bản **[Godot 4.7.2 Win64 (.zip)](https://github.com/godotengine/godot/releases/download/4.7.2-stable/Godot_v4.7.2-stable_win64.exe.zip)** ở bảng trên rồi giải nén thẳng vào thư mục game *(file chạy 1-Click sẽ tự động tìm thấy trên mọi ổ đĩa)*
3. *(Chỉ làm bước này nếu bên trong `Pokiverse_Server\` chưa có sẵn thư mục `node_modules`)*:
   Mở `cmd` bên trong thư mục `Pokiverse_Server` và chạy:
   ```cmd
   npm install
   ```

### Bước 3 — Khởi chạy game 1-Click
1. Nhấn đúp file **`Choi_Pokiverse_Offline.bat`**.
2. Chờ 2–4 giây:
   - Cửa sổ đen nhỏ **Pokiverse Offline Server** sẽ tự bật thu nhỏ ở thanh taskbar *(**KHÔNG TẮT** cửa sổ này khi đang chơi)*.
   - Game **Pokiverse** tự động mở lên ở chế độ mượt **120 FPS**.
3. Đăng nhập tài khoản mặc định *(tích **Ghi nhớ đăng nhập** để lần sau vào thẳng)*:

| Mục | Thông tin mặc định |
| :--- | :--- |
| **Email** | `player@local.dev` |
| **Mật khẩu** | `12345678` |
| **Mã xác nhận khi tự đăng ký tài khoản mới** | `000000` |
| **Mở Trang Quản Trị Admin** | Nhấn đúp **`Mo_Trang_Admin.bat`** hoặc mở trình duyệt tới `http://127.0.0.1:8080/admin` |

4. Khi chơi xong: tắt cửa sổ game, rồi đóng cửa sổ **Pokiverse Offline Server** (mọi tiến trình đã tự động lưu vào `Pokiverse_Server/data/state.json`).

---

## ✨ Tính năng nổi bật

| Tính năng | Chi tiết |
| :--- | :--- |
| 🗺️ **2 Vũ Trụ · 150 Boss v5** | Mở trọn **Vũ Trụ Sơ Khai** (7 đảo · 50 Boss) và **Lục Biến Tinh** (8 đảo × 2 màn · 100 Boss), hiển thị chuẩn không lệch tag, tự lên cấp & đồng bộ EXP chuẩn client. |
| 🤖 **Bot Siêu AI (Mặc định)** | Chơi mượt **Đấu Trường PvP**, **Phòng Thách Đấu** và **Đánh Boss Co-op** (mời bạn `Chiến Thần AI` & `Hiệp Sĩ AI` có sẵn). Nhìn trước 2 nước (**Minimax 2-ply**) chặn combo, tự **Hợp Thể (`fuse`)**, kho **26 Pet Galaxy / Mega / Thường** đúng hệ sân đấu, tung **Thẻ Chưởng Khắc Hệ Lv 10**, dùng bình chiến thuật và mang **Thẻ Từ Chối Tử Thần**. |
| 🔥 **Độ khó Boss 100% – 500%** | Tùy chỉnh ngay trên Trang Admin từ **Thường (100%)** đến **Cực hạn (500%)**: HP tối đa ×5, sát thương cân bằng ×2.6, mana ×1.6, nhân đôi thưởng Vàng/EXP. |
| 🐾 **350+ Pet & 84 món Avatar** | Đầy đủ Pet Galaxy, Mega, Huyền Thoại, Shin, Thường; 84 món Avatar / 16 bộ (mặc bộ, cường hóa 6★, tẩy luyện, truyền thừa, phân rã) cộng đủ kháng hệ vào trận. |
| 🏆 **Đầy đủ Chế độ & Sự kiện** | **Tháp Hỗn Mang** (30 tầng · 116 thẻ buff), **Thám Hiểm Vũ Trụ & Đột Phá** (Lv 20), **Boss Vũ Trụ** (mở 24/7), **Rương Vinh Quang**, **Vòng Quay Huyền Thoại & Hợp Thể Sao**, **Vòng Quay MảnhPoki**, **Nhiệm vụ ngày**, **Điểm danh**, **Quà Năng Lượng**, **Hộp Thư**, **Mở Rương** (cả Rương tự chọn), **Giftcode**, **BXH**. |

---

## 🛠️ Trang Quản Trị Admin (`http://127.0.0.1:8080/admin`)

- **👤 Hồ sơ & EXP:** Chỉnh tên, mật khẩu, Cấp (`1–999`), EXP, VIP, Vàng, Sao, Năng lượng, Xung Phá, điểm Đấu Trường, Mở/Reset 150 Boss, tạo thêm tài khoản (Full Unlock hoặc Cày từ đầu Lv 1).
- **🎁 Túi đồ & Rương:** Tặng nhanh gói Rương quà, Đá Ngũ Hành, Đá Đột Phá, Vé Quay hoặc cộng/xóa vật phẩm bất kỳ.
- **🐾 Pet & Avatar:** Mở khóa toàn bộ Pet, Max Lv 14 & 6★, mở toàn bộ 84 món Avatar & Max 6★.
- **✉️ Gửi Thư Quà:** Gửi Vàng / Sao / Năng lượng / Rương / Pet vào Hộp Thư.
- **🛒 Shop & Tỉ lệ rơi:** Nhân Vàng (`1x–10x`), nhân EXP (`1x–10x`), số lượng & bậc Đá rơi sau trận thắng (`Bậc 1–8`), giảm giá toàn Shop (`0%–90%`), sửa giá hoặc thêm gói mới vào Shop.
- **🏆 Chế độ & Nhật ký:** Chỉnh tầng & lượt **Tháp Hỗn Mang**, chỉnh/reset kỷ lục **Boss Vũ Trụ**, xem và xóa sạch **Nhật ký hoạt động**.
- **⚔️ Độ khó Boss & Bot AI:** Chỉnh Độ khó Boss (`100%–500%`), chọn 4 mức Bot AI (*Dễ / Thường / Khó / Siêu AI*), bật/tắt Bot Hợp Thể, chọn kho Pet Bot, và bấm **💾 Backup Save** để sao lưu.

---

## 🎁 Giftcode Offline

| Mã Giftcode | Quà nhận ngay |
| :--- | :--- |
| `GOLD1M` | `+1.000.000` Vàng · `+10.000` Sao |
| `MAXENERGY` | `+9.999` Năng lượng |
| `STONES` | `+99` toàn bộ Đá Ngũ Hành (Bậc 1–8) · `+50` Bùa May Mắn & Bảo Vệ |
| `TICKETS` | `+50` Vé Quay Huyền Thoại · `+20` lượt quay & `+5.000` điểm Poki |
| `ALLPETS` | Mở khóa toàn bộ Pet, mảnh, linh hồn & bộ Thẻ Chưởng Ngũ Hành |
| `STARTER` | `+50.000` Vàng · `+200` Năng lượng · `+3` Rương Khởi Đầu |

---

## 📊 Chi tiết Độ khó Boss & Bot AI

<details>
<summary><b>🔥 Hệ số Độ khó Boss (100% – 500%)</b></summary>

| Độ khó | Cấp độ | HP Boss | Sát thương (ATK) | Mana Boss | Thưởng Vàng & EXP |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `100%` | Thường | `×1.00` | `×1.00` | `×1.00` | `×1.00` |
| `150%` | Khó | `×1.50` | `×1.20` | `×1.08` | `×1.13` |
| `200%` | Rất khó | `×2.00` | `×1.40` | `×1.15` | `×1.25` |
| `300%` | Ác mộng | `×3.00` | `×1.80` | `×1.30` | `×1.50` |
| `400%` | Địa ngục | `×4.00` | `×2.20` | `×1.45` | `×1.75` |
| `500%` | Cực hạn | `×5.00` | `×2.60` | `×1.60` | `×2.00` |

</details>

<details>
<summary><b>🤖 4 Mức trí tuệ Bot AI</b></summary>

| Mức độ | Chỉ số | Hành vi chiến đấu |
| :--- | :--- | :--- |
| **Dễ (`easy`)** | `75%` | Xếp ngọc cơ bản, không dùng bình/thẻ/hợp thể |
| **Thường (`normal`)** | `95%` | Chấm điểm chiến thuật 1 nước, 2 bình/trận, Hợp Thể, Chưởng Lv 4 |
| **Khó (`hard`)** | `110%` | **Minimax nhìn trước 2 nước**, 4 bình/trận, Hợp Thể, Chưởng Khắc Hệ Lv 7, Từ Chối Tử Thần |
| **Siêu AI (`master`)** ⭐ | `120%` | **Minimax 2 nước + chặn bảng gắt**, 6 bình/trận, Hợp Thể, combo Bình → Chưởng Khắc Hệ **Lv 10**, Từ Chối Tử Thần |

</details>

---

## ❓ Xử lý nhanh các lỗi thường gặp

| Vấn đề | Cách khắc phục |
| :--- | :--- |
| **Mở game báo lỗi mạng / không đăng nhập được** | Kiểm tra cửa sổ nhỏ **Pokiverse Offline Server** còn chạy không; nếu đã tắt thì nhấn đúp lại `Choi_Pokiverse_Offline.bat`. |
| **Báo không tìm thấy Godot** | Tải **[Godot 4.7.2 Win64 (.zip)](https://github.com/godotengine/godot/releases/download/4.7.2-stable/Godot_v4.7.2-stable_win64.exe.zip)** rồi giải nén file `Godot_v4.7.2-stable_win64.exe` vào cùng thư mục chứa game. |
| **Báo lỗi thiếu module / `tsx is not recognized`** | Mở `cmd` trong `Pokiverse_Server`, chạy `npm install` rồi mở lại game. |
| **Đổi Độ khó Boss / giảm giá Shop chưa thấy cập nhật** | Đóng game mở lại (hoặc Đăng xuất → Đăng nhập lại) để client tải số liệu mới. |
| **Sao lưu & khôi phục Save** | Bấm **💾 Backup Save** trên Trang Admin hoặc sao chép file `Pokiverse_Server/data/state.json`. |
| **Một số nút màu xám (Hội quán, Chiến Binh, Ải Viễn Chinh...)** | Các mục này chưa được làm màn hình trong bản game gốc (`.pck`); toàn bộ 22 tính năng có màu đều chơi đầy đủ. |
