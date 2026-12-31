# Dựng máy chủ riêng cho note 287

Máy chủ giữ một bản của ghi chú và chuyển thay đổi giữa các máy của bạn. Nó không mở ra Internet: chỉ thiết bị đăng nhập **cùng tài khoản Tailscale** với bạn mới vào được.

## Cần có

- Một VPS Debian 12 trở lên hoặc Ubuntu 22.04 trở lên, 1 CPU, 1 GB RAM, ổ đĩa 20 GB. Nhà cung cấp nào cũng được.
- Tài khoản [Tailscale](https://login.tailscale.com/start), miễn phí. Cài Tailscale trên điện thoại và máy tính, đăng nhập cùng một tài khoản.

## Các bước

1. **Bật HTTPS.** Mở [trang DNS của Tailscale](https://login.tailscale.com/admin/dns), bật **MagicDNS**, rồi bật **HTTPS Certificates**.

2. **Lấy mã.** Mở [trang Keys](https://login.tailscale.com/admin/settings/keys), bấm **Generate auth key**, để nguyên mọi lựa chọn. Chép mã, nó chỉ dùng được một lần.

3. **Thuê VPS và dán.** Lúc tạo VPS, tìm ô **User data** (có nơi gọi là Cloud-init hoặc Startup script), dán đoạn này và thay mã của bạn vào:

   ```sh
   #!/bin/sh
   export TAILSCALE_KEY=tskey-auth-THAY-MÃ-VÀO-ĐÂY
   curl -fsSL https://get.docker.com | sh
   docker run --rm ghcr.io/nguyen2887/note:stable-ops install | sh
   ```

   Đã có VPS rồi, hoặc không thấy ô đó: đăng nhập bằng `ssh`, gõ `sudo -i`, rồi dán ba dòng cuối.

4. **Tắt hết hạn.** Đợi khoảng 5 phút, máy tên `note` hiện ra trong [danh sách máy](https://login.tailscale.com/admin/machines). Bấm **•••** ở máy đó, chọn **Disable key expiry**. Bỏ qua bước này thì sau 180 ngày máy chủ tự rời Tailscale và bạn không vào được nữa.

5. **Nối app.** Trong danh sách máy, chép tên đầy đủ của máy `note`, dạng `note.ten-gi-do.ts.net`. Trong app, vào **Cài đặt → Nối máy chủ** và điền vào. Làm vậy trên từng máy.

## Không được thì xem

Đăng nhập VPS bằng `ssh`, gõ `sudo note`. Nó khám máy và nói còn thiếu gì. Chạy lại đoạn cài ở bước 3 cũng được, không mất dữ liệu.

- **Không thấy máy `note` trong danh sách:** mã đã dùng rồi hoặc hết hạn. Lấy mã mới, chạy lại bước 3 bằng `ssh`. Muốn xem lúc cài đã nói gì: `sudo cat /var/log/cloud-init-output.log`.
- **App báo không tới được địa chỉ:** xem Tailscale trên máy đang cầm đã bật chưa.
- **App báo máy chủ chưa cho máy này vào:** Tailscale trên máy đó đang đăng nhập tài khoản khác.

## Nên biết

- Máy chủ tự cập nhật ban đêm, bản mới hỏng thì tự quay lại bản cũ.
- Máy chủ tự sao lưu mỗi giờ, nhưng **bản sao nằm ngay trên VPS**. Bật snapshot của nhà cung cấp, hoặc thỉnh thoảng tải **Bản sao lưu** trong Cài đặt của app, để mất VPS vẫn còn ghi chú.
- Người quản lý VPS và nhà cung cấp về nguyên tắc đọc được dữ liệu trên đó.
- Địa chỉ dạng `ten-gi-do.ts.net` của bạn xuất hiện trong danh sách chứng chỉ công khai khi bật HTTPS. Người khác thấy tên, không vào được.
