# SteveQuiz — Hướng Dẫn Kiến Trúc & Ngữ Cảnh Dự Án (Dành cho AI Agent & Developer)

File này lưu trữ toàn bộ cấu trúc, tính năng, quy ước và lịch sử các thay đổi đã thực hiện để khi mở dự án trên **máy tính khác hoặc tài khoản khác**, bạn (hoặc AI Agent) có thể nắm bắt ngay ngữ cảnh mà không cần giải thích lại từ đầu.

---

## 1. Tổng Quan Dự Án & Triển Khai

- **Tên trò chơi:** `SteveQuiz` (trước đây là `ToonQuiz` / `HRDDQuiz`).
- **Mục đích:** Web đố vui hình ảnh tự động với 2 chế độ:
  1. **Chơi Đơn (Single / Presenter Mode):** Trình chiếu tự động đếm ngược, khóa đáp án, hiện ảnh giải thích và tự chuyển câu.
  2. **Tạo Phòng Kahoot (Multiplayer Real-time):** Tạo mã PIN 6 số + mã QR nội bộ; nhiều người chơi quét QR hoặc mở `/play` để thi đấu song song qua WebSocket, tính điểm theo tốc độ + chuỗi đúng liên tiếp, bảng xếp hạng từng câu và bục vinh danh Top 3.
- **GitHub Repository:** `https://github.com/linhdepzai182-create/toonquiz-kahoot.git` (nhánh `main`)
- **Production URL (Render Free):** `https://toonquiz-kahoot.onrender.com`
- **Render Dashboard:** `https://dashboard.render.com/web/srv-dc3r0ubl550s73fb4ad0`

---

## 2. Cấu Trúc Thư Mục & Vai Trò Từng File

| File | Vai trò |
| :--- | :--- |
| `server.js` | Node.js HTTP + WebSocket (`ws`) + QR (`qrcode`) server. Phục vụ static files, REST API (`/api/server-info`, `/api/qr`, `/api/quiz-data`), và engine phòng chơi Kahoot real-time. |
| `HrddQuiz.html` | Giao diện chính (Trang chủ, Chơi Đơn, Trình soạn câu hỏi & Quản lý Bộ đề, Cài đặt, Màn hình Host Kahoot + QR + Bảng xếp hạng). |
| `play.html` | Giao diện dành cho Người chơi khách (mobile & desktop): nhập PIN/tên, chọn avatar, trả lời A/B/C/D, xem hình mẫu, xem hình giải thích, nhạc nền & hiệu ứng âm thanh, tự động kết nối lại khi rớt mạng. |
| `bode2.json` | File JSON chứa bộ đề cố định 10 câu hỏi (tên bộ đề: **"Nhìn vậy mà không phải vậy"**). |
| `Steve.MP3` | File nhạc nền phát lặp lại trên cả Host (`HrddQuiz.html`) và Người chơi (`play.html`). **Lưu ý chữ hoa `.MP3`** để tương thích server Linux của Render. |
| `package.json` | Khai báo dependencies (`ws`, `qrcode`), `"engines": { "node": ">=18.0.0" }`, script `npm start`. |
| `render.yaml` | Render Blueprint cấu hình deploy (`runtime: node`, `plan: free`, `npm install`, `npm start`). |
| `.gitignore` | Bỏ qua `node_modules/`, `.DS_Store`, `*.log`, `quiz-data.json`. |

---

## 3. Chi Tiết Kỹ Thuật & Quy Ước Quan Trọng

### A. Giao diện & Font chữ
- Sử dụng Google Fonts gốc: **`Nunito`** (nội dung) + **`Baloo 2`** (`HrddQuiz.html`) / **`Fredoka`** (`play.html`) cho tiêu đề.
- Cỡ chữ gốc đặt ở `15px` (mobile) / `15.5px` (desktop), màu chữ chính `#1E293B`, chữ phụ `#475569`.
- **Lưu ý:** Đã từng thử các font ngoài (`DFVN TAN TWINKLE`, `DFVN Basteleur`) nhưng người dùng đã chốt **giữ nguyên font gốc** để dễ đọc và không rối mắt.

### B. Nhạc nền & Hiệu ứng âm thanh
- Cả `HrddQuiz.html` và `play.html` đều dùng thẻ `<audio id="bg-music" src="Steve.MP3" loop preload="auto">` (âm lượng `0.35`) và Web Audio API (`playSound`: `click`, `tick`, `correct`, `wrong`, `timeout`, `next`).
- Tự động mở khóa audio khi người dùng tương tác (chạm/click/gõ phím lần đầu hoặc bấm **VÀO PHÒNG NGAY**). Có 2 nút bật/tắt riêng trên thanh điều hướng: **Nhạc nền** và **Âm thanh**.

### C. Quản lý Bộ Đề (Multi-Deck) & Đồng bộ Dữ liệu
- Hệ thống hỗ trợ nhiều **Bộ đề** (`decks`), lưu trong `localStorage` (`toonquiz_decks_v1`, `toonquiz_active_deck_v1`, `toonquiz_questions_v1`, `toonquiz_settings_v1`) và đồng bộ lên server qua `GET/POST /api/quiz-data` (lưu tạm vào `quiz-data.json`, giới hạn body `25MB`).
- **Bộ đề cố định:** Khi tải `HrddQuiz.html`, ngoài `Bộ đề mẫu` (3 câu mặc định), trang luôn tự kiểm tra `/bode2.json` để đảm bảo bộ đề `"Nhìn vậy mà không phải vậy"` (`id: 'deck-bode2'`, 10 câu) luôn tồn tại kể cả khi Render Free reset ổ đĩa tạm.
- **Lưu ý Render Free:** Ổ đĩa của Render gói Free là tạm thời (ephemeral); file `quiz-data.json` do người dùng upload sẽ giữ khi server đang chạy nhưng bị xóa nếu server ngủ/restart. Dùng **Xuất JSON** để sao lưu hoặc đưa bộ đề vào repo như `bode2.json` để giữ vĩnh viễn.

### D. Luật Chơi Kahoot & Kết Nối WebSocket (`server.js` & `play.html`)
- **Tính điểm:** Trả lời đúng được `500` điểm cơ bản + tối đa `500` điểm tốc độ + thưởng chuỗi đúng liên tiếp (`min(streak - 1, 5) * 100`).
- **Tôn trọng `earlyPickMode`:**
  - Nếu `settings.earlyPickMode === 'wait'` (*"Khóa lựa chọn, đợi đồng hồ về 0s mới hiện giải thích"*), server **KHÔNG** tự động mở đáp án sớm khi tất cả người chơi đã chọn xong, mà chờ đồng hồ chạy hết về `0s` (Host vẫn có thể bấm **Mở đáp án ngay**).
  - Nếu `earlyPickMode === 'instant'`, khi tất cả người chơi đang kết nối đã trả lời xong, server tự mở đáp án sau `450ms`.
- **Đồng bộ thời gian khi Lưu Cài Đặt (`saveSettings`):** Khi bấm **Lưu Cài Đặt** trong `HrddQuiz.html`, toàn bộ câu hỏi trong các bộ đề được đặt `customTime = null` để áp dụng đồng nhất thời gian trả lời vừa cài (tránh lỗi câu hỏi cũ bị kẹt `customTime: 10` từ JSON).
- **Tự chuyển câu:** Khi hết `explanationTime` giây ở màn hình giải thích, `server.js` tự động chuyển sang câu tiếp theo (hoặc sang Bảng vàng tổng kết nếu là câu cuối).
- **Hiển thị đầy đủ trên máy người chơi (`play.html`):**
  - Giao diện 2 cột giống màn hình chơi chính (cột trái: `sampleImg` + câu hỏi; cột phải: 4 nút đáp án nền trắng chữ đậm).
  - Màn hình kết quả hiển thị `explainImg`, đáp án đúng, điểm số và thứ hạng.
  - Chọn avatar nhân vật sáng viền & nền xanh lá nhạt (`bg-emerald-200`, `ring-4 ring-emerald-300`).
- **Ổn định kết nối:**
  - `server.js` ping/pong heartbeat mỗi `25000ms` để tránh proxy Render ngắt kết nối nhàn rỗi.
  - `play.html` tự động kết nối lại WebSocket (`connectPlayerSocket`) sau `1.2s` khi rớt mạng và tự kiểm tra kết nối lại khi người chơi mở lại màn hình (`visibilitychange`).

---

## 4. Hướng Dẫn Chạy & Deploy Khi Đổi Máy / Tài Khoản

1. **Chạy trên máy mới (Local & LAN Wi-Fi):**
   ```bash
   git clone https://github.com/linhdepzai182-create/toonquiz-kahoot.git
   cd toonquiz-kahoot
   npm install
   npm start
   ```
   - Host mở: `http://localhost:3000`
   - Người chơi cùng Wi-Fi quét mã QR hoặc mở: `http://<LAN-IP>:3000/play`

2. **Đưa thay đổi mới lên Render:**
   ```bash
   git add .
   git commit -m "Mô tả thay đổi"
   git push
   ```
   - Sau đó vào `https://dashboard.render.com/web/srv-dc3r0ubl550s73fb4ad0` -> bấm **Manual Deploy** -> **Deploy latest commit** (nếu Auto-Deploy chưa tự chạy).

