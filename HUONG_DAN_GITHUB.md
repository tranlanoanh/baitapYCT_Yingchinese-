# Hướng dẫn đưa game YCT lên GitHub

Mỗi cấp độ là một thư mục (ví dụ `YCT2/`), trong đó có:
- `index.html` (khoảng 340 KB): file game chính, GitHub mở xem được.
- `data/`: ảnh 3D và âm thanh, chia thành các file nhỏ hơn 1 MB. **Luôn giữ `data/` nằm cạnh `index.html`.**

## Tải lên GitHub (trên trình duyệt)
1. Giải nén file zip (ví dụ `YCT2_GitHub.zip`), sẽ có thư mục `YCT2`.
2. Vào kho (repository) trên GitHub, bấm **Add file → Upload files**.
3. Kéo **cả thư mục `YCT2`** (không phải từng file) vào ô tải lên, rồi bấm **Commit changes**.
   Mỗi thư mục có dưới 20 file nên tải một lần là đủ.

## Bật GitHub Pages để học sinh chơi qua đường link
1. Trong kho: **Settings → Pages**.
2. Mục *Build and deployment*: Source = **Deploy from a branch**, Branch = **main**, thư mục **/(root)**, bấm **Save**.
3. Sau 1–2 phút, link game sẽ là:
   `https://<tên-tài-khoản>.github.io/<tên-kho>/YCT2/`
   Gửi link này cho học sinh; mở được trên máy tính, máy tính bảng, điện thoại.

Lưu ý: GitHub Pages miễn phí yêu cầu kho để chế độ **Public**.

## Dùng không cần mạng
Giải nén thư mục rồi mở `index.html` trực tiếp cũng chạy đầy đủ (ảnh 3D, âm thanh, lưu kết quả, tạo ảnh báo cáo). Bản một-file cũ trong `YCT2_NangCap/` vẫn giữ làm bản dự phòng.

Kết quả học tập lưu trên từng thiết bị/trình duyệt, không gửi lên GitHub.
