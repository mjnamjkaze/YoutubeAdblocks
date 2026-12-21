# Third-Party Filter List Attributions

Bộ lọc chặn quảng cáo web tích hợp sẵn trong `public/rules/web-ads.json` và `public/rules/vn-ads.json` được biên dịch sang định dạng Chrome MV3 `declarativeNetRequest` từ các nguồn mã nguồn mở sau:

1. **Peter Lowe's Ad and Tracking Server List**
   - Nguồn: https://pgl.yoyo.org/adservers/
   - Tác giả: Peter Lowe
   - Mục đích: Chặn domain quảng cáo và tracking phổ biến toàn cầu.

2. **EasyList**
   - Nguồn: https://easylist.to/ (`https://github.com/easylist/easylist`)
   - Giấy phép: Dual-licensed dưới **GNU General Public License v3.0 (GPL-3.0)** và **Creative Commons Attribution-ShareAlike 3.0 Unported (CC BY-SA 3.0)**.
   - Mục đích: Bộ lọc quảng cáo quốc tế tiêu chuẩn.

3. **ABPVN List**
   - Nguồn: https://abpvn.com/ (`https://github.com/abpvn/abpvn`)
   - Giấy phép: **GNU General Public License v3.0 (GPL-3.0)**.
   - Mục đích: Bộ lọc quảng cáo chuyên biệt cho các trang báo và website Việt Nam.

Để cập nhật lại dữ liệu bộ lọc mới nhất vào thư mục `public/rules/`, chạy:

```bash
npm run update-filters
```
