# 5. Community System

## Mục tiêu của Community System (bám North Star v0)

Community không chỉ để “social”, mà là **trust + hành vi** để kéo về **Verified Visits / tuần**.

Mục tiêu v0:

- Biến **check-in QR** thành thói quen (hành vi lặp).
- Biến **review** thành nội dung đáng tin (verified-first).
- Có **trust score + anti-abuse** đủ mạnh để không “nát” từ sớm.

## 1) Các primitive (khối nền) của Community

### User actions

- Check-in (verified/unverified)
- Review (text, rating, media)
- React / Helpful vote
- Follow (venue, reviewer)
- Report (review/venue/user)

### Objects

- Activity item (event)
- Trust signals (computed)
- Moderation case (queue)

## 2) Check-in System (trục chính v0)

### Check-in types

- **Verified check-in (QR)**: scan QR tại quán → tạo verified visit.
- **Unverified check-in** (tuỳ chọn): dựa location/self-declare; v0 nên hạn chế hoặc chỉ dùng làm “intent signal”, không dùng cho reward.

### Rule gợi ý (v0)

- Cooldown theo venue (ví dụ: 1 lần/24h)
- Daily cap theo user (ví dụ: 3–5 venues/ngày)
- Token rotation (nếu làm được) để chống share QR

### Kết nối tới các hệ khác

- Verified check-in → mở quyền:
    - review “Verified”
    - earn points (loyalty)
    - redeem voucher (nếu điều kiện yêu cầu)

## 3) Review System (verified-first)

### Review classification

- **Verified review**: review gắn với verified check-in (ưu tiên hiển thị + weight cao)
- **Unverified review**: vẫn cho đăng nhưng:
    - weight thấp
    - dễ bị lọc/đẩy xuống
    - có thể nằm tab riêng

### Review quality gates (v0)

- Yêu cầu tối thiểu: rating + text ngắn (hoặc chọn preset) để tránh review rỗng
- Giới hạn số review/ngày với user mới
- Chống trùng nội dung (near-duplicate)

### Helpful votes & feedback loop

- Cho phép vote “Hữu ích/Không hữu ích”
- Helpful vote là tín hiệu tăng trust cho reviewer (nhưng cần anti-farm: giới hạn vote/day, phát hiện vote ring)

## 4) Follow System

Mục tiêu: tạo retention & định hướng discovery.

- Follow **venue**: nhận update (deal mới, menu mới, hoạt động)
- Follow **reviewer**: theo dõi người review “hợp gu”

V0 có thể chỉ làm follow venue + notification nhẹ.

## 5) Activity Feed

### Feed goals

- Tạo cảm giác “khu vực đang sống” (local pulse)
- Đẩy hành vi: khám phá → ghé quán → check-in

### Feed items (v0)

- Bạn bè/người follow vừa check-in (nếu có social graph)
- Venue bạn follow có voucher mới
- “Trending near you” theo verified visits

> Lưu ý: v0 không nhất thiết làm social graph phức tạp; có thể bắt đầu từ feed theo khu vực + follow venue.
> 

## 6) Trust Score (nền tảng cho ranking & moderation)

### Trust signals tăng

- Verified visits ổn định theo thời gian
- Review chất lượng (helpful, ít report)
- Diversity: ghé nhiều venue khác nhau, không dồn bất thường

### Trust signals giảm

- Report rate cao
- Check-in pattern bất thường (farm)
- Review trùng lặp/AI spam

### Output của trust

- Weight cho review/ranking
- Thay đổi friction (cần thêm bước xác minh, cooldown nặng hơn)
- Trigger đưa vào moderation queue

## 7) Anti-Abuse (v0: tối thiểu nhưng phải có)

### Các nhóm abuse chính

1) **Fake reviews** (merchant/self-review, thuê)

2) **Farm check-in** để lấy điểm/voucher

3) **Voucher abuse** (redeem nhiều lần, chia sẻ mã)

4) **Spam listing / keyword stuffing**

### Biện pháp theo cấp độ

- Friction nhẹ: rate limit, cooldown, captcha/OTP
- Visibility control: pending/limited visibility, shadow-ban
- Penalty: giảm trust, khoá review/redeem tạm
- Hard action: ban user, suspend venue, revoke merchant claim

## 8) Moderation pipeline (tối thiểu v0)

- Report → Queue → Decision (hide/keep) → Log
- SLA gợi ý: 24–72h cho case thường
- Case types: review spam, fraud loyalty, venue dispute, claim dispute

## Checklist quyết định cần chốt cho v0

1) Có cho unverified check-in không? Nếu có, dùng làm gì?

2) Review unverified hiển thị ở đâu? (tab riêng hay mặc định ẩn)

3) Có làm follow venue ngay v0 không?

4) Helpful vote có mở v0 không (và anti-farm ra sao)?

5) Moderation queue v0 ưu tiên xử lý case nào trước?

---

### Subpages (giữ làm nơi triển khai chi tiết)

- Review System
- Check-in System
- Follow System
- Activity Feed
- Trust Score
- Anti-Abuse