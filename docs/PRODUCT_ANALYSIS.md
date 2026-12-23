# Phân tích Đề tài: Thiết kế và Xây dựng Ứng dụng Video Ngắn **Echo**

Tài liệu này phân tích toàn diện đề tài xây dựng ứng dụng video ngắn **Echo** trên thiết bị di động từ góc độ **sản phẩm, kiến trúc hệ thống, kỹ thuật chuyên sâu, lộ trình triển khai và quản lý rủi ro**, giúp bạn định hình rõ phạm vi (scope) và lựa chọn công nghệ phù hợp.

---

## 1. Đánh giá Tổng quan & Tính khả thi

### Điểm mạnh của đề tài
- **Tính thực tiễn cao:** Video ngắn là định dạng nội dung phổ biến nhất hiện nay (TikTok, Reels, Shorts), dễ dàng trình bày giá trị sản phẩm khi bảo vệ đồ án hoặc đưa vào portfolio.
- **Giàu hàm lượng kỹ thuật:** Không chỉ là CRUD thông thường, đề tài đòi hỏi xử lý nhiều bài toán thực tế của lập trình di động:
  - Quản lý bộ nhớ (RAM) và vòng đời trình phát video khi cuộn liên tục.
  - Tối ưu hóa mạng: Pre-loading (tải trước), Caching (lưu đệm), Streaming (HLS).
  - Xử lý đa phương tiện (Media): Quay, cắt ghép, nén video, tạo thumbnail.
  - Trải nghiệm người dùng (UI/UX) phản hồi tức thì (60fps, optimistic UI update).

### Thách thức lớn nhất
- **Chi phí lưu trữ & Băng thông:** Video có dung lượng lớn hơn ảnh/text rất nhiều; nếu thiết kế sai (ví dụ: tải toàn bộ file MP4 gốc 50MB mỗi lần lướt) sẽ gây giật lag và nhanh chóng hết hạn mức (quota) miễn phí của server.
- **Quản lý bộ nhớ trên thiết bị:** Mở nhiều `VideoPlayer` cùng lúc trong danh sách cuộn sẽ gây tràn bộ nhớ (Out of Memory - OOM) và crash app.
- **Phạm vi quá rộng (Scope Creep):** TikTok thật có hàng nghìn kỹ sư (AI recommendation, live stream, AR filters, shop...). Nếu cố làm hết, dự án rất dễ bị dang dở.

> [!TIP]
> **Kết luận khả thi:** Đề tài **rất khả thi và xuất sắc** cho đồ án môn học hoặc đồ án tốt nghiệp nếu bạn **khoanh vùng chặt chẽ bản MVP** trước, đảm bảo trải nghiệm lướt video mượt mà và luồng đăng tải ổn định rồi mới mở rộng tính năng phụ.

---

## 2. Phân tích Yêu cầu Chức năng (Scope Management)

> [!IMPORTANT]
> **Nguyên tắc Vận hành Cốt lõi (100% Online & Real-time sau Kiểm duyệt AI):**
> - **Online 100%:** Toàn bộ ứng dụng hoạt động trực tuyến hoàn toàn; mọi dữ liệu đều đồng bộ trực tiếp với máy chủ (khi mất mạng sẽ hiển thị thông báo yêu cầu kết nối lại).
> - **Kiểm duyệt AI trước khi phát hành (Pre-publish AI Gatekeeping):** Mọi Video, Caption, Bình luận và Tin nhắn đều phải đi qua hệ thống **AI kiểm duyệt chặt chẽ**. Nội dung vi phạm (18+/NSFW, bạo lực, thù ghét, quấy rối, lừa đảo, spam) sẽ bị **từ chối đăng ngay lập tức** kèm lý do.
> - **Hiển thị Real-time không độ trễ:** Ngay khoảnh khắc AI xác nhận phù hợp (`approved`), nội dung được phát hành và đẩy qua kênh **Realtime/WebSocket** để người dùng khác nhìn thấy **ngay lập tức** mà không cần tải lại trang.

Để vừa đảm bảo tính chuyên nghiệp của một sản phẩm hoàn chỉnh vừa kiểm soát tốt tiến độ, các chức năng được phân chia chặt chẽ thành **Giai đoạn 1 (MVP Cốt lõi)** và **Giai đoạn 2 (Mở rộng nâng cao)** với đầy đủ quy tắc nghiệp vụ và ràng buộc dữ liệu.

### Giai đoạn 1: MVP (Cốt lõi — Bắt buộc hoàn thành)

#### 1. Xác thực & Bảo mật Tài khoản (Auth & Security)
- **Đăng nhập bằng Google (Google Sign-In / OAuth 2.0):**
  - Cho phép đăng nhập nhanh một chạm bằng tài khoản Google (`idToken` được xác thực lại ở Backend).
  - Tự động tạo hồ sơ ở lần đầu tiên (đồng bộ Tên hiển thị, Gmail, Avatar) và đánh dấu `is_verified = true` ngay lập tức.
- **Đăng ký tài khoản với ràng buộc chặt chẽ (Strict Validation — Client & Server):**
  - **Họ và tên (Display Name):** Bắt buộc, từ 2–50 ký tự, loại bỏ khoảng trắng thừa, không chứa ký tự đặc biệt bất hợp lệ.
  - **Số điện thoại (SĐT):** Bắt buộc, đúng định dạng SĐT Việt Nam (`03/05/07/08/09` + 8 chữ số hoặc `+84...`), kiểm tra duy nhất (unique) trong hệ thống.
  - **Gmail / Email:** Bắt buộc, đúng định dạng email hợp lệ, kiểm tra không trùng lặp.
  - **Mật khẩu bảo mật:** Tối thiểu 8 ký tự, bắt buộc gồm ít nhất **1 chữ hoa (`A-Z`)**, **1 chữ thường (`a-z`)**, **1 chữ số (`0-9`)** và **1 ký tự đặc biệt (`@$!%*?&...`)**; hiển thị thanh đo độ mạnh mật khẩu theo thời gian thực.
  - **Nhập lại mật khẩu (Confirm Password):** Bắt buộc khớp 100% với mật khẩu vừa nhập.
- **Xác nhận OTP qua Gmail:**
  - Sau khi thông tin đăng ký hợp lệ, hệ thống sinh mã **OTP 6 chữ số** (lưu dạng băm/hash), gửi về Gmail bằng **mẫu HTML chuyên nghiệp**.
  - Quy tắc bảo mật OTP: Hiệu lực **5 phút**, thời gian chờ gửi lại (cooldown) **60 giây**, tối đa **5 lần nhập sai** (quá giới hạn phải yêu cầu mã mới).
  - Tài khoản chỉ được kích hoạt (`is_verified = true`) và cho phép đăng nhập sau khi xác thực OTP thành công.
- **Quên mật khẩu, Đổi mật khẩu & Quản lý phiên:**
  - **Quên mật khẩu:** Nhập Gmail -> Nhận OTP 6 số -> Xác thực OTP -> Đặt mật khẩu mới (áp dụng lại toàn bộ ràng buộc mật khẩu mạnh).
  - **Đổi mật khẩu (trong Cài đặt):** Bắt buộc nhập đúng mật khẩu hiện tại và mật khẩu mới phải khác mật khẩu cũ.
  - **Chống Brute-force & Phiên đăng nhập:** Khóa tạm thời 15 phút nếu đăng nhập sai quá 5 lần liên tiếp; dùng JWT (`Access Token` ngắn hạn + `Refresh Token` dài hạn) và hỗ trợ Đăng xuất (thu hồi token).
- **Trạng thái hoạt động & Quyền riêng tư (Online Presence):**
  - Khi người dùng đang mở app, hiển thị **chấm tròn xanh lá** hoặc dòng chữ nhỏ *"Đang hoạt động"* bên cạnh avatar (ở danh sách Inbox, phòng chat, danh sách bạn bè).
  - **Tùy chỉnh Quyền riêng tư:** Trong mục *Cài đặt > Quyền riêng tư*, người dùng có thể bật/tắt công tắc **"Hiển thị trạng thái hoạt động"** để ẩn chấm xanh và thời gian truy cập cuối nhằm bảo mật riêng tư.

#### 2. Bảng tin Video (Video Feed)
- **Phân luồng nội dung & Tải dữ liệu:**
  - Hai tab rõ ràng: **"Dành cho bạn" (For You)** và **"Đang Follow" (Following)**.
  - Hỗ trợ **Pull-to-Refresh** (kéo xuống làm mới) và **Infinite Scroll** (tải nối tiếp theo cursor khi gần cuối danh sách).
- **Trình phát & Điều khiển thông minh (Playback UX):**
  - Giao diện toàn màn hình, cuộn dọc bắt trang (snap paging) mượt mà.
  - Tự động phát khi video vào khung hình, tự động tạm dừng khi người dùng chuyển tab, mở hộp thoại bình luận sâu hoặc đưa app xuống nền (background).
  - **Cử chỉ tương tác:** Chạm 1 lần để Tạm dừng/Phát tiếp; **Double-tap** để thả tim kèm hiệu ứng tại vị trí chạm; **Nhấn giữ (Long-press)** để tua nhanh `2x` hoặc mở menu nhanh (Lưu video, Không quan tâm, Báo cáo).
- **Hiển thị thông tin & Trạng thái mạng:**
  - Hiển thị Avatar tác giả (kèm nút `+` Follow nhanh), `@username`, mô tả (tự động nhận diện `#hashtag` có thể bấm vào để tìm kiếm, hỗ trợ *Xem thêm / Thu gọn* nếu quá 2 dòng), tên nhạc nền, thanh tua thời gian (seekbar).
  - Hiển thị Skeleton loading khi tải lần đầu và màn hình báo lỗi kèm nút **"Thử lại"** khi mất kết nối mạng.

#### 3. Tương tác Công khai trên Video (Engagement)
- **Thả tim (Like):** Cập nhật giao diện tức thì (Optimistic UI) kèm hiệu ứng tim bay, đồng bộ trạng thái giữa Feed và mục "Video đã thích" trong Profile; tự động hoàn tác nếu API lỗi.
- **Bình luận (Comment Bottom Sheet — Real-time & AI Guard):**
  - Ràng buộc nội dung: Không được rỗng hoặc chỉ chứa khoảng trắng, giới hạn tối đa **500 ký tự**.
  - **Kiểm duyệt AI siêu tốc (< 200ms):** Bình luận đi qua AI lọc ngôn từ độc hại/spam trước khi lưu; nếu hợp lệ sẽ **broadcast real-time** để mọi người đang xem video thấy ngay lập tức, nếu vi phạm sẽ từ chối và báo lỗi ngay cho người gửi.
  - Hỗ trợ **Trả lời bình luận (Reply 1 cấp)**, thả tim bình luận, tải thêm bình luận theo trang (pagination).
  - Phân quyền xóa: Người dùng xóa được bình luận của chính mình; chủ video xóa được mọi bình luận dưới video của họ.
- **Theo dõi (Follow / Unfollow):** Bấm `+` ngay trên Feed hoặc trong trang cá nhân; cập nhật tức thì bộ đếm Follower/Following.
- **Chia sẻ & Lưu trữ (Share Bottom Sheet & Bookmark):**
  - Nút **Chia sẻ (Share)** hiển thị nổi bật trên cột thao tác bên phải của Video Feed kèm bộ đếm lượt chia sẻ. Khi bấm vào sẽ mở **Bảng Chia sẻ (Share Bottom Sheet)** gồm 2 khu vực rõ ràng:
    - **Chia sẻ qua cuộc trò chuyện trên App (Hoạt động bình thường):** Hiển thị danh sách bạn bè / cuộc trò chuyện gần nhất (kèm chấm tròn xanh nếu đang hoạt động); người dùng chọn bạn bè và gửi trực tiếp **Thẻ Video Card** vào phòng chat bình thường (có thể kèm lời nhắn).
    - **Chia sẻ sang các nền tảng ngoài (Đang hoàn thiện):** Hiển thị đầy đủ các biểu tượng nền tảng phổ biến (**Facebook, Messenger, Zalo, Instagram, Telegram, Sao chép liên kết, Khác...**). Khi người dùng bấm vào toàn bộ các nền tảng ngoài này, hệ thống hiển thị thông báo thân thiện: *"Chức năng chia sẻ sang nền tảng ngoài đang được hoàn thiện, vui lòng thử lại sau!"*.
  - Nút **Lưu (Bookmark):** Lưu video vào danh sách yêu thích cá nhân trong Profile.
  - Nút **Tải về máy (Download Video to Gallery):** Cho phép tải file video `.mp4` về trực tiếp thư viện ảnh/video của điện thoại (`Movies/DCIM` trên Android, `Photos` trên iOS) kèm thanh tiến trình `%`, xin quyền lưu trữ hợp lệ và chỉ hoạt động nếu chủ video bật cho phép tải (`allow_download = true`).

#### 4. Quay, Chỉnh sửa & Đăng tải Video (Creation & Upload)
- **Nguồn đầu vào & Ràng buộc File:**
  - Hỗ trợ quay trực tiếp từ Camera (chuyển camera trước/sau, bật tắt Flash, hẹn giờ đếm ngược 3s/10s) hoặc chọn video từ thư viện máy.
  - Ràng buộc kỹ thuật: Chỉ nhận định dạng `.mp4`, `.mov`; thời lượng hợp lệ **3 giây – 180 giây**; dung lượng gốc tối đa **200MB** (báo lỗi rõ ràng nếu vượt ngưỡng).
- **Chỉnh sửa cơ bản (Pre-upload Editor):**
  - Cắt ngắn đoạn video (Trim đầu/cuối), tùy chọn bật/tắt âm thanh gốc, chọn khung hình làm ảnh bìa (Thumbnail).
- **Cấu hình bài đăng & Luồng Kiểm duyệt AI Nhanh:**
  - Nhập Caption (tối đa **300 ký tự**), tự động gợi ý `#hashtag`, chọn quyền riêng tư (**Công khai / Chỉ bạn bè / Riêng tư**), bật/tắt **Cho phép bình luận** và bật/tắt **Cho phép tải video về máy**.
  - Tự động **nén video về chuẩn 720p** phía client trước khi tải lên, hiển thị thanh tiến trình `%` trực tuyến.
  - **Kiểm duyệt AI không gây chờ đợi:** Sau khi upload xong, video chuyển sang trạng thái *"Đang kiểm duyệt nhanh (1–3 giây)..."* — người dùng vẫn có thể lướt xem app bình thường mà không bị khóa màn hình.
  - **Phát hành hoặc Từ chối tự động:** AI quét song song hình ảnh (key-frames), âm thanh và caption. Nếu **Đạt**, video lập tức lên Feed và đẩy **Real-time** cho người theo dõi thấy ngay; nếu **Vi phạm**, video bị từ chối phát hành và gửi thông báo nêu rõ lý do cho tác giả.

#### 5. Trang cá nhân, Tìm kiếm & Khám phá (Profile & Search)
- **Hồ sơ cá nhân & Chỉnh sửa:**
  - Hiển thị Avatar, Tên hiển thị, `@username` (duy nhất, giới hạn tần suất đổi), Bio (tối đa **150 ký tự**), bộ đếm Đang Follow / Follower / Tổng lượt thích (bấm vào để xem danh sách chi tiết).
- **Quản lý nội dung cá nhân:**
  - Phân tách 3 tab dạng lưới 3 cột: **Video đã đăng** (kèm lượt xem), **Video đã lưu (Bookmark)**, **Video đã thích** (có tùy chọn đặt riêng tư).
  - Chủ tài khoản có thể đổi quyền riêng tư hoặc xóa video đã đăng.
- **Tìm kiếm & Khám phá:**
  - Lưu lịch sử tìm kiếm gần đây (cho phép xóa), gợi ý `#hashtag` thịnh hành.
  - Kết quả tìm kiếm phân loại theo 4 tab: **Tất cả / Video / Người dùng / Hashtag**.

#### 6. Trò chuyện & Nhắn tin riêng (Direct Messaging — Tách biệt hoàn toàn với Bình luận)
- *Phân biệt rõ ràng:* **Bình luận (`COMMENTS`)** là thảo luận công khai gắn liền với từng video; **Trò chuyện (`CONVERSATIONS` / `MESSAGES`)** là không gian giao tiếp riêng tư, độc lập theo thời gian thực giữa các tài khoản.
- **Màn hình Hộp thư đến (Inbox):**
  - Tìm kiếm nhanh cuộc trò chuyện theo tên/username.
  - Hiển thị avatar (kèm **chấm tròn xanh / chữ "Đang hoạt động"** nếu người đó bật chia sẻ trạng thái), nội dung tin nhắn cuối cùng, thời gian, **badge đếm số tin nhắn chưa đọc**; hỗ trợ ghim hoặc xóa cuộc trò chuyện phía mình.
- **Phòng chat 1-1 Thời gian thực (Real-time Chat & AI Guard):**
  - Gửi/nhận tin nhắn văn bản tức thì sau khi qua **AI Text Moderation (< 200ms)** — đảm bảo tin nhắn sạch đến tay người nhận ngay lập tức, tin nhắn chứa nội dung độc hại/lừa đảo/spam bị chặn và cảnh báo ngay phía người gửi.
  - Giới hạn **1.000 ký tự/tin**, tải tin nhắn cũ mượt mà khi cuộn lên (Cursor Pagination).
  - Hiển thị trạng thái: Đang gửi / Đã gửi / **Đã xem (Seen)** / **Đang nhập (Typing indicator)**.
  - **Chia sẻ Video Card:** Gửi trực tiếp video đã được duyệt từ Feed vào phòng chat dưới dạng thẻ preview (thumbnail + tiêu đề) để bạn bè bấm xem ngay.
  - Thao tác tin nhắn: Nhấn giữ để Sao chép nội dung, Thu hồi hoặc Xóa phía mình.
- **Quyền riêng tư & An toàn tin nhắn:**
  - Tùy chọn ai có thể nhắn tin: **Mọi người / Chỉ bạn bè (Follow lẫn nhau) / Tắt nhận tin nhắn**.
  - Phân tách **Tin nhắn chờ (Message Requests)** cho tin nhắn từ người lạ; hỗ trợ **Chặn (Block)** người dùng.
- **Gọi thoại & Gọi video 1-1 (Voice & Video Call):**
  - Thực hiện cuộc gọi thoại hoặc gọi video trực tiếp từ thanh tiêu đề phòng chat 1-1 (chỉ cho phép gọi giữa bạn bè/người không bị chặn).
  - **Trạng thái & Thông báo cuộc gọi đến:** Đổ chuông toàn màn hình ngay cả khi app đang ở nền/khóa màn hình; hiển thị trạng thái *Đang gọi / Đang đổ chuông / Đã kết nối (đếm giờ) / Cuộc gọi nhỡ / Đã từ chối*.
  - **Điều khiển trong cuộc gọi:** Bật/tắt Micro (Mute), Loa ngoài (Speaker), Camera, đổi Camera trước/sau và thu nhỏ cửa sổ gọi (**Picture-in-Picture**) để vừa gọi vừa lướt video hoặc nhắn tin.
  - **Lịch sử cuộc gọi:** Tự động ghi nhận thẻ lịch sử cuộc gọi (*"Cuộc gọi video • 04:20"* hoặc *"Cuộc gọi nhỡ"*) ngay trong luồng chat.

#### 7. Thông báo, Kiểm duyệt AI & An toàn Nội dung (Notifications, AI Moderation & Safety)
- **Hệ thống Kiểm duyệt Nội dung bằng AI Đa tầng (AI Content Moderation):**
  - **Phạm vi kiểm tra chặt chẽ:** Quét 100% nội dung đầu vào gồm **Video** (khung hình + âm thanh/giọng nói), **Ảnh bìa/Avatar**, **Caption/Hashtag**, **Bình luận** và **Tin nhắn**.
  - **Tiêu chuẩn từ chối:** Tự động chặn nội dung 18+/khỏa thân, bạo lực/máu me, ngôn từ thù ghét/xúc phạm, thông tin lừa đảo/link độc hại và spam hàng loạt.
  - **Tối ưu tốc độ phản hồi:** Kiểm duyệt văn bản hoàn tất trong **< 300ms** (người dùng thấy ngay lập tức); kiểm duyệt video hoàn tất trong **1–3 giây** bằng kỹ thuật lấy mẫu khung hình song song (không phải chờ render hay quét toàn bộ 100% frame).
- **Trung tâm Thông báo (Tách riêng với mục Chat):**
  - Phân loại thông báo: **Lượt thích / Bình luận mới / Follower mới / Kết quả kiểm duyệt AI (Đã duyệt hoặc Bị từ chối) / Hệ thống**.
  - Hỗ trợ **Push Notification (FCM)** và **Deep-link** (bấm vào thông báo mở thẳng tới video, bình luận hoặc phòng chat tương ứng).
- **Báo cáo vi phạm (Report):**
  - Cho phép người dùng báo cáo bổ sung video, bình luận hoặc tài khoản nếu lọt lưới kiểm duyệt theo các lý do cụ thể (Spam, Nội dung nhạy cảm, Quấy rối, Bản quyền).

#### 8. Phát trực tiếp & Tương tác Thời gian thực (Livestream 1-to-Many)
- **Phát sóng trực tiếp độ trễ thấp (< 1 giây qua LiveKit WebRTC):**
  - Chủ kênh nhập tiêu đề phiên Live (qua AI Text Guard < 200ms), chọn chế độ hiển thị, chuyển đổi camera trước/sau, bật/tắt Micro/Flash và theo dõi số lượng người đang xem (Concurrent Viewers) theo thời gian thực.
  - Tự động gửi **Push Notification** cho những người đang Follow khi Creator bắt đầu phát trực tiếp.
- **Tương tác Trực tiếp giữa Người xem & Nhà sáng tạo:**
  - **Live Chat Real-time & AI Guard:** Khung chat trôi mượt mà trong phòng Live, mọi bình luận đều đi qua **AI Text Guard (< 200ms)** để chặn ngôn từ độc hại/spam trước khi hiển thị cho cả phòng.
  - **Thả tim bay đồng bộ (Floating Reactions):** Người xem chạm màn hình gửi biểu cảm/tim bay liên tục theo thời gian thực.
  - **Ghim câu hỏi / bình luận (Pin Comment):** Chủ phòng Live ghim câu hỏi hay của khán giả lên đầu khung chat để tập trung trả lời.
  - **Giao lưu đồng phát (Co-host / Guest Invite):** Cho phép chủ phòng mời 1 người xem hoặc bạn bè lên chia đôi màn hình trò chuyện trực tiếp trong phiên Live.
- **Kiểm duyệt AI Định kỳ trong lúc Live:** Hệ thống tự động lấy mẫu khung hình và âm thanh mỗi 15–30 giây gửi song song tới AI; nếu phát hiện vi phạm nghiêm trọng sẽ cảnh báo và ngắt luồng phát ngay lập tức.

---

### Giai đoạn 2: Mở rộng (Tạo điểm nhấn nâng cao nếu còn thời gian)
- **Sáng tạo nội dung nâng cao:** Bộ lọc màu (Color Filters), ghép nhạc nền từ thư viện âm thanh, chèn chữ/sticker theo thời gian (Timeline), tính năng **Duet / Stitch**.
- **Chat nâng cao:** Tạo **nhóm chat**, gửi hình ảnh, sticker và tin nhắn thoại (Voice Message).
- **Thuật toán gợi ý thông minh (Recommendation):** Xếp hạng video cá nhân hóa dựa trên thời lượng xem thực tế (Watch time), lượt thích, hoàn thành video và lịch sử `#hashtag`.
- **Livestream nâng cao:** Phòng Live nhiều khách mời (Multi-guest 4 người), lưu lại bản ghi phiên Live (Live Replay) thành video ngắn.
- **Trang Quản trị (Admin Web Dashboard):** Dành cho quản trị viên duyệt báo cáo vi phạm, ẩn/xóa video xấu, khóa tài khoản vi phạm và xem biểu đồ thống kê hệ thống.

---

## 3. Đề xuất Công nghệ (Tech Stack)

### A. Lựa chọn Frontend (Mobile App)

| Tiêu chí | Flutter (Dart) — *Khuyên dùng* | Native Android (Kotlin + Compose) | React Native (TypeScript / Expo) |
| :--- | :--- | :--- | :--- |
| **Nền tảng** | Đa nền tảng (Android & iOS từ 1 codebase) | Chỉ Android | Đa nền tảng (Android & iOS) |
| **Hiệu năng UI** | Rất mượt (60-120fps), animation dễ làm | Tối đa (chuẩn hệ thống) | Tốt (nhưng cần tối ưu bridge/JSI) |
| **Trình phát Video** | `video_player`, `media_kit`, `chewie` | **Media3 ExoPlayer** (mạnh nhất về preload/cache) | `expo-video`, `react-native-video` |
| **Tốc độ phát triển** | Nhanh, hệ sinh thái widget phong phú | Trung bình | Nhanh nếu đã rành JS/TS |
| **Phù hợp khi nào?** | Muốn app đẹp nhanh, chạy cả Android/iOS | Đồ án chuyên sâu Android, cần tối ưu ExoPlayer sâu | Team đã quen React / Web |

> [!NOTE]
> Nếu bạn làm đồ án cá nhân hoặc nhóm nhỏ và muốn cân bằng giữa **tốc độ làm UI đẹp** và **hiệu năng**, **Flutter** là lựa chọn tối ưu nhất. Nếu bạn chỉ nhắm tới **Android** và muốn thể hiện kỹ thuật tối ưu player sâu, **Kotlin + Jetpack Compose + Media3 ExoPlayer** là lựa chọn cực kỳ ấn tượng.

### B. Lựa chọn Backend & Lưu trữ Video (Quan trọng nhất)

App video không nên lưu file `.mp4` trực tiếp trong database hay server thông thường. Cần tách riêng **API/Database** và **Media Storage/CDN**:

- **Phương án 1: Tốc độ cao, ít vận hành (BaaS) — Phù hợp đồ án 1-2 người**
  - **Auth, Database & Realtime Chat:** **Supabase** (PostgreSQL + Auth + **Supabase Realtime** để sync tin nhắn tức thì) hoặc **Firebase** (Auth + Firestore Snapshot Listener). *(Khuyên dùng Supabase vì dùng PostgreSQL có quan hệ bảng rõ ràng cho cả Video lẫn Chat, dễ viết query tìm kiếm, join, phân trang hơn NoSQL của Firebase).*
  - **AI Kiểm duyệt Nội dung Siêu tốc (AI Moderation):**
    - *Văn bản (Comment / Chat / Caption):* **Gemini Flash-Lite** hoặc **OpenAI Moderation API** kết hợp bộ lọc từ khóa Regex ở API Gateway (độ trễ < 200ms).
    - *Video & Hình ảnh (Key-frames + Audio):* **Gemini Flash (Multimodal)** hoặc **AWS Rekognition / Sightengine** xử lý song song các khung hình đại diện.
  - **Gọi thoại & Video Call (WebRTC):** Dùng **WebRTC thuần** (`flutter_webrtc` + Signaling qua WebSocket/Supabase Realtime + **Metered/Coturn STUN/TURN Server**) hoặc SDK quản lý sẵn (**LiveKit / ZegoCloud / Agora**) để rút ngắn thời gian tích hợp.
  - **Video Storage & Streaming:** **Cloudinary** hoặc **Cloudflare R2 / Bunny Stream**.
    - *Lợi ích của Cloudinary / Bunny Stream:* Tự động chuyển đổi (transcode) video upload lên thành định dạng **HLS (`.m3u8`)** và tự động tạo thumbnail, có CDN sẵn và Free Tier đủ dùng để demo đồ án.

- **Phương án 2: Tự xây dựng Backend (Custom Backend) — Phù hợp đồ án thiên về System Design**
  - **API Server & Realtime:** Node.js (NestJS / Express + **Socket.IO**) hoặc Go (Gin / Fiber + **WebSocket**).
  - **Database:** PostgreSQL (dữ liệu chính & lịch sử tin nhắn) + Redis (cache feed, trạng thái online/typing, Pub/Sub cho chat).
  - **Object Storage:** AWS S3 / Cloudflare R2 / MinIO (self-hosted bằng Docker).
  - **Xử lý Video:** Worker sử dụng **FFmpeg** để nén video, xuất HLS nhiều độ phân giải (480p, 720p) và trích xuất thumbnail.

### C. Kiến trúc Hệ thống Tổng quan

```mermaid
flowchart TD
    App["Mobile App (Flutter / Kotlin / RN)"]
    
    subgraph Backend["Backend Services & AI Gate"]
        API["API Server / BaaS (Auth, Feed, Interactions)"]
        AI["AI Moderation Gate (<200ms Text / 1-3s Video)"]
        RT["Realtime / WebSocket (Feed, Comment, Chat, Signaling)"]
        WebRTC["STUN/TURN / Media Server (Voice & Video Call)"]
        DB[("PostgreSQL / Firestore")]
        Cache[("Redis Cache / PubSub (Optional)")]
    end

    subgraph MediaPipeline["Media Pipeline & CDN"]
        Storage[("Object Storage (R2 / S3 / Cloudinary)")]
        Worker["Transcoder + Key-frame Extractor"]
        CDN["CDN (HLS .m3u8 & Thumbnails)"]
    end

    App -- "1. Post / Comment / Chat" --> API
    API -- "2. Kiểm duyệt AI" --> AI
    AI -- "Đạt: Lưu & Broadcast" --> DB
    AI -- "Đẩy ngay lập tức" --> RT
    RT <-- "3. Hiển thị Real-time" --> App
    API --> Cache
    RT --> Cache
    
    App -- "4. Upload Video" --> Storage
    Storage -- "5. Trích xuất Key-frame & HLS" --> Worker
    Worker -- "6. Quét AI Vision + Audio" --> AI
    Worker -- "7. Phát hành lên CDN" --> CDN
    App -- "8. Stream Video (HLS + Preload)" --> CDN
```

### D. Chiến lược Đóng gói & Cài đặt lên Điện thoại (Android APK vs iOS)

| Nền tảng | Hình thức đóng gói | Chi phí phát hành | Khả năng cài đặt thực tế cho đồ án |
| :--- | :--- | :--- | :--- |
| **Android** | File **`.apk`** (hoặc `.aab`) | **Miễn phí 100%** khi cài trực tiếp qua file `.apk` (chỉ tốn $25 một lần duy nhất nếu đưa lên Google Play Store) | **Cài đặt tự do:** Gửi file `.apk` qua Zalo/Drive cho giảng viên hoặc bạn bè là cài và dùng ngay trên mọi máy Android. |
| **iOS (iPhone)** | File **`.ipa`** / TestFlight / Xcode | **Có tốn phí ($99/năm)** nếu muốn phát hành lên App Store hoặc gửi TestFlight rộng rãi | **Vẫn cài miễn phí để test/demo cá nhân được** nếu có máy Mac + Xcode (dùng Apple ID thường, nhưng chứng chỉ hết hạn sau **7 ngày** phải cắm cáp cài lại và giới hạn tối đa 3 app). |

> [!TIP]
> **Chiến lược tối ưu cho dự án:**
> 1. **Thiết kế code đa nền tảng ngay từ đầu** (dùng **Flutter** hoặc **React Native**) để một bộ mã nguồn chạy được cả Android lẫn iOS.
> 2. **Chọn Android (`.apk`) làm bản phát hành & demo chính** vì không tốn phí, không bị giới hạn 7 ngày như iOS và dễ chia sẻ file cài đặt nhất. Nếu cần demo trên iPhone cá nhân, vẫn có thể build qua Xcode miễn phí.

---

## 4. Thiết kế Cơ sở dữ liệu Cốt lõi (Database Schema)

Dưới đây là mô hình dữ liệu quan hệ (SQL/PostgreSQL) chuẩn cho bản MVP:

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
        string password_hash "Nullable nếu login Google"
        string auth_provider "email | google"
        string display_name
        string avatar_url
        string bio
        boolean is_verified
        boolean show_active_status "Cài đặt quyền riêng tư hiển thị chấm xanh"
        timestamp last_active_at
        int followers_count
        int following_count
        timestamp created_at
    }

    OTP_VERIFICATIONS {
        uuid id PK
        uuid user_id FK
        string email
        string otp_hash "Mã OTP đã băm (bcrypt/sha256)"
        string purpose "register | reset_password"
        int attempts "Số lần nhập sai"
        timestamp expires_at
        timestamp created_at
    }

    VIDEOS {
        uuid id PK
        uuid user_id FK
        string video_url "Link HLS .m3u8 hoặc MP4"
        string thumbnail_url
        string caption
        string moderation_status "pending | approved | rejected"
        string moderation_reason "Lý do từ chối nếu vi phạm"
        boolean allow_download "Cho phép tải về máy hay không"
        int duration_sec
        int views_count
        int likes_count
        int comments_count
        int shares_count
        timestamp moderated_at
        timestamp created_at
    }

    COMMENTS {
        uuid id PK
        uuid video_id FK
        uuid user_id FK
        uuid parent_id FK "Nullable: trả lời bình luận 1 cấp"
        string content
        timestamp created_at
    }

    LIKES {
        uuid user_id PK, FK
        uuid video_id PK, FK
        timestamp created_at
    }

    BOOKMARKS {
        uuid user_id PK, FK
        uuid video_id PK, FK
        timestamp created_at
    }

    NOTIFICATIONS {
        uuid id PK
        uuid user_id FK
        uuid actor_id FK
        string type "like | comment | follow | system"
        uuid target_id "ID video hoặc comment"
        boolean is_read
        timestamp created_at
    }

    FOLLOWS {
        uuid follower_id PK, FK
        uuid following_id PK, FK
        timestamp created_at
    }

    HASHTAGS {
        int id PK
        string name UK
    }

    VIDEO_HASHTAGS {
        uuid video_id PK, FK
        int hashtag_id PK, FK
    }

    CONVERSATIONS {
        uuid id PK
        uuid last_message_id FK
        timestamp updated_at
    }

    CONVERSATION_PARTICIPANTS {
        uuid conversation_id PK, FK
        uuid user_id PK, FK
        timestamp last_read_at
    }

    MESSAGES {
        uuid id PK
        uuid conversation_id FK
        uuid sender_id FK
        uuid shared_video_id FK "Nullable: nếu chia sẻ video vào chat"
        string content
        string message_type "text | video_share | call_log"
        timestamp created_at
    }

    CALL_LOGS {
        uuid id PK
        uuid conversation_id FK
        uuid caller_id FK
        uuid callee_id FK
        string call_type "voice | video"
        string status "ringing | answered | missed | rejected | ended"
        int duration_sec
        timestamp started_at
        timestamp ended_at
    }

    LIVESTREAMS {
        uuid id PK
        uuid host_id FK
        string title
        string room_name UK
        string status "live | ended | terminated_by_ai"
        int viewer_count
        int peak_viewers
        int likes_count
        timestamp started_at
        timestamp ended_at
    }

    LIVE_COMMENTS {
        uuid id PK
        uuid livestream_id FK
        uuid user_id FK
        string content
        boolean is_pinned
        timestamp created_at
    }
```

> [!IMPORTANT]
> **Mẹo tối ưu hiệu năng DB (Denormalization):** Các cột `likes_count`, `comments_count`, `followers_count` được lưu trực tiếp dạng số nguyên trong bảng `VIDEOS` và `USERS` (cập nhật bằng Database Trigger hoặc Transaction) để khi tải Feed không phải chạy câu lệnh `COUNT(*)` gây chậm hệ thống.

---

## 5. Các Bài toán Kỹ thuật Cốt lõi (Điểm ăn tiền của đề tài)

Khi bảo vệ hoặc viết báo cáo, đây là những phần kỹ thuật giúp đề tài của bạn nổi bật hơn hẳn các app CRUD thông thường:

### 1. Cuộn Video Mượt Mà (Zero-lag Scrolling & Memory Management)
- **Vấn đề:** Nếu khởi tạo `VideoPlayerController` cho tất cả 20 video trong danh sách cùng lúc, app sẽ hết RAM và đứng máy. Nếu đợi người dùng vuốt tới video mới bắt đầu tải thì bị xoay vòng chờ (buffering).
- **Giải pháp (Sliding Window Preloading):**
  - Duy trì một cửa sổ trượt gồm tối đa **3–5 controller** đang hoạt động xung quanh vị trí hiện tại `index`:
    - `index`: Đang phát (`play()`).
    - `index + 1` (và `index + 2`): Đã khởi tạo (`initialize()`) và tải sẵn vài giây đầu tiên ở trạng thái tạm dừng (`pause()`).
    - `index - 1`: Giữ lại để nếu người dùng vuốt ngược lên thì phát ngay.
    - `<= index - 2` hoặc `>= index + 3`: Gọi `dispose()` ngay lập tức để giải phóng bộ nhớ.

### 2. Streaming bằng HLS thay vì MP4
- File MP4 tải tuần tự toàn bộ file, dễ gây nghẽn mạng.
- Chuyển video sang **HLS (`.m3u8`)** chia video thành các đoạn nhỏ (segments 2–4 giây). Người chơi có thể phát ngay khi tải xong đoạn đầu tiên và tự động giảm độ phân giải nếu mạng yếu.

### 3. Nén Video phía Client trước khi Upload
- Video quay từ điện thoại hiện đại thường là 1080p/4K (rất nặng: 50–200MB cho 30 giây).
- Dùng thư viện nén phía client (như `video_compress` trên Flutter hoặc `Media3 Transformer` trên Android) đưa về chuẩn `720p`, bitrate vừa phải (~2–3 Mbps) trước khi gửi lên server giúp tốc độ upload nhanh gấp 4–5 lần.

### 4. Cập nhật Giao diện Lạc quan (Optimistic UI)
- Khi người dùng bấm nút Tim (Like), UI phải đổi màu đỏ và tăng số tim **ngay lập tức** trên máy, đồng thời gửi API xuống backend chạy ngầm. Nếu API lỗi mới hoàn tác (rollback) trạng thái.

### 5. Nhắn tin Thời gian thực & Tách luồng Dữ liệu (Real-time Messaging)
- **Tách biệt hoàn toàn với Bình luận:** Bảng `COMMENTS` chỉ phục vụ đọc/ghi công khai theo từng video, còn `CONVERSATIONS` và `MESSAGES` sử dụng kết nối hai chiều (**WebSocket / Supabase Realtime / Firestore Listener**) để tin nhắn xuất hiện ngay lập tức ở cả hai phía mà không cần tải lại trang.
- **Cursor-based Pagination cho lịch sử Chat:** Không dùng `OFFSET/LIMIT` truyền thống khi cuộn xem tin nhắn cũ (vì tin nhắn mới đến liên tục làm lệch offset); thay vào đó dùng `created_at < oldest_loaded_timestamp` để tải mượt mà từng trang 20–30 tin nhắn.
- **Chia sẻ Video qua Chat:** Tin nhắn chứa `shared_video_id` chỉ lưu ID tham chiếu tới video gốc, khi hiển thị trong khung chat sẽ render thành một thẻ preview (thumbnail + caption) giúp không tốn dung lượng nhân bản video.

### 6. Bảo mật Xác thực, Google Sign-In & Gửi OTP qua Gmail
- **Validation hai lớp (Client + Server):** Kiểm tra định dạng Tên, SĐT, Gmail, độ mạnh mật khẩu ngay trên Mobile UI để phản hồi tức thì, đồng thời **luôn validate lại trên Backend** để tránh bị bypass API.
- **Google OAuth 2.0 (ID Token Verification):** App lấy `idToken` từ Google Sign-In SDK và gửi lên Backend. Backend xác thực chữ ký của `idToken` với Google Public Keys trước khi cấp JWT của hệ thống (nếu email đã tồn tại thì liên kết hoặc đăng nhập thẳng).
- **Bảo mật OTP:** Mã OTP 6 số không lưu dạng văn bản thuần (plaintext) trong DB mà phải **băm (hash)** trước khi lưu vào `OTP_VERIFICATIONS`; giới hạn 5 lần nhập sai và cooldown 60 giây giữa các lần gửi lại để chống spam/brute-force.
- **Thiết kế Email Template cho Gmail:** Sử dụng bố cục **HTML Table + Inline CSS** để hiển thị chuẩn xác trên cả Gmail Web và Gmail App (Android/iOS) mà không bị vỡ layout. Mẫu email đã được thiết kế sẵn tại `templates/email_otp_template.html`.

### 7. Kiến trúc Kiểm duyệt AI Đa tầng Siêu tốc (Fast AI Gatekeeping & Real-time Broadcast)
Để đảm bảo **kiểm duyệt chặt chẽ 100% nội dung** mà **không làm người dùng phải chờ đợi lâu**, hệ thống áp dụng mô hình **3 tầng tốc độ cao**:
- **Tầng 1 — Instant Rule Guard (< 10ms):** Tại API Gateway, kiểm tra tức thì danh sách từ khóa cấm, Regex chống link lừa đảo/phishing và giới hạn tốc độ gửi (rate-limit chống spam). Vi phạm bị chặn ngay trước khi tốn chi phí gọi AI.
- **Tầng 2 — Fast Text AI (< 150–300ms, xử lý đồng bộ cho Comment, Chat & Caption):**
  - Sử dụng mô hình AI nhẹ chuyên phân loại an toàn văn bản (**Gemini Flash-Lite / OpenAI Moderation API**) với `timeout` ngắn.
  - Luồng chạy: `Gửi -> AI duyệt (< 200ms) -> Đạt: Lưu DB + Đẩy Realtime WebSocket cho mọi người thấy ngay lập tức` | `Vi phạm: Trả lỗi HTTP 422 kèm lý do, không lưu và không phát tán`.
- **Tầng 3 — Fast Video & Audio AI (~1–3 giây, xử lý bất đồng bộ song song cho Video):**
  - **Không quét toàn bộ 100% khung hình** (vì video 60s có ~1.800–3.600 frame sẽ gây chậm hàng chục giây). Thay vào đó dùng **Key-frame Sampling**: trích xuất **1 khung hình mỗi 2–3 giây** (tối đa 8–10 ảnh đại diện kích thước nhỏ 512px) kết hợp trích xuất âm thanh (ASR/Speech-to-Text).
  - Gửi đồng thời (parallel batch) tới **Vision AI (Gemini Flash / AWS Rekognition / Sightengine)**. Tổng thời gian chỉ **1–3 giây**.
  - Trong lúc này, người đăng không bị khóa màn hình chờ; ngay khi AI trả về `approved`, Backend đổi `moderation_status = approved` và phát sự kiện **Realtime** để video xuất hiện ngay trên Feed của bạn bè/người theo dõi.

### 8. Gọi Thoại & Video Call Thời gian thực (WebRTC, Signaling & Lifecycle)
- **Kiến trúc Signaling & NAT Traversal:** Hai thiết bị trao đổi thông tin kết nối (SDP Offer/Answer & ICE Candidates) qua kênh **WebSocket/Realtime** sẵn có, sau đó truyền âm thanh/hình ảnh trực tiếp qua **WebRTC P2P**. Cần cấu hình **STUN/TURN Server** (như Coturn/Metered) để cuộc gọi không bị rớt khi một bên dùng 4G và bên kia dùng Wi-Fi công ty/trường học.
- **Đổ chuông khi App tắt / ở nền:** Kết hợp **FCM High-Priority Data Message** (Android) và **VoIP Push / CallKit** (iOS) để đánh thức màn hình cuộc gọi đến tức thì.
- **Quản lý xung đột phần cứng (Audio/Camera Lifecycle):** Khi có cuộc gọi đến hoặc bắt đầu gọi, hệ thống phải tự động **tạm dừng (pause) `VideoPlayer` trên Feed** để nhường Audio Focus cho cuộc gọi, và giải phóng hoàn toàn Camera/Mic sau khi kết thúc để quay video đăng bài không bị lỗi thiết bị đang bận.

### 9. Kiến trúc Livestream Độ trễ Thấp (< 1s) & Kiểm duyệt AI Định kỳ
- **Tận dụng hạ tầng LiveKit WebRTC:** Thay vì dùng RTMP truyền thống có độ trễ 5–15 giây (làm người phát và người xem lệch nhịp trả lời bình luận), Echo dùng **SFU (Selective Forwarding Unit) của LiveKit** cho phép phát từ 1 chủ phòng tới hàng trăm người xem với **độ trễ < 1 giây**, đồng thời cho phép nâng cấp 1 người xem lên làm **Co-host** ngay lập tức bằng cách cấp lại quyền `canPublish: true` trong Token.
- **Kiểm duyệt AI Định kỳ trong lúc Live:** Không chờ người dùng báo cáo mới xử lý; một Worker nền lấy mẫu khung hình và âm thanh mỗi 15–30 giây gửi qua Gemini Flash để phát hiện và ngắt luồng vi phạm tức thì.

---

## 6. Lộ trình Thực hiện Đề xuất (8–10 Tuần)

| Giai đoạn | Thời gian | Mục tiêu chính | Kết quả đầu ra (Deliverable) |
| :--- | :--- | :--- | :--- |
| **Sprint 1: Thiết kế & Auth** | Tuần 1–2 | Chốt scope, wireframe Figma, thiết kế DB, dựng API/Supabase & Storage; làm **Đăng nhập Google, Đăng ký (ràng buộc chặt), OTP Gmail & Quên mật khẩu** | Tài liệu thiết kế, DB schema chạy được, luồng Auth & Email OTP hoàn chỉnh |
| **Sprint 2: Core Video Feed** | Tuần 3–4 | Xây dựng màn hình Feed (For You / Following), tích hợp Player, cử chỉ (double-tap, long-press), tối ưu Sliding Window Preload | Lướt xem danh sách video mẫu mượt mà, không tràn RAM |
| **Sprint 3: Tương tác, Profile, Chat & AI Text Guard** | Tuần 5–6 | Làm Like, Comment (Reply 1 cấp), Bookmark, Follow, Profile, Tìm kiếm, **Nhắn tin (Inbox + Chat 1-1 real-time)**, **Gọi thoại/Video Call (WebRTC)** và **AI Kiểm duyệt văn bản (< 200ms)** | Luồng tương tác, chat, gọi điện/video real-time & chặn nội dung vi phạm tức thì |
| **Sprint 4: Upload, Media & AI Video Guard** | Tuần 7–8 | Chọn/quay video, nén 720p, upload lên Storage, **AI Kiểm duyệt Key-frame song song (1–3s)**, phát hành Real-time lên Feed | Người dùng đăng video, qua AI duyệt nhanh và người khác thấy ngay lập tức |
| **Sprint 5: Tối ưu & Hoàn thiện** | Tuần 9–10 | Caching, xử lý lỗi mạng/loading skeleton, test trên máy thật, viết báo cáo | Bản build hoàn chỉnh (APK/IPA) & Tài liệu báo cáo |

---

## 7. Quản lý Rủi ro

1. **Rủi ro tràn bộ nhớ trên thiết bị Android tầm trung:**
   - *Cách xử lý:* Luôn test trực tiếp trên máy thật (không chỉ dùng Emulator), giới hạn số lượng controller sống cùng lúc và theo dõi Memory Profiler.
2. **Rủi ro hết băng thông Free Tier khi test:**
   - *Cách xử lý:* Trong quá trình code và test UI, chỉ dùng khoảng 5–10 video ngắn (10–15 giây, độ phân giải 720p). Cấu hình Cache HTTP/Disk để không tải lại video đã xem.
3. **Rủi ro trễ tiến độ do làm tính năng chỉnh sửa video quá phức tạp:**
   - *Cách xử lý:* Không tự viết bộ lọc/ghép nhạc bằng FFmpeg trên mobile ngay từ đầu; hãy hoàn thành luồng "Chọn video -> Cắt ngắn -> Upload" trước.
4. **Rủi ro trống nội dung ban đầu (Cold-Start) & Bản quyền video mẫu:**
   - *Cách xử lý:* Tạo sẵn 5–10 tài khoản mẫu (mỗi tài khoản 10–20 video) đánh dấu `is_seed_data = true`. Trong giai đoạn thử nghiệm nội bộ, nếu mượn video từ TikTok bắt buộc ghi rõ nguồn (`@tác_giả_gốc` + link) và gắn thông báo *"Phục vụ phát triển ứng dụng, phi thương mại"*; khi phát hành chính thức lên Store, xóa sạch dữ liệu sưu tầm và thay bằng video tự quay hoặc nguồn miễn phí bản quyền (Pexels/Pixabay/Mixkit) để không vi phạm chính sách App Store / Google Play.

---

## 8. Kiến nghị Phương án Tối ưu Nhất (Từ Đồ án đến Phát hành Chính thống)

Nếu mục tiêu của bạn vừa là **làm nhanh, mượt trong giai đoạn đồ án** vừa **dễ dàng nâng cấp để phát hành chính thống lên Google Play & App Store mà không phải đập đi xây lại**, đây là bộ công nghệ tối ưu nhất:

1. **Mobile App: Flutter (Dart)**
   - Viết **1 codebase duy nhất**, hiện tại xuất file `.apk` miễn phí cho Android; sau này chỉ cần mua tài khoản Google Play (\$25 một lần) và Apple Developer (\$99/năm) là build thẳng lên cả 2 chợ ứng dụng mà không cần viết lại app iOS.
2. **Database & Realtime: Supabase (PostgreSQL + Realtime) + Backend API mỏng (Node.js/NestJS hoặc Edge Functions)**
   - Dùng **PostgreSQL** ngay từ đầu giúp cấu trúc dữ liệu (Video, Chat, Call, Follow, Moderation) chuẩn mực, dễ mở rộng khi lên hàng trăm nghìn người dùng.
   - Phần gửi OTP qua Gmail (dùng template HTML), gọi AI kiểm duyệt và tạo token gọi điện đặt trong API mỏng giúp bảo mật API Key tuyệt đối.
3. **Lưu trữ & Phát Video: Cloudflare R2 + Bunny Stream (hoặc Cloudinary ở giai đoạn MVP)**
   - **Cloudflare R2** có lợi thế cực lớn khi phát hành chính thống là **miễn phí phí băng thông tải ra (Zero Egress Fee)**, giúp chi phí vận hành app video không bị đội lên khi có nhiều người xem.
4. **AI Kiểm duyệt & Gọi Video Call:**
   - **AI Moderation:** **Gemini Flash-Lite** (Text < 200ms) + **Gemini Flash** (Key-frames Video 1–3s).
   - **Voice/Video Call:** **LiveKit** hoặc **ZegoCloud** (cung cấp sẵn SDK Flutter + STUN/TURN ổn định, sau này có thể tự host LiveKit Server để tối ưu chi phí).
5. **Checklist bắt buộc để được duyệt lên App Store & Google Play (Chính sách UGC):**
   - Apple và Google kiểm duyệt rất khắt khe app mạng xã hội có nội dung người dùng tự đăng. Thiết kế hiện tại của bạn đã đáp ứng tốt các điều kiện lõi (AI kiểm duyệt, Báo cáo vi phạm, Chặn người dùng, Quyền riêng tư), khi phát hành chính thống chỉ cần bổ sung thêm:
     - Nút **"Xóa tài khoản vĩnh viễn" (Delete Account)** trong phần Cài đặt (quy định bắt buộc của cả Apple & Google).
     - Trang **Chính sách bảo mật (Privacy Policy)** và **Điều khoản sử dụng (Terms of Service)**.

---

## 9. Chiến lược Khác biệt hóa & Thu hút Người dùng (Cạnh tranh thông minh với TikTok)

TikTok đang dẫn đầu thị trường, nhưng chính quy mô khổng lồ và định hướng thương mại hóa của TikTok lại tạo ra nhiều **điểm nghẽn (Pain Points)** khiến người dùng mệt mỏi. Thay vì dàn trải sang **E-commerce / Mua sắm / Livestream bán hàng**, ứng dụng của bạn có thể thu hút và giữ chân người dùng bằng định vị: **"Nền tảng video ngắn Sạch — Đẹp — Đúng gu — Dựng video chuyên nghiệp ngay trong 1 app"**.

### A. Bảng đối chiếu Điểm yếu của TikTok & Lợi thế Khác biệt của App

| Vấn đề người dùng gặp trên TikTok | Giải pháp Khác biệt hóa của App bạn | Giá trị mang lại |
| :--- | :--- | :--- |
| **Quá tải quảng cáo & gắn giỏ hàng (Shop)** làm tụt cảm xúc khi xem | **100% Nội dung thuần túy (Zero Shopping/Ads spam)** | Trải nghiệm xem liền mạch, không bị làm phiền bởi video PR bán hàng |
| **Giao diện rối mắt**, quá nhiều icon/chữ đè lên video đẹp | **Bố cục Tối giản & Chế độ Xem Sạch (Clean / Zen Mode)** | Tôn vinh trọn vẹn hình ảnh/video đẹp; cho phép vuốt/chạm ẩn bớt overlay |
| **Nhiều bình luận độc hại, clip nhảm câu view** | **AI Kiểm duyệt Đa tầng Siêu tốc (< 200ms text / 1–3s video)** | Cộng đồng văn minh, an toàn cho cả người xem lẫn nhà sáng tạo |
| **Thuật toán hay bị "lệch gu"** hoặc lặp lại nội dung nhàm chán | **AI Gợi ý thông minh + Thanh chọn Chủ đề/Tâm trạng (Mood Chips)** | Người dùng vừa được AI tự hiểu gu, vừa chủ động chỉnh được nội dung muốn xem |
| **Phải qua app khác (CapCut) để chỉnh sửa** rồi mới quay lại đăng | **Studio Quay & Dựng All-in-One tích hợp sẵn** | Kéo được Creator giỏi về tạo nội dung đẹp ngay trên app |

### B. Phân tích 3 Vũ khí Cốt lõi để Thu hút & Giữ chân Người dùng

#### 1. Thuật toán AI Gợi ý Nội dung Thông minh & Cho phép Kiểm soát (Smart & Controllable Feed)
Người dùng ở lại app lâu hay không phụ thuộc 70% vào việc Feed có "cuốn" và đúng sở thích hay không. Thay vì chỉ xếp hạng theo thứ tự mới nhất hoặc đếm Like đơn thuần, AI gợi ý kết hợp:
- **Tín hiệu hành vi thực tế (Implicit Signals):**
  - **Tỷ lệ hoàn thành video (Completion Rate) & Xem lại (Re-watch):** Người dùng xem hết 100% hoặc xem lại 2 lần có trọng số cao hơn nhiều so với việc lướt qua sau 2 giây.
  - **Thời gian dừng xem (Watch Time)** và hành động **Lưu (Bookmark) / Chia sẻ vào Chat**.
  - **Tín hiệu tiêu cực:** Vuốt bỏ qua nhanh (< 1.5s) hoặc bấm *"Không quan tâm"* -> AI tự động giảm tần suất chủ đề/hashtag đó ngay lập tức.
- **Điểm khác biệt — Chủ động chọn Gu (Interactive Interest Chips):**
  - Ngay trên thanh trên cùng của Feed, cung cấp các thẻ chủ đề nhanh (*Công nghệ, Du lịch, Ẩm thực, Nhiếp ảnh, Âm nhạc, Học tập...*) hoặc nút *"Làm mới gu của bạn"*. Người dùng không bị "nhốt" trong bong bóng thuật toán cứng nhắc như TikTok.

#### 2. Bộ Công cụ Quay & Chỉnh sửa Video Chuyên nghiệp, Tiện lợi (All-in-One Creator Studio)
Muốn có nội dung hay để giữ người xem, trước hết phải **chiều lòng người sáng tạo (Creator)** bằng bộ công cụ tiện lợi mà không cần cài thêm app thứ ba:
- **Tiện ích khi Quay (Smart Camera):**
  - **Khung lưới bố cục (Grid 3x3) & Cân bằng đường chân trời:** Giúp người quay căn góc đẹp chuẩn nhiếp ảnh.
  - **Máy nhắc chữ (Teleprompter):** Hiển thị kịch bản chữ chạy mượt trên màn hình gần camera — cực kỳ hữu ích cho người làm vlog, review, chia sẻ kiến thức nói trôi chảy không bị vấp.
  - **Quay đa đoạn (Multi-clip) & Hẹn giờ:** Quay từng cảnh nhỏ, ghép nối liền mạch, chỉnh tốc độ (`0.5x`, `1x`, `2x`).
- **Tiện ích Hậu kỳ (Pro Editor dễ dùng):**
  - **Mẫu dựng 1 chạm (1-Tap Templates):** Chọn sẵn mẫu có nhịp cắt + chuyển cảnh + nhạc nền đồng bộ, chỉ cần chọn 3–5 clip/ảnh là tự động xuất ra video đẹp.
  - **Chỉnh màu điện ảnh (Cinematic LUTs & Filters):** Bộ lọc màu chuyên nghiệp (Film, Vintage, Vibrant, Vlog, B&W) + thanh chỉnh sáng, tương phản, độ nét.
  - **Phụ đề AI tự động (Auto-Captions tiếng Việt):** AI tự bóc tách giọng nói thành chữ chạy đẹp mắt (giúp người xem vẫn hiểu nội dung khi tắt tiếng ở nơi công cộng).
  - **Kho nhạc & Hiệu ứng chuyển cảnh:** Thư viện âm thanh phân loại theo tâm trạng (Chill, Sôi động, Cinematic).

> [!TIP]
> **Chiến lược triển khai khôn ngoan để không quá tải:** Không cần làm tất cả công cụ chỉnh sửa ngay tuần đầu. Hãy hoàn thiện **Quay đa đoạn + Grid + Bộ lọc màu (Color Filters) + Nhạc nền** trước; sau đó nâng cấp dần **Auto-Captions (AI)**, **Teleprompter** và **1-Tap Templates** ở các bản cập nhật tiếp theo.

#### 3. Trải nghiệm Hình ảnh Đẹp, Bố cục Tinh tế & Kết nối Bạn bè (Cinematic UX + Social Loop)
- **Ưu tiên chất lượng hiển thị (High-Bitrate 720p/1080p & Clean UI):** Thiết kế giao diện tối giản, font chữ sắc nét, hiệu ứng chuyển cảnh mượt mà; cho phép chạm giữ hoặc bật **Zen Mode** để ẩn toàn bộ nút bấm khi muốn ngắm trọn vẹn video phong cảnh/nghệ thuật.
- **Vòng lặp rủ bạn bè (Social Network Effect):** Nhờ tích hợp sẵn **Chia sẻ Video Card trực tiếp vào Chat 1-1** và **Gọi thoại / Video Call** mượt mà, người dùng có lý do kéo bạn bè thân thiết từ nền tảng khác sang cùng xem video và trò chuyện trong một không gian riêng tư, sạch sẽ hơn.

---

## 10. Phân tích Tâm lý Người dùng & Những Tính năng Cần Thêm để Tạo Sức hút

Để người dùng không chỉ tải app thử một lần rồi xóa, sản phẩm cần chạm đúng **6 động lực tâm lý cốt lõi** của cả **Người xem**, **Người sáng tạo (Creator)** và **Nhóm bạn bè**:

### A. Tâm lý Người xem (Viewers) — "Mở app là cuốn, xem là sướng"

| Động lực tâm lý | Nhu cầu thực tế của người dùng | Tính năng cần bổ sung vào App |
| :--- | :--- | :--- |
| **1. Thỏa mãn tức thì & Không rào cản (Zero Friction)** | Ghét bị ép đăng nhập/điền form dài ngay khi vừa mở app lần đầu | **Xem ngay không cần đăng nhập (Guest Feed):** Mở app là lướt xem được ngay; chỉ yêu cầu đăng nhập Google/Gmail khi bấm Like, Comment, Chat hoặc Đăng video |
| **2. Sợ bỏ lỡ & Tiếc nuối (Regret Aversion)** | Rất hay lỡ tay vuốt qua mất một video hay và bực mình vì không tìm lại được | **Lịch sử đã xem (Watch History):** Mục riêng trong Profile lưu lại các video đã lướt qua (cho phép xóa lịch sử bất kỳ lúc nào) |
| **3. Tâm lý "Lurker" & Nhu cầu lưu trữ cá nhân** | Nhiều người thích xem nhưng ngại bấm Like công khai, thích tự gom tài liệu hay | **Bộ sưu tập Lưu trữ theo thư mục (Bookmark Collections):** Cho phép phân loại video đã lưu thành từng thư mục riêng tư (*Công thức nấu ăn, Góc chill, Tips hay...*) |
| **4. Thư giãn thụ động (Passive Consumption)** | Muốn nghe review, kể chuyện, nhạc chill khi đang làm việc khác hoặc trước khi ngủ | **Chế độ Nghe nền (Background Audio / Sleep Timer):** Tùy chọn tiếp tục phát âm thanh khi tắt màn hình và hẹn giờ tự tắt |

### B. Tâm lý Người sáng tạo (Creators) — "Đăng lên là có người xem, không bị bỏ rơi"

- **5. Nỗi sợ "0 View" & Khát khao được công nhận (Validation):**
  - *Vấn đề trên TikTok:* Người mới đăng rất dễ bị chìm nghỉm 0–10 view nếu không có sẵn follower hoặc không chạy quảng cáo -> dễ nản và bỏ app.
  - *Cần thêm:* **Cơ chế "Không 0 View" (Guaranteed Initial Exposure)** — mọi video mới qua AI kiểm duyệt đều được hệ thống phân phối thử nghiệm tới tối thiểu **50–100 người dùng đúng gu** để creator mới có lượt xem và phản hồi thật ngay lập tức.
  - *Cần thêm:* **Phân tích hiệu quả (Creator Insights) & Huy hiệu (Gamification):** Cho xem biểu đồ giữ chân người xem (*giây thứ mấy bị lướt qua nhiều*) và trao huy hiệu nhỏ (*Tân binh nổi bật, Người kể chuyện...*) khi đạt mốc tương tác.
- **6. Tâm lý ngại bắt đầu vì bí ý tưởng:**
  - *Cần thêm:* **Trợ lý Ý tưởng & Hook AI:** Ngay trong màn hình quay, gợi ý nhanh chủ đề đang thịnh hành, câu mở đầu thu hút trong 3 giây đầu và bộ `#hashtag` phù hợp.

### C. Tâm lý Kết nối Bạn bè (Social Belonging) — "Rủ bạn qua dùng chung mỗi ngày"

- **7. Nhu cầu chia sẻ khoảnh khắc chung (Shared Experience):**
  - *Cần thêm:* **Xem chung (Watch Together):** Khi 2 người đang trong cuộc gọi hoặc phòng chat, có thể bấm *"Cùng xem"* để đồng bộ phát một video ngắn và cười/bình luận cùng nhau theo thời gian thực.
  - *Cần thêm:* **Chuỗi tương tác Bạn thân (Streak 🔥):** Khi 2 người nhắn tin hoặc gửi video cho nhau liên tục nhiều ngày sẽ hiện biểu tượng ngọn lửa đếm ngày, tạo thói quen mở app mỗi ngày một cách tự nhiên.

### D. Khảo sát Nỗi lo & Phàn nàn Lớn nhất trên các Nền tảng Hiện nay (TikTok, YouTube Shorts, Instagram Reels)

Qua phân tích phản hồi thực tế của người dùng trên các nền tảng video ngắn lớn hiện nay, có **5 nỗi lo và sự khó chịu lớn nhất** khiến người dùng xóa app hoặc tìm kiếm nền tảng thay thế:

1. **Hội chứng "Brain Rot" & Mất kiểm soát thời gian (Time Theft / Doomscrolling):**
   - *Tâm lý người dùng:* Cuộn liên tục không có điểm dừng khiến người dùng mất hàng giờ đồng hồ, mất ngủ, giảm khả năng tập trung, sau đó nảy sinh **cảm giác tội lỗi và mệt mỏi** ("fuzzy brain") và muốn xóa app để cai nghiện.
2. **Bị thuật toán "dắt mũi" vào vòng xoáy tiêu cực (Algorithmic Echo Chambers):**
   - *Tâm lý người dùng:* Chỉ cần lỡ dừng lại 3 giây ở một video buồn bã, gây tranh cãi hoặc giật gân (rage-bait), cả bảng tin sau đó bị ngập tràn nội dung tiêu cực tương tự mà người dùng không biết cách thoát ra.
3. **Bội thực nội dung câu view giả tạo & Rác AI (Clickbait / "Wait for the end" / AI Slop):**
   - *Tâm lý người dùng:* Cực kỳ bực bội với các video dàn dựng giả tạo, cố tình kéo dài câu giờ đến giây cuối mới lộ kết quả nhảm, hoặc video sao chép lặp đi lặp lại giữa TikTok – Reels – Shorts.
4. **Nỗi lo bị theo dõi ngầm & Xâm phạm quyền riêng tư (Privacy Anxiety):**
   - *Tâm lý người dùng:* Cảm giác bất an ("Big Brother") khi thấy app theo dõi quá sâu hành vi từng mili-giây, vị trí, danh bạ hoặc hiển thị nội dung trùng hợp đáng sợ với cuộc trò chuyện đời thực.
5. **Nỗi bức xúc của Creator về "Shadowban mù" & Áp lực kiệt sức (Burnout):**
   - *Tâm lý người sáng tạo:* Bị bóp tương tác âm thầm hoặc bị bot kiểm duyệt khóa video **mà không giải thích rõ lý do**, không có kênh khiếu nại minh bạch; đồng thời bị ép phải đăng bài liên tục mỗi ngày nếu không muốn bị tụt view.

### E. Giải pháp Biến Nỗi lo thành Lợi thế Cạnh tranh Bền vững

Thay vì dùng thủ thuật tâm lý gây nghiện ngắn hạn khiến người dùng ghét bỏ, app của bạn có thể **chiến thắng bằng sự minh bạch và tôn trọng người dùng**:

| Nỗi lo trên nền tảng cũ | Giải pháp Thiết kế trong App của bạn | Tác động Tâm lý Tích cực |
| :--- | :--- | :--- |
| **Mất kiểm soát thời gian, mất ngủ** | **Nhắc nghỉ thông minh (Healthy Scroll & Sleep Reminder):** Cho phép người dùng tự đặt giới hạn (ví dụ nhắc nhẹ sau 30 phút hoặc sau 23:00) | Tạo sự tin tưởng ("App này quan tâm sức khỏe mình"), giảm tỷ lệ xóa app vì tội lỗi |
| **Kẹt trong thuật toán tiêu cực** | **Nút "Làm mới Feed" (Reset Algorithm) + Thanh Chọn Gu (Mood Chips):** Xóa nhanh luồng gợi ý cũ chỉ với 1 chạm | Người dùng cảm thấy **mình làm chủ app**, không bị thuật toán thao túng |
| **Lo bị theo dõi ngầm** | **Bảng Quyền riêng tư Minh bạch (Privacy Control Center):** Bật/tắt chấm xanh Online, xóa lịch sử xem 1 chạm, tùy chọn tắt cá nhân hóa sâu | Giải tỏa nỗi lo lộ dữ liệu cá nhân, tăng mức độ an tâm khi sử dụng |
| **Creator bị Shadowban không rõ lý do** | **Kiểm duyệt AI Minh bạch + Khiếu nại (Appeal):** Nếu từ chối video phải ghi rõ lý do cụ thể (ở giây nào, vi phạm gì) và cho phép sửa/khiếu nại | Giữ chân Creator ở lại lâu dài vì cảm thấy được đối xử công bằng |

### F. Thứ tự ưu tiên bổ sung (Để vừa hút người dùng, vừa vừa sức triển khai)
1. **Làm ngay trong MVP:** Xem Feed không cần đăng nhập (Guest Mode), Lịch sử đã xem (Watch History), Cơ chế phân phối thử nghiệm "Không 0 View" cho video mới, Kiểm duyệt AI báo rõ lý do từ chối.
2. **Làm ở bản nâng cấp gần (Phase 1.5):** Bộ sưu tập Bookmark theo thư mục, Nút "Làm mới Feed" & Nhắc nghỉ thông minh (Sleep Reminder), Chuỗi Streak bạn bè trong Chat, Trợ lý gợi ý `#hashtag`/Hook AI, Creator Insights cơ bản, Phát Livestream 1-to-Many (LiveKit).
3. **Làm ở giai đoạn mở rộng (Phase 2):** Xem chung (Watch Together) trong Video Call, Chế độ Nghe nền, Huy hiệu Creator, Multi-guest Live 4 người.

### G. Phân tích Tâm lý Chi tiết Theo Từng Nhóm Đối tượng (User Segmentation)

Để sản phẩm giải quyết trúng nhu cầu của từng nhóm người dùng khác nhau trên thị trường, dưới đây là bảng phân tích sâu **Nhu cầu cốt lõi — Nỗi bức xúc lớn nhất — Giải pháp của Echo** cho 5 nhóm đối tượng trọng tâm:

1. **Nhóm 1 — Người xem Giải trí & Thụ động (Casual / Lurker Viewers):**
   - *Họ cần gì:* Mở app xem ngay không cần đăng ký rườm rà; nội dung vui vẻ/thư giãn hợp gu; hình ảnh sắc nét, không bị làm phiền.
   - *Họ không hài lòng điều gì:* Bị ép đăng nhập mới cho xem; ngập tràn video quảng cáo bán hàng/giỏ hàng; lướt vô thức dẫn đến mệt mỏi và mất ngủ.
   - *Echo giải quyết:* **Guest Mode** (xem ngay), **Zero Shopping Ads** (100% nội dung thuần túy), **Zen Mode** (ẩn bớt nút bấm) và **Nhắc nghỉ thông minh (Sleep Reminder)**.
2. **Nhóm 2 — Người xem Tìm kiếm Giá trị & Học hỏi (Intentional / Knowledge Seekers):**
   - *Họ cần gì:* Tìm đúng video review chân thực, mẹo hay, kiến thức ngắn; lưu trữ phân loại gọn gàng để xem lại; tìm lại được clip vừa lỡ tay vuốt qua.
   - *Họ không hài lòng điều gì:* Công cụ tìm kiếm kém, bình luận toàn spam; lướt qua mất video hay là không tìm lại được; video thiếu phụ đề khi xem ở nơi công cộng.
   - *Echo giải quyết:* **Watch History** (lịch sử đã xem), **Bookmark Collections** theo thư mục, **Search 4 tab**, **Interest Chips** chọn chủ đề chủ động và **Auto-Captions tiếng Việt**.
3. **Nhóm 3 — Nhà sáng tạo Nội dung Mới & Đang phát triển (Emerging Creators):**
   - *Họ cần gì:* Video đăng lên phải có người xem thật để có động lực; bộ công cụ quay/dựng tiện lợi ngay trong app; hiểu khán giả rời đi ở giây nào; môi trường bình luận văn minh.
   - *Họ không hài lòng điều gì:* Thuật toán ưu tiên người nổi tiếng khiến người mới bị "0 view"; bị khóa/bóp tương tác âm thầm không rõ lý do; bị công kích trong bình luận; phải chuyển qua app khác để dựng video.
   - *Echo giải quyết:* Cơ chế **"Không 0 View"** (phân phối thử nghiệm tới 50–100 người đúng gu), **AI Kiểm duyệt minh bạch + Khiếu nại**, **AI Text Guard** lọc bình luận độc hại và **Creator Studio All-in-One** (Grid, Teleprompter, Filters, Insights).
4. **Nhóm 4 — Người dùng Giao tiếp & Kết nối Bạn bè (Social Connectors):**
   - *Họ cần gì:* Thấy clip hay là gửi ngay cho bạn thân cùng xem và bình luận; gọi điện/video call mượt mà ngay trong app; biết bạn bè có đang rảnh để nhắn tin nhưng vẫn giữ được quyền riêng tư.
   - *Họ không hài lòng điều gì:* Gửi link video qua ứng dụng khác bị gián đoạn trải nghiệm; thiếu quyền ẩn trạng thái hoạt động khi muốn ở một mình.
   - *Echo giải quyết:* Chia sẻ **Video Card** thẳng vào Chat 1-1, **Voice/Video Call PiP**, **Xem chung (Watch Together)**, **Chuỗi Streak 🔥** và công tắc **Bật/Tắt chấm xanh Online**.
5. **Nhóm 5 — Người phát Trực tiếp & Khán giả Tương tác (Live Streamers & Superfans):**
   - *Họ cần gì:* Giao lưu trực tiếp với độ trễ cực thấp (< 1 giây) để đọc và phản hồi câu hỏi ngay tức thì; mời bạn bè/fan lên trò chuyện đồng phát; không gian phòng Live sạch sẽ.
   - *Họ không hài lòng điều gì:* Độ trễ Live cao (nói xong 10 giây sau người xem mới nghe); khung chat trôi nhanh làm lỡ câu hỏi hay; bị tài khoản ảo vào phá/spam.
   - *Echo giải quyết:* **LiveKit WebRTC Low-Latency (< 1s)**, **Ghim bình luận**, **Co-host giao lưu**, **AI Text Guard** lọc Live Chat và **Periodic Live AI Guard** bảo vệ phòng Live tự động.

---

## 11. Danh mục Toàn bộ Phần mềm, Công cụ & Thư viện Cần Sử dụng

Dựa trên toàn bộ các tính năng đã thiết kế (Mobile đa nền tảng, Online 100%, Google Sign-In, OTP Gmail, Video Feed HLS, Quay/Nén/Tải video, Chat Real-time, Chấm xanh Online, Gọi thoại/Video Call, AI Kiểm duyệt siêu tốc), dưới đây là bộ công cụ đầy đủ cần cài đặt và sử dụng:

### A. Phần mềm Cài trên Máy tính (Development & Design Tools)

| Nhóm | Tên Phần mềm / Công cụ | Mục đích sử dụng | Chi phí |
| :--- | :--- | :--- | :--- |
| **Thiết kế UI/UX** | **Figma** | Vẽ Wireframe, Mockup giao diện (Feed, Chat, Call, Auth, Share Sheet) | Miễn phí |
| **IDE & Code** | **Visual Studio Code** (hoặc **Cursor**) | Viết code Flutter/Dart và Backend API | Miễn phí |
| **Build Android** | **Android Studio + Android SDK + JDK 17** | Cung cấp trình biên dịch Android, Android Emulator và xuất file `.apk` | Miễn phí |
| **Build iOS** *(tùy chọn)* | **Xcode + CocoaPods** *(chỉ chạy trên macOS)* | Cài thử lên iPhone cá nhân hoặc xuất `.ipa` lên App Store sau này | Miễn phí |
| **Quản lý Code** | **Git + GitHub** (hoặc GitLab) | Lưu trữ mã nguồn, quản lý phiên bản, làm việc nhóm | Miễn phí |
| **Kiểm thử API & DB** | **Postman** (hoặc **Insomnia**) | Test các API Đăng ký, OTP, Chat, AI Moderation trước khi ghép vào App | Miễn phí |
| **Quản lý CSDL** | **Supabase Studio** (Web) hoặc **DBeaver** | Tạo bảng, viết SQL, kiểm tra dữ liệu PostgreSQL | Miễn phí |
| **Xử lý Media Local/Server** | **FFmpeg** | Cắt key-frame gửi AI kiểm duyệt, chuyển đổi video sang HLS (`.m3u8`) | Miễn phí (Open-source) |
| **Containerization** *(tùy chọn)* | **Docker Desktop** | Đóng gói Backend + FFmpeg đồng nhất khi deploy lên server | Miễn phí |

### B. Bộ SDK & Thư viện Mobile (Flutter Packages — Theo từng Chức năng)

- **Nền tảng cốt lõi:** **Flutter SDK** + **Dart SDK**
- **Quản lý trạng thái & Điều hướng:**
  - `flutter_riverpod` (hoặc `flutter_bloc`): Quản lý state mượt mà cho Feed, Chat, Auth.
  - `go_router`: Điều hướng màn hình & hỗ trợ **Deep-link** khi bấm vào thông báo.
- **Xác thực, Google Sign-In & Bảo mật:**
  - `google_sign_in`: Đăng nhập nhanh bằng tài khoản Google.
  - `supabase_flutter`: Kết nối Database, Auth, Realtime Chat và Presence (chấm xanh Online).
  - `flutter_secure_storage`: Lưu trữ JWT Access/Refresh Token an toàn trên thiết bị.
- **Video Feed, Preload & Caching:**
  - `video_player` (hoặc `media_kit`): Phát video HLS/MP4 mượt mà.
  - `flutter_cache_manager` + `cached_network_image`: Lưu đệm video đã xem và ảnh thumbnail/avatar.
- **Quay, Chỉnh sửa, Nén & Tải Video về máy:**
  - `camera` + `image_picker`: Quay video trực tiếp (chuyển cam, flash) hoặc chọn từ thư viện.
  - `video_compress`: Nén video về chuẩn 720p trước khi upload lên server.
  - `video_trimmer` / `ffmpeg_kit_flutter`: Cắt đoạn video (Trim), áp bộ lọc màu, ghép nhạc nền.
  - `dio`: Upload/Download file video kèm hiển thị thanh tiến trình `%`.
  - `gal` (hoặc `saver_gallery`): Lưu file video `.mp4` tải về trực tiếp vào Thư viện ảnh/video của điện thoại.
- **Gọi thoại & Gọi Video (Voice & Video Call):**
  - `livekit_client` hoặc `zego_uikit_prebuilt_call` (hoặc `flutter_webrtc` nếu tự dựng Signaling): Xử lý cuộc gọi thoại & video call 1-1.
  - `flutter_callkit_incoming`: Hiển thị màn hình đổ chuông cuộc gọi đến khi app đang tắt/ở nền.
- **Thông báo & Hiệu ứng UI:**
  - `firebase_core` + `firebase_messaging`: Nhận **Push Notification (FCM)** cho tin nhắn, bình luận, kết quả AI duyệt bài.
  - `lottie` (hiệu ứng tim bay, loading), `shimmer` (Skeleton loading), `flutter_svg`.

### C. Dịch vụ Backend, AI, Email & Hạ tầng Đám mây (Cloud Services)

| Hạng mục | Phần mềm / Dịch vụ đề xuất | Vai trò trong hệ thống | Gói miễn phí (Free Tier) |
| :--- | :--- | :--- | :--- |
| **Database & Realtime** | **Supabase** (PostgreSQL + Realtime + Presence) | Lưu toàn bộ dữ liệu, đồng bộ Chat/Comment real-time và chấm xanh Online | Có (500MB DB, đủ làm đồ án) |
| **API Server mỏng** | **Node.js (v20+) + NestJS / Express** | Xử lý gửi OTP Gmail, gọi AI Gate, kiểm tra validation server & cấp token Call | Self-host hoặc **Render / Railway** |
| **Gửi OTP qua Gmail** | **Nodemailer + Gmail SMTP** *(đồ án)* / **Resend** *(chính thống)* | Gửi mẫu HTML `email_otp_template.html` về Gmail người dùng | Miễn phí (Gmail: 500 mail/ngày; Resend: 3.000 mail/tháng) |
| **AI Kiểm duyệt Nội dung** | **Google Gemini API** (`Flash-Lite` & `Flash`) hoặc **OpenAI Moderation** | Kiểm duyệt văn bản (< 200ms) và Key-frames Video + Âm thanh (1–3s) | Có Free Tier (Google AI Studio) |
| **Lưu trữ & Stream Video** | **Cloudflare R2** + **Bunny Stream** (hoặc **Cloudinary**) | Lưu file video, transcode HLS (`.m3u8`), CDN phát nhanh toàn cầu | Cloudflare R2: 10GB free, **0đ phí băng thông tải ra** |
| **Hạ tầng Voice/Video Call** | **LiveKit Cloud** hoặc **ZegoCloud** (kèm STUN/TURN) | Truyền tải âm thanh/hình ảnh ổn định qua 4G/Wi-Fi khác mạng | Có Free Tier (10.000 phút/tháng) |
| **Thông báo Đẩy** | **Firebase Cloud Messaging (FCM)** | Đẩy thông báo tin nhắn, bình luận, cuộc gọi đến về điện thoại | Miễn phí không giới hạn |

### D. Thiết bị Kiểm thử & Công cụ Phát hành Chính thống

- **Kiểm thử bắt buộc:** Tối thiểu **1–2 điện thoại Android thật** (để test Camera, Mic, Call 4G/Wi-Fi, đo RAM khi lướt Feed — vì máy ảo Emulator không mô phỏng chuẩn hiệu năng phát video và gọi điện).
- **Phát hành chính thống (Giai đoạn sau):**
  - **Google Play Console** (\$25 phí mở tài khoản 1 lần duy nhất) để phát hành bản Android chính thức.
  - **Apple Developer Program** (\$99/năm) để phát hành bản iOS lên App Store & TestFlight.
  - **Fastlane / Codemagic (CI/CD):** Tự động hóa quá trình build `.apk`/`.aab`/`.ipa` và đẩy lên Store.

---

## 12. Kiểm toán Kỹ thuật, Bảo mật Nâng cao & Kiến trúc Mã nguồn

Để đảm bảo hệ thống không gặp lỗi ngớ ngẩn khi chạy thực tế với nhiều người dùng online cùng lúc, cần áp dụng 4 lớp kiểm toán kỹ thuật sau:

### A. Bảo mật Dữ liệu & Chống Lạm dụng (Security & Cost Control)
1. **Phân quyền ở tầng Database (PostgreSQL Row-Level Security — RLS):**
   - Bắt buộc bật RLS trên Supabase: Người dùng chỉ được đọc `VIDEOS` có `moderation_status = 'approved'` (trừ chủ sở hữu được xem trạng thái `pending`/`rejected` của chính mình).
   - Chỉ thành viên có mặt trong `CONVERSATION_PARTICIPANTS` mới được đọc/ghi `MESSAGES` và `CALL_LOGS` của cuộc trò chuyện đó.
2. **Upload Video trực tiếp qua Presigned URL:**
   - Không đẩy file video nặng 50MB đi qua API Server Node.js (gây nghẽn RAM/CPU server). Thay vào đó, API chỉ cấp **Presigned Upload URL** (hiệu lực 5 phút) để Mobile App đẩy thẳng lên **Cloudflare R2 / Storage**, sau đó mới báo API kích hoạt AI kiểm duyệt.
3. **Liên kết Tài khoản An toàn (Account Linking):**
   - Nếu người dùng đã đăng ký bằng *Gmail + Mật khẩu* (và đã xác thực OTP `is_verified = true`), sau đó bấm *Đăng nhập bằng Google* với cùng Gmail đó -> Hệ thống tự động gộp vào cùng `user_id` thay vì tạo 2 tài khoản trùng lặp.
4. **Giới hạn Tần suất (Rate Limiting) để Chống Spam & Cháy Ví API:**
   - Giới hạn tối đa: `3 OTP / giờ / email`, `20 bình luận / phút / user`, `5–10 video upload / ngày / user` (ở gói miễn phí) để tránh bị spam làm hết quota Gemini AI và băng thông.

### B. Xử lý Các Tình huống Thực tế trên Mobile (Edge Cases)
- **Phân quyền Thiết bị Đúng lúc (Just-in-time Permissions):**
  - Chỉ xin quyền **Camera & Micro** khi bấm vào màn hình Quay video hoặc Gọi điện; chỉ xin quyền **Lưu trữ** khi bấm Tải video về máy (lưu ý tách biệt `READ_MEDIA_VIDEO` trên Android 13+ và `WRITE_EXTERNAL_STORAGE` trên Android 12 trở xuống).
  - Nếu người dùng bấm *"Từ chối vĩnh viễn"*, hiển thị hộp thoại hướng dẫn mở thẳng **Cài đặt ứng dụng (App Settings)** thay vì im lặng không phản hồi.
- **Chuyển đổi mượt khi Mạng yếu trong lúc Gọi Video:**
  - Nếu băng thông 4G tụt mạnh trong cuộc gọi Video Call, tự động hạ độ phân giải camera hoặc gợi ý chuyển sang **Chỉ nghe tiếng (Audio-only)** để cuộc gọi không bị rớt.
- **Ngăn rò rỉ Tài nguyên khi Chuyển màn hình:**
  - Luôn hủy (cancel) các request API/Upload hoặc đóng stream `RealtimeChannel` trong hàm `dispose()` khi người dùng thoát phòng chat hoặc rời màn hình.

### C. Cấu trúc Thư mục Code Đề xuất (Flutter Feature-First Clean Architecture)

```text
lib/
├── core/
│   ├── constants/        # Màu sắc, font, API endpoints, regex validation
│   ├── network/          # Dio client, JWT interceptor, xử lý lỗi mạng
│   ├── services/         # AI/Realtime/FCM/Notification/Cache services
│   └── widgets/          # Nút bấm, Skeleton loading, Avatar + Chấm xanh Online
├── features/
│   ├── auth/             # Login (Google + Email), Register (Strict rules), OTP Gmail
│   ├── feed/             # For You / Following, VideoPlayer, Sliding Window Preload
│   ├── interaction/      # Like, Comment (AI Guard), Share Bottom Sheet, Download
│   ├── creation/         # Camera, Grid, Teleprompter, Filter, Compress, Upload
│   ├── chat/             # Inbox, Phòng chat 1-1 real-time, Call (Voice/Video), Streak
│   ├── profile/          # Hồ sơ, Watch History, Bookmarks, Cài đặt Quyền riêng tư
│   └── search/           # Tìm kiếm Video / Người dùng / Hashtag
└── main.dart             # Khởi tạo Riverpod, GoRouter, FCM, Theme
```

### D. Danh sách Kiểm thử Nghiệm thu (QA Checklist trước khi Demo / Phát hành)
- [ ] **Auth:** Đăng ký thiếu 1 ký tự đặc biệt ở mật khẩu -> Chặn đúng; OTP hết hạn 5 phút -> Báo lỗi; Google Sign-In vào thẳng không cần OTP.
- [ ] **Feed & RAM:** Lướt liên tục 50 video trên máy Android tầm trung -> App không giật lag, không crash OOM, tự tạm dừng khi ẩn app.
- [ ] **AI Moderation & Real-time:** Đăng bình luận/tin nhắn thô tục -> Bị từ chối trong < 300ms; đăng bình luận sạch -> Máy khác thấy ngay lập tức không cần F5; đăng video nhạy cảm -> AI từ chối trong 1–3s kèm lý do.
- [ ] **Chat & Call:** Tắt *"Hiển thị trạng thái hoạt động"* -> Máy khác không thấy chấm xanh; gọi Video Call giữa 1 máy 4G và 1 máy Wi-Fi -> Kết nối thành công, `VideoPlayer` trên Feed tự tạm dừng khi có cuộc gọi đến.
- [ ] **Download & Share:** Bấm chia sẻ vào phòng chat -> Gửi được Video Card; bấm chia sẻ nền tảng ngoài -> Hiện thông báo đang hoàn thiện; bấm Tải về máy -> Video lưu vào Thư viện máy thành công.
