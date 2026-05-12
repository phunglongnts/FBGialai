# 6. Loyalty System

## Mục tiêu của Loyalty System (bám North Star v0)

Loyalty không chỉ để “cho vui”, mà là công cụ tăng **Verified Visits / tuần** và tăng **return visits**.

Mục tiêu v0:

- Thưởng cho hành vi **check-in QR thật**.
- Tạo **động lực quay lại** (voucher/reward có điều kiện rõ).
- Chống gian lận đủ mạnh (farm check-in, redeem ảo).

## 1) Chọn mô hình loyalty cho v0 (để dễ ship)

Có 2 mô hình phổ biến:

### (A) Per-merchant loyalty (mỗi quán 1 hệ)

- Dễ triển khai, rõ ngân sách.
- Nhược: người dùng khó tích luỹ nếu mỗi quán ít ghé.

### (B) Platform points (cross-merchant) + redemption theo voucher

- Điểm tích luỹ theo platform (từ nhiều quán), nhưng **đổi thưởng thông qua voucher/reward** do merchant phát hành.
- Ưu: tạo “mạng lưới” địa phương, user có động lực dùng app thường xuyên.
- Nhược: cần ledger & policy chặt.

**Khuyến nghị v0**: Platform points + voucher redemption (đổi bằng voucher), vì bám North Star “verified visits” tốt hơn và tạo network effect.

## 2) Core objects (entities) tối thiểu

- **Point ledger**: sổ cái điểm (mỗi giao dịch earn/burn/adjust đều là 1 dòng, không sửa xoá)
- **Point balance**: số dư hiện tại (computed từ ledger)
- **Voucher**: ưu đãi có điều kiện, số lượng, thời hạn
- **Redemption**: lần đổi voucher (trạng thái, ai đổi, đổi ở venue nào)
- **Mission / Badge / Streak** (v0 có thể để “lite” hoặc để v1)

## 3) Points System (Earn/Burn) — định nghĩa rõ rules

### Earn (kiếm điểm)

Nguồn earn ưu tiên v0 (bám verified visits):

- **Verified check-in (QR)**: +X points (có cooldown)
- Verified review (sau check-in): +Y points (giới hạn)
- Ảnh/menu contribution (tuỳ): +Z (có moderation)

### Burn (tiêu điểm)

- Burn chủ yếu qua **redeem voucher/reward**.
- Không khuyến nghị cho phép “tip” linh tinh v0 (dễ abuse).

### Expiry (hết hạn)

- Nên có expiry để tránh “nợ” reward quá lớn: ví dụ points hết hạn sau 6–12 tháng.

### Cooldown & caps (anti-farm)

- Per venue: 1 verified check-in/24h (hoặc 12h) cho earn points.
- Per user/day: cap số điểm tối đa từ check-in.
- Per user/week: cap số voucher redeem.

## 4) Voucher System (xương sống của redemption)

### Voucher types (v0 nên giới hạn)

- % off (giảm %)
- Fixed amount off (giảm X)
- Free item / buy 1 get 1

### Voucher lifecycle

- Draft → Published → Paused → Expired

### Voucher eligibility (điều kiện)

Để bám North Star, voucher nên có điều kiện kiểu:

- Yêu cầu **verified visit trong X ngày gần nhất** (ví dụ 7 ngày)
- Hoặc yêu cầu verified visit tại **chính venue đó**
- Hoặc yêu cầu trust level tối thiểu (để giảm abuse)

### Redemption flow (đổi voucher)

- User nhấn Redeem → tạo redemption code/token
- Staff/owner xác nhận redeem (scan/enter code)
- Mark redeemed (v0: **không burn points**, voucher **unlock sau verified visit** theo điều kiện)

> Nếu v0 chưa có staff app, có thể cho “show code” + staff xác nhận bằng 1 màn hình web đơn giản.
> 

## 5) Rewards vs Vouchers (định nghĩa để không rối)

- **Voucher**: ưu đãi do merchant phát hành, có điều kiện, có số lượng.
- **Reward**: khái niệm UX (có thể là voucher, hoặc quà platform).

V0: dùng 1 thuật ngữ thống nhất (khuyến nghị: Voucher), tránh tạo 2 khái niệm song song.

## 6) Gamification layer (missions/badges/streaks)

### Nguyên tắc

- Gamification phải phục vụ **verified visits** và **quality review**, không tạo hành vi “spam”.

### V0 (lite) gợi ý

- **Streak**: 3 tuần liên tiếp có ≥1 verified visit → badge nhỏ
- **Badges**: “Local Explorer”, “Cafe Lover”… (chỉ cosmetic)
- **Missions**: 1–2 mission đơn giản/tháng (không quá nhiều)

V1/V2 mới mở rộng mission phức tạp theo category/khu vực.

## 7) Fraud & Abuse trong loyalty (phải viết rõ)

### Abuse patterns phổ biến

- Share QR để farm check-in
- Redeem code bị chụp màn hình và dùng lại
- Merchant tự tạo redeem giả để “bơm số”

### Biện pháp tối thiểu v0

- QR token rotation (nếu làm được)
- Redemption code TTL ngắn (ví dụ 2–5 phút)
- One-time code + server-side verification
- Rate limit + anomaly detection (user/day, venue/day)
- Ops ability: void redemption / adjust ledger (có log)

## 8) Kết nối loyalty với discovery (để tạo vòng lặp)

- Home block “Deals near you” chỉ hiện voucher **đủ điều kiện** (hoặc hiển thị “Unlock by check-in”).
- Venue có loyalty hoạt động tốt (verified visits ↑, redemption hợp lệ) được thêm tín hiệu “trending”.

## Checklist quyết định cần chốt cho v0

1) Mô hình: per-merchant hay platform points?

2) Earn rules: check-in/review/ảnh — cái nào bật v0?

3) Voucher v0: **unlock sau verified visit** (không tốn points) — điều kiện cụ thể ra sao?

4) Điều kiện voucher: cần verified visit gần đây không? X ngày?

5) Redemption xác nhận bằng gì (staff scan code / nhập code / POS) ?

---

### Subpages (giữ làm nơi triển khai chi tiết)

- Points System
- Voucher System
- Rewards
- Missions
- Badges
- Streaks