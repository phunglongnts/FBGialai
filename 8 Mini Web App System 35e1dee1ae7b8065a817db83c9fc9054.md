# 8. Mini Web App System

## Mục tiêu của Mini Web App System (bám North Star v0)

Mini web app là “kênh phân phối tại quán” (in-store) và “kênh chia sẻ” (share link) để:

- Tăng **Verified Visits / tuần** thông qua QR entry + check-in.
- Giảm phụ thuộc app install (đặc biệt giai đoạn v0).
- Làm nền cho menu/booking/ordering về sau.

## 1) Product definition: mini web app là gì?

- Mỗi **venue** có một mini site/web app public: `/{venue-slug}`.
- Mini web app có 2 mode:
    
    1) **Public mode**: người dùng mở từ share link/search.
    
    2) **In-store mode**: người dùng mở từ QR tại quán (check-in/loyalty/menu).
    

> Nguyên tắc v0: mini web app phải chạy tốt trên mobile browser, tải nhanh, và dẫn tới hành vi check-in.
> 

## 2) IA (thông tin) của 1 mini web app (v0)

### Landing Page (venue home)

Nội dung tối thiểu:

- Tên quán + ảnh cover
- Địa chỉ + nút Directions
- Giờ mở cửa (open-now)
- CTA chính: **Check-in (QR)** (nếu mở từ QR thì CTA này hiển thị nổi bật)
- CTA phụ: Menu / Voucher / Reviews

### Digital Menu

- Hiển thị menu theo category
- Search trong menu (tuỳ)
- Hỗ trợ “menu ảnh/PDF” nếu chưa nhập item đầy đủ

### QR Check-in entry

- QR dẫn tới route check-in, có context venue.
- Nếu user chưa login: yêu cầu login (OTP/Google/Apple) rồi quay lại flow.

### Loyalty/Voucher entry (tuỳ v0)

- Hiển thị voucher/rewards:
    - Nếu chưa đủ điều kiện: hiển thị “Unlock by check-in”
    - Nếu đủ điều kiện: cho redeem

## 3) QR strategy (rất quan trọng)

### QR types

- **QR static**: trỏ vào mini web app route (dễ in, rẻ)
- **QR dynamic/tokenized**: có token rotation để chống share (mạnh hơn, nhưng phức tạp)

**Khuyến nghị v0**: bắt đầu QR static + server-side anti-fraud (cooldown/caps). Nếu abuse tăng thì nâng lên token rotation.

### QR placement

- QR poster tại quầy (A4/A5)
- QR trên bàn / standee
- QR trên hóa đơn

## 4) Check-in flow trong mini web app (end-to-end)

1) Scan QR → mở `/venue/{id}/checkin`

2) Detect session:

- Nếu chưa login → login → return to check-in

3) Create verified visit

4) Show success screen:

- Earn points (nếu có)
- CTA: “Viết review” (optional)
- CTA: “Xem voucher” (unlock messaging)

## 5) Tech constraints (v0)

### Performance

- TTFB thấp, tối ưu hình ảnh
- Cache venue info + menu

### Deep link / app handoff (tuỳ)

- Nếu có app: mở app khi đã cài
- Nếu chưa có app: tiếp tục web

### Identity & security

- Redemption code/token phải server-side verify
- Không tin client cho verified check-in

## 6) Booking / Ordering (đặt scope rõ để không trượt)

### V0

- **Không làm QR ordering/booking full**.
- Có thể làm “booking lite” bằng form (v1) hoặc link sang kênh hiện có (Zalo/Facebook/phone).

### V1

- Booking basic (slot/time request)
- Ordering basic (menu + submit order)

## 7) Merchant controls (liên kết Merchant Platform)

Merchant cần cấu hình tối thiểu:

- Bật/tắt mini web app
- Chọn template (1–2 mẫu v0)
- Upload cover/avatar
- Bật/tắt QR check-in
- Quản lý menu hiển thị
- Bật/tắt voucher hiển thị

## 8) Analytics tối thiểu cho mini web app

- Page views
- Menu views
- Check-in attempts → success rate
- Voucher views → redeems

## Checklist quyết định cần chốt cho v0

1) Mini web app có tách domain/subdomain theo venue không, hay dùng path?

2) QR v0 là static hay dynamic?

3) Có deep link sang app không (nếu có app)?

4) Menu v0: nhập item hay chỉ ảnh/PDF?

5) Voucher hiển thị: luôn hiển thị hay gated theo điều kiện?

---

### Subpages (giữ làm nơi triển khai chi tiết)

- Landing Page
- Digital Menu
- QR Ordering
- Booking System
- Loyalty Integration
- QR Check-in