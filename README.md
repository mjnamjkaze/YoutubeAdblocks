# YouTube AdBlocks (Chrome MV3)

Extension Chrome **Manifest V3** chặn quảng cáo trên **YouTube** (3 lớp + chống anti-adblock) và **các trang web khác** (gồm cả báo/website Việt Nam) nhờ bộ lọc biên dịch sẵn từ **Peter Lowe**, **EasyList** và **ABPVN**.

## Tính năng chính

- **Chặn quảng cáo YouTube (mặc định BẬT)**:
  - **Lớp 1 — DNR tĩnh & chuyển hướng `noop.js`**: Chặn tracking/quảng cáo (`/pagead/`, `/api/stats/ads`, `/get_midroll_info`, `/ptracking`, `/youtubei/v1/player/ad_break`, `doubleclick.net`…) và chuyển hướng các script kiểm tra quảng cáo (`adsbygoogle.js`, `gpt.js`, `ima3.js`) về stub rỗng vô hại.
  - **Lớp 2 — Cắt JSON tại `world: "MAIN"` (`document_start`)**: Dọn `adPlacements`, `playerAds`, `adSlots`, `adSlotRenderer`, thẻ tài trợ và hộp thoại `enforcementMessageViewModel` / `adBlockMessageViewModel` (kể cả trong `openPopupAction`) trước khi trình phát đọc.
  - **Lớp 3 — Bảo vệ trình phát (SPA & SSAI)**: Tự bấm nút Skip, tạm tắt tiếng + tua hết quảng cáo không nút Skip, xử lý quảng cáo khâu luồng máy chủ (SSAI/SSAP), gỡ hộp thoại chống chặn quảng cáo nếu lọt lưới và khôi phục nguyên trạng âm lượng + tốc độ phát của người dùng.
- **Chặn quảng cáo các trang web khác (mặc định BẬT)**:
  - Tích hợp sẵn bộ lọc tĩnh **Peter Lowe + EasyList + ABPVN** biên dịch sang `declarativeNetRequest` (`web-ads.json`, `vn-ads.json`, tổng **54.287 domain** gói trong dưới 3.000 rule — rất nhẹ so với giới hạn 30.000 rule của Chrome MV3).
  - Kèm CSS ẩn khung quảng cáo rỗng phổ biến (`adsbygoogle`, `div-gpt-ad`, `admicro`, `eclick.vn`, `taboola`, `outbrain`…) và tự gỡ ngay khi tắt.
- **Tùy chọn bật/tắt linh hoạt trong Popup**:
  - Công tắc tổng (mặc định **BẬT**).
  - Tắt/bật riêng **Quảng cáo YouTube** và **Các trang web khác** (cả hai mặc định **BẬT**).
  - Nút **Tạm tắt trang này / Bật lại** cho riêng domain đang mở (dùng dynamic rule `allowAllRequests` ưu tiên cao).
  - Thống kê số quảng cáo đã chặn theo ngày / tổng cộng + nút đặt lại thống kê.

## Quyền sử dụng

- `storage`: Lưu trạng thái bật/tắt và thống kê cục bộ trên máy.
- `declarativeNetRequest`: Áp dụng bộ lọc chặn quảng cáo gốc của trình duyệt và tạm tắt riêng từng trang.
- `activeTab`: Đọc domain của tab đang mở *chỉ khi bạn bấm vào icon extension* để hiện nút tạm tắt trang đó.
- `host_permissions` (`<all_urls>`): Cần thiết để chặn và ẩn khung quảng cáo trên các trang web ngoài YouTube.

## Hướng dẫn cài đặt (Load unpacked)

1. Vào trang [**Releases**](https://github.com/mjnamjkaze/YoutubeAdblocks/releases) và tải file `YoutubeAdblocks-<version>.zip` mới nhất.
2. Giải nén file ZIP ra một thư mục cố định trên máy (nơi chứa `manifest.json`).
3. Mở Chrome và truy cập `chrome://extensions/`.
4. Bật **Developer mode** (Chế độ dành cho nhà phát triển) ở góc trên bên phải.
5. Bấm **Load unpacked** (Tải tiện ích đã giải nén) và chọn thư mục vừa giải nén.

## Cập nhật bộ lọc & Build từ mã nguồn

Yêu cầu Node.js >= 20:

```bash
npm install
npm run update-filters   # Tải mới và biên dịch lại Peter Lowe, EasyList, ABPVN
npm run typecheck
npm test
npm run pack             # Xuất dist/ và YoutubeAdblocks-<version>.zip
```

## Giấy phép & Ghi công

Mã nguồn extension phát hành theo giấy phép [MIT](LICENSE). Các bộ lọc bên thứ ba được ghi công chi tiết tại [THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md).
