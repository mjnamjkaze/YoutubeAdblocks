# YouTube AdBlocks (Chrome MV3)

Extension Chrome **Manifest V3** chặn quảng cáo trên YouTube theo kiến trúc **3 lớp** nhẹ, ổn định, bảo toàn nguyên vẹn chất lượng phát, âm lượng, tốc độ phát và phụ đề của video.

## Tính năng chính

- **Lớp 1 — Chặn mạng tĩnh (`declarativeNetRequest`)**: Chặn sớm các đường dẫn tracking và phân phối quảng cáo (`/pagead/`, `/api/stats/ads`, `/get_midroll_info`, `/ptracking`, `/youtubei/v1/player/ad_break`, `doubleclick.net`…) với phạm vi chỉ kích hoạt từ YouTube.
- **Lớp 2 — Cắt dữ liệu quảng cáo tại `world: "MAIN"` (`document_start`)**: Dọn `adPlacements`, `playerAds`, `adSlots`, `adSlotRenderer`, thẻ được tài trợ và hộp thoại chống chặn quảng cáo khỏi `ytInitialPlayerResponse`, `ytInitialData`, `JSON.parse`, `Response.json`, `fetch` và `XMLHttpRequest` trước khi trình phát đọc.
- **Lớp 3 — Bảo vệ trình phát (SPA & SSAI)**: Theo dõi sự kiện điều hướng SPA của YouTube (`yt-navigate-finish`) và `MutationObserver` hẹp trên `#movie_player` để xử lý quảng cáo tải động:
  - Tự động bấm nút **Bỏ qua / Skip** ngay khi nút xuất hiện.
  - Quảng cáo không có nút Skip: tạm tắt tiếng và tua hết đoạn quảng cáo.
  - Quảng cáo khâu luồng từ máy chủ (SSAI/SSAP): dò độ dài quảng cáo qua `getStatsForNerds()` + `getProgressState()` để tua đúng đoạn quảng cáo, không làm hỏng tiến độ video chính.
  - Luôn lưu và khôi phục đúng trạng thái tắt tiếng và tốc độ phát của người dùng khi hết quảng cáo.
- **Popup điều khiển & thống kê**: Bật/tắt extension ngay lập tức trên mọi tab YouTube và xem số quảng cáo đã chặn theo ngày / tổng cộng.
- **Quyền tối thiểu**: Chỉ yêu cầu `storage`, `declarativeNetRequest` và quyền host `*://*.youtube.com/*`.

## Hướng dẫn cài đặt (Load unpacked)

1. Vào trang [**Releases**](https://github.com/mjnamjkaze/YoutubeAdblocks/releases) và tải file `YoutubeAdblocks-<version>.zip` mới nhất.
2. Giải nén file ZIP ra một thư mục cố định trên máy (nơi chứa `manifest.json`).
3. Mở Chrome và truy cập `chrome://extensions/`.
4. Bật **Developer mode** (Chế độ dành cho nhà phát triển) ở góc trên bên phải.
5. Bấm **Load unpacked** (Tải tiện ích đã giải nén) và chọn thư mục vừa giải nén.

## Phát triển & Build từ mã nguồn

Yêu cầu Node.js >= 20:

```bash
npm install
npm run typecheck
npm test
npm run pack
```

- Thư mục đầu ra để load vào Chrome: `dist/`
- File đóng gói phát hành: `YoutubeAdblocks-<version>.zip`

## Giấy phép

Phát hành theo giấy phép [MIT](LICENSE). Kiến trúc được tham khảo ý tưởng tổng quan từ các giải pháp chặn nội dung Manifest V3 (DNR + `world: "MAIN"` script injection + SSAP handling) và tự viết lại hoàn toàn bằng TypeScript.
