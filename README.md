<div align="center">

<img src="docs/banner.svg" alt="AI Journey Timeline" width="100%">

# ✨ AI Journey Timeline

**Bảo tàng số cá nhân — lưu lại toàn bộ hành trình trải nghiệm các app AI của bạn,**
**theo từng tháng, từng giai đoạn của cuộc đời.**

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/LoricLocnguyen/-ai-journey-timeline)
![Static](https://img.shields.io/badge/site-static%20HTML-45e0d4)
![No build](https://img.shields.io/badge/build-không%20cần-5b83ff)
![Data](https://img.shields.io/badge/data-localStorage-ffb03a)

</div>

---

## 📖 Giới thiệu

Bạn đã dùng qua bao nhiêu app AI rồi? 50? 200? 1.000?

**AI Journey Timeline** là một cuốn nhật ký bằng hình ảnh: mỗi app AI bạn từng trải nghiệm — ChatGPT, Claude, Midjourney, Cursor, những con agent bạn từng vọc lúc 2 giờ sáng — đều được lưu lại kèm **icon thật, tháng bắt đầu dùng, giai đoạn, chấm sao và một dòng kỷ niệm**. Sau vài năm, mở ra là thấy nguyên một hành trình lớn lên cùng AI của chính mình.

> Chỉ cần **dán link app** — web tự quét **icon + tên + mô tả**. Việc của bạn chỉ là chọn tháng và ghi 1 dòng kỷ niệm.

## 🌟 Tính năng

| | |
|---|---|
| 🕰️ **Timeline theo Giai đoạn → Tháng** | Mỗi giai đoạn là một "chương sách" trong hành trình, trục thời gian phát sáng |
| 🧱 **Bức tường icon** | Toàn bộ app hiện thành một bức tường icon — càng dùng nhiều AI, tường càng hoành tráng |
| 📊 **Thống kê thật** | Tổng app, đang dùng, số tháng hành trình; biểu đồ theo loại / năm / trạng thái |
| 🏆 **Huy hiệu cột mốc** | Tự sáng khi chạm mốc 10 / 50 / 100 / 250 / 500 / 1.000 app |
| 🎁 **Recap hành trình (Wrapped)** | Thẻ recap kiểu Spotify Wrapped / Git Wrapped: tổng app, số tháng bên AI, thể loại ruột, giai đoạn cháy nhất, Power Level — bấm 1 nút là **tải ảnh PNG** để chia sẻ |
| 🔍 **Quét tự động** | Dán link → tự lấy icon (Google Favicons) + tên + mô tả (allorigins); quét lỗi vẫn điền tay được |
| 📥 **Thêm hàng loạt** | Dán nhiều link một lượt, web quét và xếp lên timeline hộ |
| 💾 **Backup JSON** | Xuất / nhập toàn bộ hành trình — nhập luôn hỏi xác nhận trước khi ghi đè |
| 🌙 **Đẹp cả khi đứng yên** | Dark glass, tôn trọng `prefers-reduced-motion` — máy tắt hiệu ứng vẫn đẹp tĩnh |

## 🚀 Deploy lên Vercel (1 phút)

**Cách nhanh nhất:** bấm nút **Deploy with Vercel** ở đầu trang này, làm theo hướng dẫn — xong, có ngay link `*.vercel.app`.

Hoặc thủ công:

1. Fork / clone repo này
2. Vào [vercel.com/new](https://vercel.com/new) → Import repo → **Deploy** (không cần chỉnh gì, web tĩnh 1 file `index.html`)
3. Xong!

Chạy local: mở thẳng file `index.html` bằng trình duyệt là dùng được.

## 🗂️ Cách dùng

1. Bấm **+ Thêm app** → dán link → **Quét thông tin** → chọn tháng bắt đầu, giai đoạn, chấm sao → **Lưu**
2. Muốn xem giao diện khi có dữ liệu: ở màn hình trống có nút **"Nạp 8 app mẫu"**
3. Định kỳ bấm **Xuất JSON** để backup — dữ liệu lưu trong `localStorage` của trình duyệt, mỗi máy một hành trình riêng

## 🛠️ Công nghệ

- 1 file HTML duy nhất — HTML / CSS / JavaScript thuần, không framework, không build step
- Font: Space Grotesk + Inter · Icon: Google Favicons · Quét mô tả: allorigins
- Đã dựng sẵn 4 khung giai đoạn: **2023 Khám phá → 2024 Media → 2025 Học & làm project → 2026 Agent & Automation**

---

<div align="center">

*Lưu lại hôm nay, để vài năm nữa nhìn lại và thấy mình đã đi xa tới đâu cùng AI.* 🚀

</div>
