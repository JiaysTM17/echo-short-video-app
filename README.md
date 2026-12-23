<div align="center">
  <img src="assets/logo/echo_official_logo.jpg" alt="Echo Official Logo" width="180" />
  <h1>Echo — Ứng dụng Mạng xã hội Video Ngắn Thế hệ Mới</h1>
  <p>
    <strong>Sạch sẽ • Đẹp mắt • AI Gợi ý Thông minh • Kiểm duyệt Siêu tốc • Kết nối Thời gian thực 100%</strong>
  </p>
  <p>
    <img src="https://img.shields.io/badge/Mobile-Flutter%20(Android%20%26%20iOS)-02569B?style=flat-square&logo=flutter" alt="Flutter" />
    <img src="https://img.shields.io/badge/Database%20%26%20Realtime-Supabase%20PostgreSQL-3ECF8E?style=flat-square&logo=supabase" alt="Supabase" />
    <img src="https://img.shields.io/badge/Storage%20%26%20CDN-Cloudflare%20R2%20%2B%20HLS-F38020?style=flat-square&logo=cloudflare" alt="Cloudflare R2" />
    <img src="https://img.shields.io/badge/AI%20Moderation-Google%20Gemini%20Flash-8E75B2?style=flat-square&logo=googlegemini" alt="Gemini AI" />
    <img src="https://img.shields.io/badge/Voice%20%26%20Video%20Call-WebRTC%20%2F%20LiveKit-00E5FF?style=flat-square" alt="WebRTC" />
  </p>
</div>

---

## 1. Giới thiệu Tổng quan & Định vị Sản phẩm

**Echo** là nền tảng mạng xã hội video ngắn (Short-form Video) vận hành **trực tuyến 100%**, được thiết kế nhằm giải quyết những trải nghiệm gây mệt mỏi trên các nền tảng hiện tại:

- **100% Nội dung Sáng tạo Thuần túy:** Không chèn quảng cáo bán hàng hay giỏ hàng thương mại điện tử làm gián đoạn cảm xúc người xem.
- **Giao diện Tinh gọn & Điện ảnh (Clean / Zen Mode):** Tối ưu hiển thị khung hình dọc 9:16 sắc nét; hỗ trợ ẩn bớt các nút điều khiển khi muốn ngắm trọn vẹn nội dung đẹp.
- **AI Gợi ý Thông minh & Minh bạch:** Kết hợp hành vi thực tế (*tỷ lệ xem hết video, xem lại, lưu trữ*) cùng thanh **Chọn Chủ đề (Mood/Interest Chips)** và nút **Làm mới Feed (Reset Algorithm)** để người dùng luôn làm chủ nội dung mình xem.
- **Bảo vệ Sức khỏe Số & Quyền riêng tư:** Tích hợp **Nhắc nghỉ thông minh (Healthy Scroll / Sleep Reminder)**, chế độ **Xem ngay không cần đăng nhập (Guest Mode)** và bảng kiểm soát quyền riêng tư minh bạch.

---

## 2. Toàn cảnh Các Phân hệ Chức năng

### 2.1. Xác thực, Bảo mật & Trạng thái Hoạt động
- **Đăng nhập một chạm bằng Google (Google Sign-In / OAuth 2.0):** Xác thực `idToken` tại Backend, tự động đồng bộ hồ sơ và hỗ trợ **Account Linking** an toàn nếu trùng Gmail đã xác minh.
- **Đăng ký tài khoản với Ràng buộc Chặt chẽ (Client & Server Validation):**
  - **Họ và tên:** Bắt buộc, 2–50 ký tự.
  - **Số điện thoại:** Đúng định dạng SĐT Việt Nam (`03/05/07/08/09` + 8 chữ số hoặc `+84...`), kiểm tra duy nhất.
  - **Gmail:** Đúng định dạng email hợp lệ, không trùng lặp.
  - **Mật khẩu mạnh:** Tối thiểu 8 ký tự, bắt buộc gồm ít nhất 1 chữ hoa (`A-Z`), 1 chữ thường (`a-z`), 1 chữ số (`0-9`) và 1 ký tự đặc biệt (`@$!%*?&.#_-`), kèm thanh đo độ mạnh theo thời gian thực.
  - **Nhập lại mật khẩu:** Khớp 100% với mật khẩu đã nhập.
- **Xác thực OTP 6 chữ số qua Gmail:** Sử dụng mẫu email HTML chuyên nghiệp ([`templates/email_otp_template.html`](templates/email_otp_template.html)), hiệu lực 5 phút, cooldown gửi lại 60 giây, tối đa 5 lần nhập sai.
- **Trạng thái hoạt động (Online Presence):** Hiển thị chấm tròn xanh / chữ nhỏ *"Đang hoạt động"* cạnh avatar khi vào app, kèm công tắc **Bật/Tắt trong Cài đặt Quyền riêng tư**.

### 2.2. Bảng tin Video (Video Feed) & Trải nghiệm Xem
- **Hai luồng nội dung:** *Dành cho bạn (For You)* và *Đang Follow (Following)*, hỗ trợ Pull-to-Refresh và Infinite Scroll.
- **Điều khiển thông minh:** Tự động phát khi vào khung hình, tự tạm dừng khi ẩn app hoặc có cuộc gọi đến; chạm 1 lần để Pause/Play, Double-tap để thả tim, nhấn giữ để tua nhanh `2x`.
- **Tối ưu bộ nhớ (Sliding Window Preloading):** Chỉ giữ tối đa 3–5 `VideoPlayerController` hoạt động quanh vị trí hiện tại (`i-1`, `i`, `i+1`, `i+2`), tự động `dispose()` các video ở xa (`<= i-2`) để chống tràn RAM trên Android tầm trung.
- **Streaming HLS (`.m3u8`):** Phát tức thì trong 0–1 giây đầu tiên, tự điều chỉnh chất lượng theo tốc độ mạng.

### 2.3. Tương tác, Chia sẻ & Tải Video về Máy
- **Thả tim (Like):** Cập nhật giao diện lạc quan (Optimistic UI) và đồng bộ trạng thái ngay lập tức.
- **Bình luận (Comment Bottom Sheet):** Giới hạn 500 ký tự, hỗ trợ Reply 1 cấp, phân quyền xóa; **qua AI Text Guard (< 200ms)** và hiển thị **Real-time** cho mọi người đang xem video.
- **Bảng Chia sẻ (Share Bottom Sheet):**
  - **Chia sẻ qua cuộc trò chuyện trên App:** Hoạt động đầy đủ — chọn bạn bè (có hiển thị chấm xanh Online) và gửi trực tiếp **Thẻ Video Card** vào phòng chat.
  - **Chia sẻ sang nền tảng ngoài:** Hiển thị các biểu tượng Facebook, Messenger, Zalo, Instagram, Telegram, Sao chép liên kết... (hiển thị thông báo *"Chức năng đang được hoàn thiện"* khi bấm vào nền tảng thứ ba).
- **Lưu trữ & Tải về máy:** Lưu vào **Bộ sưu tập theo thư mục (Bookmark Collections)**, xem lại **Lịch sử đã xem (Watch History)**, và **Tải file `.mp4` về Thư viện máy** (nếu tác giả bật `allow_download = true`).

### 2.4. Quay, Chỉnh sửa & Đăng tải Video
- **Công cụ quay tiện lợi:** Camera trước/sau, Flash, hẹn giờ 3s/10s, quay đa đoạn, khung lưới bố cục (Grid 3x3) và định hướng tích hợp **Máy nhắc chữ (Teleprompter)**, bộ lọc màu, phụ đề AI.
- **Ràng buộc & Nén chuẩn hóa:** Nhận `.mp4`/`.mov`, thời lượng 3–180 giây, dung lượng gốc tối đa 200MB; tự động **nén về chuẩn 720p** phía client và tải thẳng lên Cloudflare R2 qua **Presigned URL**.

### 2.5. Trò chuyện Riêng tư, Gọi Thoại & Video Call (Tách biệt với Bình luận)
- **Hộp thư đến (Inbox) & Phòng chat 1-1 Real-time:** Hiển thị chấm xanh Online, số tin chưa đọc, Cursor Pagination tải lịch sử mượt mà, trạng thái *Đang nhập (Typing)* / *Đã xem (Seen)*, chuỗi tương tác bạn thân (**Streak 🔥**) và chia sẻ Video Card.
- **Kiểm soát quyền riêng tư tin nhắn:** Chọn nhận từ *Mọi người / Chỉ bạn bè / Tắt*, tách **Tin nhắn chờ**, hỗ trợ **Chặn (Block)** và **Báo cáo (Report)**.
- **Gọi thoại & Gọi video 1-1 (WebRTC / LiveKit):** Đổ chuông ngay cả khi app ở nền, hỗ trợ Mute, Loa ngoài, Đổi Camera, **Picture-in-Picture (PiP)**, tự động tạm dừng `VideoPlayer` trên Feed để nhường Audio Focus và lưu **Lịch sử cuộc gọi** ngay trong luồng chat.

### 2.6. Phát trực tiếp & Tương tác Trực tiếp (Livestream 1-to-Many)
- **Phát sóng độ trễ thấp (< 1 giây qua LiveKit WebRTC):** Hỗ trợ phát trực tiếp, gửi Push Notification cho Follower, theo dõi số người xem đồng thời.
- **Tương tác trực tiếp:** Live Chat Real-time qua **AI Text Guard (< 200ms)**, thả tim bay đồng bộ, ghim câu hỏi hay lên đầu, và mời người xem lên chia đôi màn hình (**Co-host**).
- **AI Kiểm duyệt định kỳ trong phiên Live:** Tự động lấy mẫu khung hình và âm thanh mỗi 15–30 giây để phát hiện và ngắt luồng vi phạm ngay lập tức.

### 2.7. Hệ thống AI Kiểm duyệt Đa tầng Siêu tốc (Pre-publish Gatekeeping)
- **Tầng 1 — Instant Rule Guard (< 10ms):** Chặn từ khóa cấm, link lừa đảo và giới hạn tần suất spam tại API Gateway.
- **Tầng 2 — Fast Text AI (< 200ms):** Dùng **Gemini Flash-Lite** kiểm duyệt đồng bộ Comment, Tin nhắn Chat và Caption. Đạt -> Lưu DB & Broadcast Real-time ngay lập tức; Vi phạm -> Từ chối và nêu rõ lý do.
- **Tầng 3 — Parallel Video & Audio AI (1–3 giây):** FFmpeg trích xuất 6–8 **Key-frames** đại diện + âm thanh gửi song song tới **Gemini Flash**. Người dùng không bị khóa màn hình chờ; ngay khi đạt chuẩn, video tự động lên Feed theo thời gian thực. Cho phép **Khiếu nại (Appeal)** minh bạch nếu có nhầm lẫn.

---

## 3. Kiến trúc Hệ thống & Công nghệ

```mermaid
flowchart TD
    App["Mobile App (Flutter - Android & iOS)"]
    
    subgraph Backend["Backend Services & AI Gate"]
        API["API Server (Node.js / NestJS / Edge Functions)"]
        AI["AI Moderation Gate (<200ms Text / 1-3s Video)"]
        RT["Realtime / WebSocket (Feed, Comment, Chat, Presence)"]
        WebRTC["LiveKit / WebRTC STUN-TURN (Voice & Video Call)"]
        DB[("Supabase PostgreSQL + RLS")]
    end

    subgraph MediaPipeline["Media Pipeline & CDN"]
        Storage[("Cloudflare R2 (Zero Egress)")]
        Worker["FFmpeg (H.264 HLS + Key-frame Extractor)"]
        CDN["Bunny Stream / CDN (.m3u8 & Thumbnails)"]
    end

    App -- "1. Auth / Feed / Comment / Chat" --> API
    API -- "2. Kiểm duyệt AI" --> AI
    AI -- "Đạt: Lưu & Broadcast" --> DB
    AI -- "Đẩy tức thì" --> RT
    RT <-- "3. Hiển thị Real-time" --> App
    App <--> WebRTC
    App -- "4. Presigned Upload" --> Storage
    Storage -- "5. Key-frames & HLS H.264" --> Worker
    Worker -- "6. Quét AI Vision + Audio" --> AI
    Worker -- "7. Phát hành CDN" --> CDN
    App -- "8. Stream Video (Preload)" --> CDN
```

### Sơ đồ Cơ sở dữ liệu (Database Schema — ERD)

```mermaid
erDiagram
    USERS ||--o{ OTP_VERIFICATIONS : "verifies"
    USERS ||--o{ VIDEOS : "uploads"
    USERS ||--o{ COMMENTS : "writes"
    USERS ||--o{ LIKES : "gives"
    USERS ||--o{ BOOKMARKS : "saves"
    USERS ||--o{ NOTIFICATIONS : "receives"
    USERS ||--o{ FOLLOWS : "follows / followed_by"
    USERS ||--o{ CONVERSATION_PARTICIPANTS : "joins"
    USERS ||--o{ MESSAGES : "sends"
    CONVERSATIONS ||--o{ CONVERSATION_PARTICIPANTS : "has"
    CONVERSATIONS ||--o{ MESSAGES : "contains"
    CONVERSATIONS ||--o{ CALL_LOGS : "records"
    USERS ||--o{ CALL_LOGS : "initiates / receives"
    USERS ||--o{ LIVESTREAMS : "hosts"
    LIVESTREAMS ||--o{ LIVE_COMMENTS : "has"
    USERS ||--o{ LIVE_COMMENTS : "writes"
    VIDEOS ||--o{ COMMENTS : "has"
    VIDEOS ||--o{ LIKES : "receives"
    VIDEOS ||--o{ BOOKMARKS : "saved_in"
    VIDEOS ||--o{ MESSAGES : "shared_in_chat"
    VIDEOS ||--o{ VIDEO_HASHTAGS : "tagged_with"
    HASHTAGS ||--o{ VIDEO_HASHTAGS : "contains"

    USERS {
        uuid id PK
        string username UK
        string email UK
        string phone UK
        string password_hash
        string auth_provider
        string display_name
        string avatar_url
        boolean is_verified
        boolean show_active_status
        timestamp last_active_at
        int followers_count
        int following_count
    }

    OTP_VERIFICATIONS {
        uuid id PK
        uuid user_id FK
        string email
        string otp_hash
        string purpose
        int attempts
        timestamp expires_at
    }

    VIDEOS {
        uuid id PK
        uuid user_id FK
        string video_url
        string thumbnail_url
        string caption
        string moderation_status
        string moderation_reason
        boolean allow_download
        int duration_sec
        int views_count
        int likes_count
        int comments_count
        int shares_count
    }

    COMMENTS {
        uuid id PK
        uuid video_id FK
        uuid user_id FK
        uuid parent_id FK
        string content
    }

    CONVERSATIONS {
        uuid id PK
        uuid last_message_id FK
        timestamp updated_at
    }

    MESSAGES {
        uuid id PK
        uuid conversation_id FK
        uuid sender_id FK
        uuid shared_video_id FK
        string content
        string message_type
    }

    CALL_LOGS {
        uuid id PK
        uuid conversation_id FK
        uuid caller_id FK
        uuid callee_id FK
        string call_type
        string status
        int duration_sec
    }

    LIVESTREAMS {
        uuid id PK
        uuid host_id FK
        string title
        string room_name UK
        string status
        int viewer_count
        int likes_count
    }

    LIVE_COMMENTS {
        uuid id PK
        uuid livestream_id FK
        uuid user_id FK
        string content
        boolean is_pinned
    }
```

### Bộ Công nghệ & Phần mềm Sử dụng
- **Mobile Frontend:** Flutter (Dart), `flutter_riverpod`, `go_router`, `google_sign_in`, `supabase_flutter`, `flutter_secure_storage`, `video_player` / `media_kit`, `camera`, `video_compress`, `dio`, `gal`, `livekit_client`, `flutter_callkit_incoming`, `firebase_messaging`, `connectivity_plus`, `wakelock_plus`, `permission_handler`.
- **Backend & Database:** Supabase (**PostgreSQL** + Realtime + Presence + **Row-Level Security**) + API Server **Node.js (NestJS/Express)** (`@supabase/supabase-js`, `zod`, `bcrypt`, `jsonwebtoken`, `google-auth-library`, `nodemailer`, `handlebars`, `@google/genai`, `@aws-sdk/client-s3`, `fluent-ffmpeg`, `livekit-server-sdk`, `firebase-admin`).
- **Media & AI:** **Cloudflare R2** (miễn phí băng thông tải ra) + **Bunny Stream / FFmpeg** (chuẩn hóa `H.264 yuv420p` 720p HLS) + **Google Gemini API** (`Flash-Lite` & `Flash`).
- **Công cụ Phát triển & Kiểm thử:** Figma, VS Code, Android SDK (`36.0.0`) + JDK 17/21, Git/GitHub, Postman, Supabase Studio, **`scrcpy`**, Flutter DevTools.

---

## 4. Bộ Nhận diện & Design System Tokens

Toàn bộ giao diện Echo đồng bộ theo bảng màu từ logo chính thức:

| Token | Mã Hex | Vai trò |
| :--- | :--- | :--- |
| `bgPrimary` | `#04040C` | Nền chính toàn app (OLED Dark Mode) |
| `bgSurface` | `#111322` | Nền thẻ Card, Bottom Sheet, ô nhập liệu |
| `brandCyan` | `#00E5FF` | Điểm nhấn công nghệ, trạng thái phát & xác thực |
| `brandViolet` | `#7C3AED` | Chuyển sắc trung tâm cho nút chính & viền Avatar |
| `brandMagenta` | `#EC4899` | Nút Thả tim, nút Quay (`+`), Call-to-Action |
| `statusOnline` | `#22C55E` | Chấm tròn xanh trạng thái *"Đang hoạt động"* |

---

## 5. Quy trình Chạy Thử PC → Điện thoại Thật

1. Bật **USB Debugging** trên điện thoại Android và kiểm tra kết nối bằng `adb devices`.
2. Chiếu màn hình điện thoại lên máy tính với độ trễ thấp: `scrcpy --stay-awake`.
3. Chuyển tiếp cổng Backend từ điện thoại về máy tính: `adb reverse tcp:3000 tcp:3000`.
4. Chạy app kèm biến môi trường: `flutter run --dart-define-from-file=env.dev.json` (sử dụng **Hot Reload** `Ctrl+S` để xem thay đổi UI trong `< 1 giây`).
5. Đóng gói bản cài đặt tối ưu dung lượng (~20–25MB): `flutter build apk --release --split-per-abi --dart-define-from-file=env.prod.json`.

---

## 6. Cấu trúc Tài liệu & Tài nguyên trong Repository

- [`docs/PRODUCT_ANALYSIS.md`](docs/PRODUCT_ANALYSIS.md) — Bản phân tích toàn diện đề tài Echo (kèm đầy đủ sơ đồ Kiến trúc, ERD, Tâm lý người dùng, Chiến lược khác biệt hóa & Lộ trình).
- [`docs/TECHNICAL_SPEC.md`](docs/TECHNICAL_SPEC.md) — Đặc tả kỹ thuật chi tiết: Quy trình PC-to-Phone, Sequence Diagrams, PostgreSQL DDL (23 bảng + Index + 3 Triggers + RLS), 27+ API Endpoints, 5 Kênh Realtime & Bảo mật `.env`.
- [`docs/Phan_Tich_De_Tai_Echo_CapNhat.docx`](docs/Phan_Tich_De_Tai_Echo_CapNhat.docx) — Báo cáo phân tích toàn diện đề tài Echo bản mới nhất (đã bổ sung Livestream 1-to-Many, 5 nhóm tâm lý người dùng & kiểm toán Full-Stack, chuẩn Word Times New Roman).
- [`docs/Phan_Tich_De_Tai_Echo.docx`](docs/Phan_Tich_De_Tai_Echo.docx) — Báo cáo phân tích đề tài Echo (bản gốc).
- [`docs/Phan_Tich_Ten_Va_Logo_Echo.docx`](docs/Phan_Tich_Ten_Va_Logo_Echo.docx) — Báo cáo phân tích đặt tên thương hiệu Echo và giải phẫu bộ nhận diện Logo chính thức.
- [`templates/email_otp_template.html`](templates/email_otp_template.html) — Mẫu Email HTML xác thực OTP gửi về Gmail (đồng bộ nhận diện Echo).
- [`assets/logo/echo_official_logo.jpg`](assets/logo/echo_official_logo.jpg) & [`assets/logo/echo_app_icon.png`](assets/logo/echo_app_icon.png) — Logo chính thức và App Icon 1024×1024 chuẩn PNG.
- [`assets/logo/ute_logo.png`](assets/logo/ute_logo.png) — Logo Trường ĐH Công nghệ Kỹ thuật TP.HCM (phục vụ trang bìa báo cáo).
