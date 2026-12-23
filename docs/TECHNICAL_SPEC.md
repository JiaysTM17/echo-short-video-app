# Đặc tả Kỹ thuật & Kiến trúc Triển khai Chi tiết — Ứng dụng Video Ngắn **Echo**

Tài liệu này cụ thể hóa bản phân tích sản phẩm **Echo** thành **hướng dẫn kỹ thuật chuẩn sản xuất (Production-ready)** để lập trình viên có thể bắt tay vào code ngay mà không gặp lỗi kiến trúc, không xung đột dữ liệu và dễ dàng kiểm thử trực tiếp trên điện thoại thật.

---

## 1. Quy trình Code trên Máy tính & Hiển thị Trực tiếp trên Điện thoại

Nhiều người mới làm mobile hay lúng túng ở khâu: *"Code trên VS Code / Android Studio xong thì làm sao thấy app chạy trên điện thoại và gọi được API trên máy tính?"*. Dưới đây là quy trình chuẩn:

### A. Công cụ Kết nối & Xem Giao diện Tức thì
1. **Chạy trên Điện thoại Android Thật + `scrcpy` (Khuyên dùng nhất):**
   - Bật **Developer Options (Tùy chọn nhà phát triển)** & **USB Debugging** (hoặc **Wireless Debugging** qua Wi-Fi) trên điện thoại Android.
   - Cắm cáp USB (hoặc chạy `adb pair` / `adb connect`), sau đó chạy lệnh `flutter run` trong VS Code.
   - Dùng phần mềm miễn phí **`scrcpy`** để chiếu toàn bộ màn hình điện thoại thật lên màn hình máy tính với độ trễ gần như bằng 0 (60fps) — bạn có thể dùng chuột và bàn phím máy tính điều khiển trực tiếp app trên điện thoại, vừa test được **Camera, Micro, Video Call, RAM thật** mà không cần cầm điện thoại liên tục.
2. **Sửa code thấy ngay không cần build lại (Hot Reload & Hot Restart):**
   - Khi sửa màu sắc, bố cục widget, text: Nhấn `Ctrl + S` (hoặc phím `r` trong terminal) -> **Hot Reload** cập nhật giao diện trên điện thoại trong **< 1 giây** mà vẫn giữ nguyên màn hình và dữ liệu đang test.
   - Khi sửa logic khởi tạo/Provider/Router: Nhấn phím `R` -> **Hot Restart** khởi động lại app trong ~2 giây.
3. **Soi lỗi Giao diện, RAM & Mạng (Flutter DevTools):**
   - **Widget Inspector:** Bấm chọn từng nút/chữ trên màn hình điện thoại để xem cây Widget, khoảng cách padding/margin, phát hiện lỗi tràn chữ (`RenderFlex overflow`).
   - **Memory Profiler:** Theo dõi biểu đồ RAM khi lướt 50 video liên tục để chắc chắn `VideoPlayerController` cũ đã được `dispose()` sạch sẽ.
   - **Network Profiler:** Kiểm tra thời gian phản hồi của API (đảm bảo AI Text Guard < 300ms).

### B. Cách Điện thoại Thật Kết nối tới Backend đang Code trên Máy tính
> [!WARNING]
> **Lỗi kinh điển hay gặp:** Khi chạy Backend Node.js ở `http://localhost:3000` trên máy tính, nếu trong code Flutter bạn ghi `localhost:3000` thì **điện thoại thật sẽ báo lỗi không kết nối được** (vì `localhost` trên điện thoại trỏ về chính chiếc điện thoại đó!).

**3 cách khắc phục chuẩn:**
1. **Qua cáp USB (Nhanh & ổn định nhất):** Chạy lệnh `adb reverse tcp:3000 tcp:3000` trên máy tính. Lúc này điện thoại gọi `http://localhost:3000` sẽ được chuyển thẳng vào cổng `3000` trên máy tính.
2. **Qua cùng mạng Wi-Fi (IP LAN):** Dùng địa chỉ IP nội bộ của máy tính (ví dụ `http://192.168.1.15:3000`).
3. **Khi test qua 4G (Bắt buộc khi test Video Call giữa 4G và Wi-Fi):** Dùng **Cloudflare Tunnel (`cloudflared tunnel --url http://localhost:3000`)** hoặc **Ngrok** để tạo một đường dẫn `https://...` tạm thời trỏ về máy tính của bạn.

### C. Bản đồ Màn hình & Luồng Điều hướng UI (App Navigation Map)

Khi chạy app trên điện thoại, toàn bộ giao diện được tổ chức theo 5 tab chính ở thanh điều hướng dưới (Bottom Navigation Bar) và các màn hình phụ trợ:

```mermaid
flowchart LR
    Splash["Splash / Kiểm tra Token"] --> Feed["Tab 1: Video Feed (For You / Following / Mood Chips)"]
    Feed -- "Chưa đăng nhập mà bấm Like/Chat/Đăng" --> Auth["Login (Google / Email) -> Register -> OTP Gmail"]
    Feed --> Search["Tab 2: Tìm kiếm & Khám phá (Video / User / Hashtag)"]
    Feed --> Create["Tab 3 (+): Camera / Chọn Video -> Editor -> AI Check (1-3s)"]
    Feed --> Inbox["Tab 4: Hộp thư (Chấm xanh Online) & Thông báo"]
    Inbox --> Chat["Phòng Chat 1-1 (Text / Video Card / Streak)"]
    Chat --> Call["Màn hình Voice / Video Call (PiP)"]
    Feed --> Profile["Tab 5: Trang cá nhân (Video / Bookmark / Watch History / Settings)"]
    Profile --> Privacy["Cài đặt Quyền riêng tư (Tắt chấm xanh, Nhắc nghỉ, Xóa TK)"]
```

---

## 2. Đặc tả Nghiệp vụ & Luồng Xử lý Kỹ thuật (Core Flows)

### A. Quy chuẩn Validation & Mã lỗi API (Auth & User Input)

Mọi dữ liệu đầu vào phải được kiểm tra **cả ở Flutter (phản hồi UI tức thì) lẫn Backend (chống gọi API lậu)**:

| Trường dữ liệu | Quy tắc Ràng buộc (Validation Rule) | Regex / Điều kiện Backend | Mã lỗi HTTP |
| :--- | :--- | :--- | :--- |
| **Họ và tên** | Bắt buộc, 2–50 ký tự, không chỉ là khoảng trắng | `^[\p{L}\s]{2,50}$` (hỗ trợ tiếng Việt có dấu) | `400 Bad Request` |
| **Số điện thoại** | SĐT Việt Nam hợp lệ, duy nhất | `^(0[35789]\|(\+84)[35789])[0-9]{8}$` | `400` / `409 Conflict` |
| **Gmail / Email** | Email hợp lệ, duy nhất (lowercase trước khi lưu) | RFC 5322 Email Regex | `400` / `409 Conflict` |
| **Mật khẩu mạnh** | >= 8 ký tự, đủ Hoa + Thường + Số + Ký tự đặc biệt | `^(?=.*[a-z])(?=.*[A-Z])(?=.*\d)(?=.*[@$!%*?&.#_-])[A-Za-z\d@$!%*?&.#_-]{8,}$` | `400 Bad Request` |
| **Nhập lại MK** | Khớp 100% với `password` | `confirmPassword === password` | `400 Bad Request` |
| **OTP Gmail** | Đúng 6 chữ số, còn hạn 5 phút, sai tối đa 5 lần | So sánh `bcrypt.compare(otp, otp_hash)` | `400` / `429 Too Many` |
| **Bình luận / Chat** | Không rỗng sau `trim()`, tối đa 500 (comment) / 1000 (chat) | Độ dài `1..500` hoặc `1..1000`, qua AI Guard | `400` / `422 Unprocessable` |

### B. Luồng Đăng Video -> AI Kiểm duyệt Siêu tốc (1–3s) -> Phát hành Real-time

```mermaid
sequenceDiagram
    actor User as Người đăng (Flutter)
    participant API as Backend API (Node.js)
    participant R2 as Cloudflare R2 / Storage
    participant Worker as FFmpeg + AI Vision/Audio
    participant DB as PostgreSQL (Supabase)
    actor Friends as Người xem khác (App)

    User->>User: Nén video về 720p (video_compress)
    User->>API: POST /videos/presign (metadata + caption)
    API->>API: Tầng 1 & 2: AI duyệt Caption (<200ms)
    alt Caption vi phạm
        API-->>User: 422 Rejected (Nêu rõ lý do)
    else Caption sạch
        API->>DB: Tạo record VIDEOS (status = 'pending')
        API-->>User: Trả về Presigned Upload URL + video_id
        User->>R2: PUT file video trực tiếp lên R2 (có thanh %)
        User->>API: POST /videos/{id}/confirm-upload
        API-->>User: 202 Accepted ("Đang kiểm duyệt nhanh 1-3s...")
        Note over User: Người dùng tiếp tục lướt app bình thường
        API->>Worker: Trigger xử lý bất đồng bộ
        Worker->>Worker: FFmpeg trích 6-8 Key-frames (512px) + Audio
        Worker->>Worker: Gửi song song tới Gemini Flash (1-3s)
        alt Video đạt chuẩn
            Worker->>DB: Update status = 'approved', tạo link HLS
            DB-->>Friends: Realtime Event (feed:published) -> Hiện ngay!
            DB-->>User: Push Notification ("Video đã được phát hành")
        else Video vi phạm
            Worker->>DB: Update status = 'rejected', lưu moderation_reason
            Worker->>R2: Xóa file vi phạm khỏi Storage
            DB-->>User: Push Notification ("Video bị từ chối: [Lý do]")
        end
    end
```

### C. Luồng Bình luận & Nhắn tin Real-time qua AI Text Guard (< 200ms)

```mermaid
sequenceDiagram
    actor Sender as Người gửi
    participant API as Backend API
    participant AI as AI Text Guard (Gemini Flash-Lite)
    participant DB as PostgreSQL + Realtime
    actor Receiver as Người nhận / Người đang xem

    Sender->>API: POST /comments (hoặc POST /messages)
    API->>API: Tầng 1: Regex & Blacklist (<10ms)
    API->>AI: Tầng 2: Phân tích ngữ nghĩa độc hại (<200ms)
    alt Vi phạm
        AI-->>API: Unsafe (Hate/NSFW/Scam/Spam)
        API-->>Sender: 422 Unprocessable Entity + Lý do cụ thể
    else An toàn
        AI-->>API: Safe
        API->>DB: INSERT vào COMMENTS hoặc MESSAGES
        DB-->>Receiver: Realtime WebSocket Push (<50ms)
        Note over Receiver: Hiển thị ngay lập tức không cần tải lại!
        API-->>Sender: 201 Created
    end
```

### D. Máy trạng thái Sliding Window cho Video Feed (Chống tràn RAM)

Giả sử người dùng đang xem video tại vị trí `currentIndex = i`:
- **`i - 2` (và nhỏ hơn):** Gọi `controller.dispose()`, xóa khỏi bộ nhớ Map.
- **`i - 1`:** Giữ `controller` ở trạng thái `pause()`, sẵn sàng phát ngay nếu người dùng vuốt ngược lên.
- **`i` (Đang hiển thị):** Gọi `controller.play()`, `setLooping(true)`. Nếu app chuyển sang nền (`AppLifecycleState.paused`) hoặc có cuộc gọi đến -> tự động `pause()`.
- **`i + 1` và `i + 2`:** Khởi tạo `initialize()` ngầm và gọi `pause()` để tải sẵn đoạn buffer đầu tiên (khi người dùng vuốt xuống sẽ phát tức thì trong 0ms).
- **`i + 3` (và lớn hơn):** Chưa khởi tạo, chỉ hiển thị ảnh Thumbnail chờ.

---

## 3. Thiết kế Cơ sở dữ liệu PostgreSQL Chuẩn Sản xuất (SQL DDL & RLS)

Dưới đây là các bảng cốt lõi kèm **Index tối ưu hiệu năng**, **Trigger đếm tự động** và **Row-Level Security (RLS)** để triển khai trực tiếp trên Supabase/PostgreSQL:

```sql
-- 1. Bảng Người dùng
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    username VARCHAR(30) UNIQUE NOT NULL,
    email VARCHAR(255) UNIQUE NOT NULL,
    phone VARCHAR(15) UNIQUE,
    password_hash TEXT, -- NULL nếu đăng nhập bằng Google
    auth_provider VARCHAR(20) NOT NULL DEFAULT 'email' CHECK (auth_provider IN ('email', 'google')),
    display_name VARCHAR(50) NOT NULL,
    avatar_url TEXT,
    bio VARCHAR(150) DEFAULT '',
    is_verified BOOLEAN NOT NULL DEFAULT FALSE,
    is_seed_account BOOLEAN NOT NULL DEFAULT FALSE, -- Đánh dấu tài khoản mẫu giai đoạn khởi tạo
    show_active_status BOOLEAN NOT NULL DEFAULT TRUE, -- Bật/tắt chấm xanh Online
    last_active_at TIMESTAMPTZ DEFAULT NOW(),
    followers_count INT NOT NULL DEFAULT 0 CHECK (followers_count >= 0),
    following_count INT NOT NULL DEFAULT 0 CHECK (following_count >= 0),
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- 2. Bảng OTP Xác thực Gmail
CREATE TABLE otp_verifications (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES users(id) ON DELETE CASCADE,
    email VARCHAR(255) NOT NULL,
    otp_hash TEXT NOT NULL,
    purpose VARCHAR(30) NOT NULL CHECK (purpose IN ('register', 'reset_password')),
    attempts INT NOT NULL DEFAULT 0,
    expires_at TIMESTAMPTZ NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
CREATE INDEX idx_otp_email_purpose ON otp_verifications(email, purpose, created_at DESC);

-- 3. Bảng Video
CREATE TABLE videos (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    video_url TEXT NOT NULL,       -- Link HLS (.m3u8) hoặc MP4
    download_url TEXT,             -- Link MP4 dùng khi allow_download = true
    thumbnail_url TEXT NOT NULL,
    caption VARCHAR(300) DEFAULT '',
    privacy VARCHAR(20) NOT NULL DEFAULT 'public' CHECK (privacy IN ('public', 'friends', 'private')),
    moderation_status VARCHAR(20) NOT NULL DEFAULT 'pending' CHECK (moderation_status IN ('pending', 'approved', 'rejected')),
    moderation_reason TEXT,
    is_seed_data BOOLEAN NOT NULL DEFAULT FALSE,      -- Đánh dấu video mẫu khởi tạo (Cold-start)
    source_platform VARCHAR(50),                     -- VD: 'Pexels', 'Pixabay', 'TikTok (Demo)'
    source_author VARCHAR(100),                      -- Tên tác giả gốc bắt buộc ghi nguồn
    source_url TEXT,                                 -- Link video gốc
    allow_comments BOOLEAN NOT NULL DEFAULT TRUE,
    allow_download BOOLEAN NOT NULL DEFAULT TRUE,
    duration_sec INT NOT NULL CHECK (duration_sec BETWEEN 3 AND 180),
    views_count INT NOT NULL DEFAULT 0,
    likes_count INT NOT NULL DEFAULT 0,
    comments_count INT NOT NULL DEFAULT 0,
    shares_count INT NOT NULL DEFAULT 0,
    moderated_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
-- Index bắt buộc để load Feed nhanh dù có hàng trăm nghìn video
CREATE INDEX idx_videos_feed ON videos(moderation_status, privacy, created_at DESC);
CREATE INDEX idx_videos_user ON videos(user_id, created_at DESC);

-- 4. Bảng Bình luận (Tách biệt hoàn toàn với Chat)
CREATE TABLE comments (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    video_id UUID NOT NULL REFERENCES videos(id) ON DELETE CASCADE,
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    parent_id UUID REFERENCES comments(id) ON DELETE CASCADE,
    content VARCHAR(500) NOT NULL,
    likes_count INT NOT NULL DEFAULT 0,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
CREATE INDEX idx_comments_video ON comments(video_id, created_at DESC);

-- 5. Bảng Cuộc trò chuyện, Tin nhắn & Lịch sử Cuộc gọi
CREATE TABLE conversations (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    last_message_preview TEXT,
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE conversation_participants (
    conversation_id UUID NOT NULL REFERENCES conversations(id) ON DELETE CASCADE,
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    last_read_at TIMESTAMPTZ DEFAULT NOW(),
    is_pinned BOOLEAN NOT NULL DEFAULT FALSE,
    PRIMARY KEY (conversation_id, user_id)
);

CREATE TABLE messages (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    conversation_id UUID NOT NULL REFERENCES conversations(id) ON DELETE CASCADE,
    sender_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    message_type VARCHAR(20) NOT NULL DEFAULT 'text' CHECK (message_type IN ('text', 'video_share', 'call_log')),
    shared_video_id UUID REFERENCES videos(id) ON DELETE SET NULL,
    content VARCHAR(1000),
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
-- Index hỗ trợ Cursor Pagination khi cuộn xem tin nhắn cũ
CREATE INDEX idx_messages_cursor ON messages(conversation_id, created_at DESC);

CREATE TABLE call_logs (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    conversation_id UUID NOT NULL REFERENCES conversations(id) ON DELETE CASCADE,
    caller_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    callee_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    call_type VARCHAR(10) NOT NULL CHECK (call_type IN ('voice', 'video')),
    status VARCHAR(20) NOT NULL CHECK (status IN ('ringing', 'answered', 'missed', 'rejected', 'ended')),
    duration_sec INT DEFAULT 0,
    started_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    ended_at TIMESTAMPTZ
);

-- 6. Bảng Tương tác, Lưu trữ, Follow, Hashtag & Lịch sử xem
CREATE TABLE likes (
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    video_id UUID NOT NULL REFERENCES videos(id) ON DELETE CASCADE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    PRIMARY KEY (user_id, video_id)
);

CREATE TABLE bookmark_collections (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    name VARCHAR(50) NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE bookmarks (
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    video_id UUID NOT NULL REFERENCES videos(id) ON DELETE CASCADE,
    collection_id UUID REFERENCES bookmark_collections(id) ON DELETE SET NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    PRIMARY KEY (user_id, video_id)
);

CREATE TABLE follows (
    follower_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    following_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    PRIMARY KEY (follower_id, following_id),
    CHECK (follower_id <> following_id)
);

CREATE TABLE hashtags (
    id SERIAL PRIMARY KEY,
    name VARCHAR(50) UNIQUE NOT NULL
);

CREATE TABLE video_hashtags (
    video_id UUID NOT NULL REFERENCES videos(id) ON DELETE CASCADE,
    hashtag_id INT NOT NULL REFERENCES hashtags(id) ON DELETE CASCADE,
    PRIMARY KEY (video_id, hashtag_id)
);

CREATE TABLE watch_history (
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    video_id UUID NOT NULL REFERENCES videos(id) ON DELETE CASCADE,
    watch_duration_sec INT NOT NULL DEFAULT 0,
    completed BOOLEAN NOT NULL DEFAULT FALSE,
    watched_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    PRIMARY KEY (user_id, video_id)
);
CREATE INDEX idx_watch_history_recent ON watch_history(user_id, watched_at DESC);

-- 7. Bảng Thông báo, Chặn & Báo cáo / Khiếu nại AI
CREATE TABLE notifications (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    actor_id UUID REFERENCES users(id) ON DELETE SET NULL,
    type VARCHAR(30) NOT NULL CHECK (type IN ('like', 'comment', 'follow', 'ai_approved', 'ai_rejected', 'system')),
    target_id UUID,
    message TEXT,
    is_read BOOLEAN NOT NULL DEFAULT FALSE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
CREATE INDEX idx_notifications_user ON notifications(user_id, is_read, created_at DESC);

CREATE TABLE blocks (
    blocker_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    blocked_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    PRIMARY KEY (blocker_id, blocked_id),
    CHECK (blocker_id <> blocked_id)
);

CREATE TABLE reports (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    reporter_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    target_type VARCHAR(20) NOT NULL CHECK (target_type IN ('video', 'comment', 'user', 'ai_appeal')),
    target_id UUID NOT NULL,
    reason VARCHAR(100) NOT NULL,
    details TEXT,
    status VARCHAR(20) NOT NULL DEFAULT 'open' CHECK (status IN ('open', 'reviewed', 'resolved')),
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- 8. Bảng Phát trực tiếp (Livestream 1-to-Many) & Bình luận Live
CREATE TABLE livestreams (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    host_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    title VARCHAR(150) NOT NULL,
    room_name VARCHAR(100) UNIQUE NOT NULL,
    status VARCHAR(30) NOT NULL DEFAULT 'live' CHECK (status IN ('live', 'ended', 'terminated_by_ai')),
    viewer_count INT NOT NULL DEFAULT 0 CHECK (viewer_count >= 0),
    peak_viewers INT NOT NULL DEFAULT 0,
    likes_count INT NOT NULL DEFAULT 0,
    started_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    ended_at TIMESTAMPTZ
);
CREATE INDEX idx_livestreams_active ON livestreams(status, started_at DESC);

CREATE TABLE live_comments (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    livestream_id UUID NOT NULL REFERENCES livestreams(id) ON DELETE CASCADE,
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    content VARCHAR(300) NOT NULL,
    is_pinned BOOLEAN NOT NULL DEFAULT FALSE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
CREATE INDEX idx_live_comments_stream ON live_comments(livestream_id, created_at DESC);

-- 9. Trigger Cập nhật Bộ đếm Tự động (Tránh sai số khi nhiều người bấm cùng lúc)
CREATE OR REPLACE FUNCTION update_video_likes_count() RETURNS TRIGGER AS $$
BEGIN
    IF TG_OP = 'INSERT' THEN
        UPDATE videos SET likes_count = likes_count + 1 WHERE id = NEW.video_id;
    ELSIF TG_OP = 'DELETE' THEN
        UPDATE videos SET likes_count = GREATEST(likes_count - 1, 0) WHERE id = OLD.video_id;
    END IF;
    RETURN NULL;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_video_likes_count
AFTER INSERT OR DELETE ON likes
FOR EACH ROW EXECUTE FUNCTION update_video_likes_count();
```

### Bảo mật Phân quyền bằng Row-Level Security (RLS)
```sql
ALTER TABLE videos ENABLE ROW LEVEL SECURITY;
CREATE POLICY "Public approved videos are viewable" ON videos
    FOR SELECT USING (
        (moderation_status = 'approved' AND privacy = 'public')
        OR auth.uid() = user_id
    );

ALTER TABLE messages ENABLE ROW LEVEL SECURITY;
CREATE POLICY "Only participants can read messages" ON messages
    FOR SELECT USING (
        EXISTS (
            SELECT 1 FROM conversation_participants cp
            WHERE cp.conversation_id = messages.conversation_id
              AND cp.user_id = auth.uid()
        )
    );
```

---

## 4. Đặc tả API Endpoints & Kênh Realtime

### A. REST API Cốt lõi (Backend Node.js / Edge Functions)

| Nhóm | Method & Endpoint | Chức năng chính |
| :--- | :--- | :--- |
| **Auth** | `POST /api/v1/auth/register` | Validate Tên/SĐT/Gmail/MK mạnh, tạo user `is_verified=false`, gửi OTP Gmail |
| **Auth** | `POST /api/v1/auth/verify-otp` | Xác thực OTP 6 số, kích hoạt tài khoản, trả về JWT |
| **Auth** | `POST /api/v1/auth/google` | Xác thực Google `idToken`, tự động Account Linking nếu trùng Gmail đã verified |
| **Auth** | `POST /api/v1/auth/forgot-password` | Gửi OTP đặt lại mật khẩu về Gmail |
| **Feed** | `GET /api/v1/feed?tab=for_you&cursor=...&mood=...` | Lấy danh sách video đã duyệt (hỗ trợ Guest Mode & Interest Chips) |
| **Video** | `POST /api/v1/videos/presign` | AI duyệt Caption (<200ms) & cấp Presigned URL upload lên Cloudflare R2 |
| **Video** | `POST /api/v1/videos/:id/confirm` | Kích hoạt Worker trích xuất Key-frames + AI Vision/Audio (1–3s) |
| **Video** | `POST /api/v1/videos/:id/like` | Toggle Thả tim (Trigger tự cập nhật `likes_count` atomic) |
| **Video** | `POST /api/v1/videos/:id/bookmark` | Lưu/Bỏ lưu video vào bộ sưu tập cá nhân |
| **Video** | `GET /api/v1/videos/:id/download` | Lấy link tải `.mp4` về máy (chỉ trả về nếu `allow_download = true`) |
| **Video** | `POST /api/v1/videos/:id/appeal` | Gửi khiếu nại kết quả từ chối của AI kiểm duyệt |
| **Comment** | `POST /api/v1/videos/:id/comments` | Qua AI Text Guard (<200ms) -> Lưu DB -> Broadcast Realtime |
| **Search** | `GET /api/v1/search?q=...&type=all` | Tìm kiếm theo tab `all | video | user | hashtag` |
| **Chat** | `POST /api/v1/conversations/:id/messages` | Qua AI Text Guard (<200ms) -> Lưu DB -> Broadcast Realtime |
| **Call** | `POST /api/v1/calls/token` | Cấp LiveKit/Zego Token sau khi kiểm tra không bị Block & đúng quyền riêng tư |
| **Live** | `POST /api/v1/lives/start` | AI duyệt tiêu đề (<200ms), tạo phòng LiveKit, gửi Push Notification cho Follower |
| **Live** | `POST /api/v1/lives/:id/token` | Cấp Token xem Live (hoặc quyền `canPublish` khi chủ phòng mời Co-host) |
| **Live** | `POST /api/v1/lives/:id/comments` | Qua AI Text Guard (<200ms) -> Lưu DB -> Broadcast lên màn hình phòng Live |
| **Live** | `POST /api/v1/lives/:id/end` | Kết thúc phiên Live, lưu thống kê `peak_viewers` và thời lượng |
| **User** | `POST /api/v1/users/:id/follow` | Theo dõi / Bỏ theo dõi người dùng |
| **User** | `POST /api/v1/users/:id/block` | Chặn / Bỏ chặn người dùng (ẩn video + khóa chat/call) |
| **User** | `GET /api/v1/users/me/history` | Lấy hoặc xóa lịch sử video đã xem (`watch_history`) |
| **User** | `PATCH /api/v1/users/privacy` | Bật/tắt `show_active_status` (chấm xanh Online), ai được nhắn tin/gọi điện |
| **User** | `DELETE /api/v1/users/me` | Xóa tài khoản vĩnh viễn (bắt buộc để duyệt App Store / Google Play) |
| **Notify** | `GET /api/v1/notifications` | Lấy danh sách thông báo & đánh dấu đã đọc |
| **Safety** | `POST /api/v1/reports` | Gửi báo cáo vi phạm (Video, Comment, User) |

### B. Kênh Realtime (Supabase Realtime / WebSocket)
- `presence:online`: Theo dõi danh sách `user_id` đang mở app (chỉ phát nếu `show_active_status = true`).
- `feed:published`: Đẩy thông báo ngay khi video mới chuyển từ `pending` -> `approved`.
- `video:{video_id}:comments`: Cập nhật bình luận mới ngay lập tức trên Bottom Sheet.
- `chat:{conversation_id}`: Nhận tin nhắn mới, trạng thái `typing`, `seen` và tín hiệu cuộc gọi đến.
- `live:{livestream_id}`: Nhận bình luận Live, thả tim bay, ghim câu hỏi, số người đang xem và tín hiệu mời Co-host.

---

## 5. Quản lý Cấu hình & Bảo mật Biến Môi trường (`.env`)

> [!CAUTION]
> **Nguyên tắc sống còn:** Tuyệt đối **không bao giờ** đặt `GEMINI_API_KEY`, `SUPABASE_SERVICE_ROLE_KEY`, `GMAIL_APP_PASSWORD`, `R2_SECRET_ACCESS_KEY` hay `LIVEKIT_API_SECRET` bên trong code Flutter (vì file `.apk` có thể bị dịch ngược để lấy key!). Toàn bộ các key này chỉ được phép nằm ở **Backend Server**.

- **Phía Mobile App (Flutter):** Chỉ chứa các cấu hình công khai (`API_BASE_URL`, `SUPABASE_URL`, `SUPABASE_ANON_KEY`, `GOOGLE_WEB_CLIENT_ID`) và tách file theo môi trường:
  - Chạy phát triển trên máy: `flutter run --dart-define-from-file=env.dev.json`
  - Build bản chính thức: `flutter build apk --release --dart-define-from-file=env.prod.json`
- **Phía Backend Server (`.env`):**
  - `DATABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY`, `JWT_SECRET`
  - `GEMINI_API_KEY` (AI kiểm duyệt)
  - `SMTP_HOST`, `SMTP_USER`, `SMTP_PASS` (gửi email từ `templates/email_otp_template.html`)
  - `R2_BUCKET`, `R2_ACCESS_KEY`, `R2_SECRET_KEY`
  - `LIVEKIT_API_KEY`, `LIVEKIT_API_SECRET`

---

## 6. Bộ Nhận diện & Design System Tokens (Đồng bộ từ Logo Chính thức Echo)

Để toàn bộ giao diện app, Splash Screen, nút bấm và Email OTP đồng bộ 100% với logo chính thức (`assets/logo/echo_official_logo.jpg` & `assets/logo/echo_app_icon.png`), sử dụng cố định bộ **Color Tokens** sau trong `lib/core/constants/app_colors.dart`:

| Token | Mã Hex | Vai trò trong App Echo |
| :--- | :--- | :--- |
| `bgPrimary` | `#04040C` | Nền chính toàn app (Video Feed, Splash Screen, Dark Mode chuẩn OLED) |
| `bgSurface` | `#111322` | Nền thẻ Card, Bottom Sheet (Comment, Share), ô nhập liệu |
| `brandCyan` | `#00E5FF` | Điểm nhấn phụ, trạng thái đang phát, biểu tượng xác thực |
| `brandViolet` | `#7C3AED` | Màu chuyển sắc trung tâm cho nút chính & viền Avatar |
| `brandMagenta` | `#EC4899` | Màu nhấn nút Thả tim, nút Quay (`+`), CTA chính |
| `statusOnline` | `#22C55E` | Chấm tròn xanh *"Đang hoạt động"* bên cạnh Avatar |
| `textPrimary` | `#FFFFFF` | Chữ tiêu đề, tên người dùng, caption |
| `textSecondary` | `#94A3B8` | Chữ phụ, thời gian, bộ đếm phụ |

---

## 7. Hướng dẫn Setup & Chạy Thử từ Số 0 (PC -> Điện thoại Thật)

Để đảm bảo bất kỳ thành viên nào cũng chạy được app lên điện thoại thật trong 10 phút đầu tiên:

1. **Kiểm tra môi trường trên máy tính:**
   ```powershell
   flutter doctor -v
   # Đảm bảo [✓] Flutter, [✓] Android toolchain, [✓] VS Code / Android Studio
   ```
2. **Bật kết nối trên Điện thoại Android thật:**
   - Vào *Cài đặt > Giới thiệu điện thoại* -> chạm 7 lần vào *Số bản dựng (Build number)* để mở *Tùy chọn nhà phát triển*.
   - Bật **Gỡ lỗi USB (USB Debugging)** -> cắm cáp vào máy tính -> bấm *Cho phép* trên điện thoại.
   - Kiểm tra nhận máy: `adb devices` (phải hiện trạng thái `device`, không phải `unauthorized`).
3. **Chiếu màn hình điện thoại lên máy tính (để vừa code vừa nhìn & điều khiển):**
   ```powershell
   scrcpy --stay-awake --turn-screen-off
   ```
4. **Nối điện thoại với Backend đang chạy trên máy tính:**
   ```powershell
   # Chuyển cổng 3000 từ điện thoại về localhost:3000 trên máy tính
   adb reverse tcp:3000 tcp:3000
   ```
5. **Chạy App & Xem thay đổi tức thì:**
   ```powershell
   flutter run --dart-define-from-file=env.dev.json
   ```
   - Sửa code UI trong VS Code -> bấm `Ctrl + S` -> giao diện trên điện thoại cập nhật sau **< 1 giây**.
   - Mở **Flutter DevTools** (link hiện trong terminal) để soi **Memory** (khi lướt 50 video) và **Widget Inspector** (khi chỉnh bố cục).

---

## 8. Kỹ thuật Chống Lỗi Thực tế Khi Triển khai (Production Hardening)

Đây là những lỗi thực tế hay khiến dự án mobile bị "vỡ" khi đưa ra sử dụng thật, bắt buộc phải xử lý ngay từ đầu:

1. **Cơ chế Tự động Gia hạn Token Không Đứt Gãy (Dio Refresh Token Queue):**
   - Khi `Access Token` hết hạn (`HTTP 401`), nếu màn hình đang gọi song song 3 API (`feed`, `notifications`, `inbox`), **Dio Interceptor** phải dùng một khóa `Completer` để chỉ gọi `POST /auth/refresh` **1 lần duy nhất**, các API còn lại đợi token mới rồi tự động chạy lại — tuyệt đối không đá người dùng ra màn hình đăng nhập oan.
2. **Chuẩn hóa Codec Video H.264 (Tránh lỗi Đen màn hình trên Android):**
   - Nhiều điện thoại đời mới quay video mặc định chuẩn **HEVC (H.265)** hoặc **10-bit HDR**, khiến một số máy Android tầm trung phát bị đen màn hình hoặc đứng hình.
   - Worker FFmpeg trên server **bắt buộc** chuyển mã toàn bộ video upload về chuẩn phổ thông nhất: **Video Codec `H.264 (libx264)`, Pixel Format `yuv420p`, Audio `AAC 128kbps`, độ phân giải `720x1280`, `30fps`, HLS segment `3 giây`**.
3. **Phục hồi Mạng & Realtime Tự động (Online 100% Resilience):**
   - Dùng `connectivity_plus` lắng nghe trạng thái mạng: khi mất Wi-Fi/4G, hiện thanh thông báo nhỏ *"Mất kết nối mạng — Đang chờ kết nối lại..."* và khóa nút gửi Comment/Chat/Upload để tránh gửi trùng dữ liệu. Khi có mạng lại, tự động `reconnect` kênh Supabase Realtime / WebSocket.
4. **Đóng gói File `.apk` Nhẹ & Ký số Chuẩn (Release Build):**
   - Không gửi file `app-debug.apk` (rất nặng ~80–120MB và chạy chậm) để demo/phát hành.
   - Tạo `upload-keystore.jks` và build bằng lệnh:
     ```powershell
     flutter build apk --release --split-per-abi --dart-define-from-file=env.prod.json
     ```
   - Lệnh `--split-per-abi` giúp tách riêng bản `arm64-v8a` cho điện thoại Android hiện đại, dung lượng file `.apk` giảm xuống chỉ còn **~20–25MB**, cài nhanh và chạy mượt tối đa.

---

## 9. Kiểm toán Full-Stack Bổ sung (Hoàn thiện 100% Trước Khi Lập trình)

Qua rà soát chéo toàn bộ tầng **Database — Backend — API — Frontend — Công cụ**, dưới đây là các thành phần bổ sung bắt buộc để hệ thống chạy thông suốt từ đầu đến cuối không bị thiếu hụt khi code:

### A. Bảng SQL & Triggers Bổ sung (PostgreSQL)

```sql
-- Bổ sung quyền riêng tư tin nhắn/cuộc gọi & nhắc nghỉ trên bảng users
ALTER TABLE users
    ADD COLUMN IF NOT EXISTS allow_dm_from VARCHAR(20) NOT NULL DEFAULT 'everyone' CHECK (allow_dm_from IN ('everyone', 'friends', 'none')),
    ADD COLUMN IF NOT EXISTS allow_call_from VARCHAR(20) NOT NULL DEFAULT 'friends' CHECK (allow_call_from IN ('everyone', 'friends', 'none')),
    ADD COLUMN IF NOT EXISTS daily_watch_limit_min INT DEFAULT 0;

-- Lưu Refresh Token (hỗ trợ đăng xuất & thu hồi phiên theo từng thiết bị)
CREATE TABLE refresh_tokens (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    token_hash TEXT NOT NULL,
    device_name VARCHAR(100),
    expires_at TIMESTAMPTZ NOT NULL,
    revoked_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Lưu FCM Device Token để bắn Push Notification & đổ chuông cuộc gọi đến
CREATE TABLE user_devices (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    fcm_token TEXT UNIQUE NOT NULL,
    platform VARCHAR(20) NOT NULL CHECK (platform IN ('android', 'ios')),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Lưu lượt thích bình luận
CREATE TABLE comment_likes (
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    comment_id UUID NOT NULL REFERENCES comments(id) ON DELETE CASCADE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    PRIMARY KEY (user_id, comment_id)
);

-- Trigger tự động cập nhật comments_count & followers_count / following_count
CREATE OR REPLACE FUNCTION update_video_comments_count() RETURNS TRIGGER AS $$
BEGIN
    IF TG_OP = 'INSERT' THEN
        UPDATE videos SET comments_count = comments_count + 1 WHERE id = NEW.video_id;
    ELSIF TG_OP = 'DELETE' THEN
        UPDATE videos SET comments_count = GREATEST(comments_count - 1, 0) WHERE id = OLD.video_id;
    END IF;
    RETURN NULL;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_video_comments_count
AFTER INSERT OR DELETE ON comments
FOR EACH ROW EXECUTE FUNCTION update_video_comments_count();

CREATE OR REPLACE FUNCTION update_follow_counts() RETURNS TRIGGER AS $$
BEGIN
    IF TG_OP = 'INSERT' THEN
        UPDATE users SET following_count = following_count + 1 WHERE id = NEW.follower_id;
        UPDATE users SET followers_count = followers_count + 1 WHERE id = NEW.following_id;
    ELSIF TG_OP = 'DELETE' THEN
        UPDATE users SET following_count = GREATEST(following_count - 1, 0) WHERE id = OLD.follower_id;
        UPDATE users SET followers_count = GREATEST(followers_count - 1, 0) WHERE id = OLD.following_id;
    END IF;
    RETURN NULL;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_follow_counts
AFTER INSERT OR DELETE ON follows
FOR EACH ROW EXECUTE FUNCTION update_follow_counts();
```

### B. Các API Endpoints Bổ sung (Hoàn chỉnh Luồng Auth, Profile, Comment, Chat & Live)

| Nhóm | Method & Endpoint | Chức năng |
| :--- | :--- | :--- |
| **Auth** | `POST /api/v1/auth/login` | Đăng nhập bằng Gmail/SĐT + Mật khẩu (kèm khóa brute-force 5 lần) |
| **Auth** | `POST /api/v1/auth/refresh` | Cấp lại `Access Token` mới từ `Refresh Token` |
| **Auth** | `POST /api/v1/auth/logout` | Thu hồi `Refresh Token` và xóa `fcm_token` của thiết bị |
| **Auth** | `POST /api/v1/auth/reset-password` | Đặt lại mật khẩu mới sau khi xác thực OTP Gmail |
| **Auth** | `PATCH /api/v1/auth/change-password` | Đổi mật khẩu (bắt buộc kiểm tra mật khẩu cũ) |
| **User** | `GET /api/v1/users/:id` & `PATCH /api/v1/users/me` | Xem trang cá nhân & cập nhật Avatar/Bio/Username |
| **User** | `POST /api/v1/users/me/fcm-token` | Lưu FCM token thiết bị khi mở app để nhận Push & Call |
| **Comment** | `POST /api/v1/comments/:id/like` & `DELETE /api/v1/comments/:id` | Thả tim hoặc xóa bình luận đúng phân quyền |
| **Chat** | `GET /api/v1/conversations` & `POST /api/v1/conversations` | Lấy danh sách Inbox & mở/tạo phòng chat 1-1 |
| **Live** | `GET /api/v1/lives/active` | Lấy danh sách các phiên Livestream đang phát |
| **Live** | `POST /api/v1/lives/:id/pin-comment` | Chủ phòng ghim câu hỏi lên đầu khung chat Live |
| **Live** | `POST /api/v1/lives/:id/cohost` | Mời/hủy mời người xem lên chia đôi màn hình Co-host |

### C. Danh sách Thư viện Đầy đủ cho Backend (`package.json`) & Frontend (`pubspec.yaml`)

- **Backend (Node.js + NestJS/Express — `package.json`):**
  - Core & DB: `express` (hoặc `@nestjs/core`), `@supabase/supabase-js`, `pg`, `zod` (validation), `dotenv`, `express-rate-limit`
  - Auth & Email: `bcrypt`, `jsonwebtoken`, `google-auth-library` (xác thực Google `idToken`), `nodemailer`, `handlebars` (render `templates/email_otp_template.html`)
  - AI, Media & Storage: `@google/genai` (Gemini Flash-Lite & Flash), `@aws-sdk/client-s3`, `@aws-sdk/s3-request-presigner` (Cloudflare R2), `fluent-ffmpeg` (Key-frame & H.264 HLS)
  - Realtime Call, Live & Push: `livekit-server-sdk` (cấp Token Call/Live & ngắt phòng khi AI báo vi phạm), `firebase-admin` (gửi FCM Notification & Incoming Call)
- **Frontend bổ sung (Flutter — `pubspec.yaml`):**
  - Ngoài các gói đã liệt kê (`flutter_riverpod`, `go_router`, `google_sign_in`, `supabase_flutter`, `flutter_secure_storage`, `video_player`, `camera`, `video_compress`, `dio`, `gal`, `livekit_client`, `flutter_callkit_incoming`, `firebase_messaging`), cần thêm:
    - `connectivity_plus`: Phát hiện mất/có mạng để khóa thao tác offline và tự nối lại Realtime.
    - `wakelock_plus`: Giữ màn hình không tự tắt khi đang xem video dài, gọi Video Call hoặc xem Livestream.
    - `permission_handler`: Xin quyền Camera/Micro/Storage/Notification đúng thời điểm (hỗ trợ Android 13+).
    - `shared_preferences` & `intl`: Lưu cấu hình giao diện cục bộ (nhắc nghỉ, tab đang chọn) và định dạng ngày giờ/số lượt xem.

---

## 10. Chiến lược Dữ liệu Khởi tạo (Cold-Start Seeding) & Quy định Nguồn Video

Khi ứng dụng mới ra mắt, nếu chưa có người dùng đăng bài, màn hình Feed sẽ bị trống. Hệ thống hỗ trợ cơ chế **Seed Accounts & Seed Videos** (tạo sẵn 5–10 tài khoản mẫu theo chủ đề, mỗi tài khoản 10–20 video) với nguyên tắc kỹ thuật và pháp lý rõ ràng:

1. **Phân biệt Giai đoạn Thử nghiệm Nội bộ vs Phát hành Chính thống:**
   - **Giai đoạn Phát triển / Thử nghiệm nội bộ (Dev/Demo):** Nếu sử dụng video sưu tầm từ TikTok để kiểm thử luồng phát và giao diện, bắt buộc điền đầy đủ `is_seed_data = true`, `source_platform = 'TikTok'`, `source_author = '@tac_gia_goc'`, `source_url` và hiển thị rõ trên UI dòng chữ: *"Nội dung sưu tầm phục vụ nghiên cứu & phát triển ứng dụng (phi thương mại). Bản quyền thuộc về tác giả gốc."* Đồng thời tài khoản mẫu phải gắn nhãn **"Tài khoản Mẫu / Sưu tầm"**, tuyệt đối không mạo danh người dùng thật.
   - **Giai đoạn Phát hành Chính thức (Google Play / App Store):** Apple và Google từ chối duyệt các app chứa nội dung re-up có logo/watermark TikTok hoặc chưa được cấp phép bản quyền. Trước khi phát hành công khai, chạy lệnh dọn sạch dữ liệu sưu tầm (`DELETE FROM users WHERE is_seed_account = TRUE;` — tự động xóa theo `ON DELETE CASCADE`) và thay thế bằng **video tự quay** hoặc nguồn **miễn phí bản quyền thương mại (Royalty-Free / CC0)** như **Pexels Video API, Pixabay Video API, Mixkit** (chất lượng 1080p dọc 9:16, không watermark).
