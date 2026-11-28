# 👑 Thiệp chúc mừng Ngày Quốc tế Nam giới 19/11

Một tấm thiệp tương tác gói gọn trong một file HTML: mở hộp quà, đọc lời chúc, quay voucher và lưu ảnh kỷ niệm.

📄 File: [`men_day.html`](men_day.html)

## ✨ Tính năng

- 🎁 **Hộp quà**: bấm mở để xem lời chúc, kèm pháo hoa và âm thanh.
- 💌 **4 mẫu người nhận**, mỗi mẫu có 3 lời chúc:
  - 💙 Anh yêu / Chồng yêu
  - 🍻 Hội anh em đồng nghiệp
  - 🏡 Bố kính yêu
  - 🚀 Sếp tuyệt vời
- ✏️ **Tùy chỉnh**: đổi tên người nhận, người gửi và sửa trực tiếp lời chúc.
- 🎡 **Vòng quay voucher** với 8 phần quà, ví dụ "Miễn rửa bát 1 tuần" hay "1 Bữa tối lãng mạn".
- 📸 **Khung ảnh polaroid**: tải ảnh từ máy hoặc dán link ảnh, kèm chú thích.
- 🎵 **Nhạc**: giai điệu nền tạo bằng Tone.js và nút "Nghe bài hát" mở YouTube.
- 📋 **Sao chép** lời chúc hoặc link thiệp.

## 🚀 Cách dùng

1. Tải repo về và mở `men_day.html` bằng trình duyệt (cần có mạng để tải thư viện).
2. Trang mở ở chế độ xem thiệp. Bấm **Quay lại chỉnh sửa** để đổi mẫu, tên, lời chúc và ảnh.
3. Bấm **Xem thiệp hoàn chỉnh** khi đã chỉnh xong.

### Đổi tên người nhận bằng link

| Phần đuôi link | Kết quả |
| --- | --- |
| `men_day.html#xem` | Mở thiệp với tên mặc định |
| `men_day.html#Minh` | Mở thiệp với người nhận là "Minh" (dưới 30 ký tự) |

## ⚠️ Lưu ý

- Các chỉnh sửa **không được lưu**: tải lại trang là mất.
- Nút **Copy link gửi ngay** luôn tạo link đuôi `#xem`, không kèm tên, lời chúc hay ảnh bạn đã chỉnh. Muốn gửi đúng bản đã chỉnh thì chụp màn hình hoặc dùng **Sao chép lời chúc**.
- Muốn gửi link cho người khác, trang cần được đưa lên hosting (ví dụ GitHub Pages). Link mở từ file trên máy chỉ dùng được trên máy bạn.
- Muốn đổi mặc định lâu dài, sửa trong `men_day.html`:
  - Lời chúc và tên theo mẫu: biến `P`
  - Phần quà trên vòng quay: biến `prizes`
  - Tên mặc định: hai ô `recipientInput` và `senderInput`

## 🛠️ Công nghệ

HTML + JavaScript thuần, không cần build.

- [Tailwind CSS](https://tailwindcss.com/) 3.4.17 (CDN)
- [Lucide Icons](https://lucide.dev/) 0.263.1
- [canvas-confetti](https://github.com/catdad/canvas-confetti) 1.9.2
- [Tone.js](https://tonejs.github.io/) 14.8.49
- Google Fonts: Be Vietnam Pro, Playfair Display
