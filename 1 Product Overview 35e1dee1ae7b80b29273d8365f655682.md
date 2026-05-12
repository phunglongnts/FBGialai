# 1. Product Overview

## Vision

Xây dựng nền tảng F&B địa phương giúp người dùng **tìm đúng quán phù hợp** (ít “hụt hẫng”) và giúp quán **có khách đều + có kênh số tối giản** để vận hành hiệu quả.

Khác biệt cốt lõi: **Trust layer địa phương** (review/ghé quán đáng tin), kết hợp **loyalty/ưu đãi** và **mini web app/QR** để nối online–offline.

## Product goals (đo được)

### Outcome goals

- Người dùng: tìm quán nhanh hơn, đúng nhu cầu hơn; trải nghiệm ổn định.
- Quán: tăng lượt ghé và lượt quay lại; giảm phụ thuộc kênh ngoài.
- Hệ sinh thái: nội dung (review) thật hơn, ưu đãi thật hơn, dữ liệu địa phương dày hơn.

### Behavioral goals (core actions)

- User: **Discovery → Visit/Check-in → Review → Save/Follow → Redeem voucher**
- Merchant: **Claim → Hoàn thiện hồ sơ/menu → Tạo ưu đãi → Phản hồi review → Theo dõi hiệu quả**

## North Star Metric (v0)

**Verified Visits / tuần** (lượt ghé quán được xác thực).

Lý do chọn: Verified visit là “điểm neo” để kéo theo review thật hơn, loyalty thật hơn, ranking tốt hơn và merchant thấy hiệu quả rõ hơn.

### Supporting metrics (gợi ý theo dõi)

- Search → Venue page CTR
- Venue page → Check-in conversion
- % review “eligible/valid” (đủ điều kiện hiển thị)
- D7/D30 retention (user)
- Merchant activation rate (claim + publish + tạo ưu đãi đầu tiên)

## Core principles (nguyên tắc thiết kế)

1) **Trust-first**: mọi thứ liên quan review/loyalty phải có chống gian lận.

2) **Local relevance**: ưu tiên “gần + hợp gu + hợp ngân sách” hơn điểm số chung chung.

3) **Fair exposure ≠ random**: có slot exploration cho quán mới/ít dữ liệu, nhưng vẫn có ngưỡng chất lượng tối thiểu.

4) **Merchant tools tối giản (v0)**: chỉ làm các tác vụ trực tiếp kéo khách/giữ khách.

5) **QR là cầu nối online–offline**: QR phục vụ check-in/loyalty/menu, giảm fake.

6) **Explainability vừa đủ**: hệ thống nên giải thích cơ bản “vì sao quán này được đề xuất”.

## Ecosystem overview (tóm tắt hệ sinh thái)

### Actors

- Guest/User/Reviewer
- Merchant/Staff
- Moderator/Ops/Admin

### Core objects (entities)

Venue (quán), Merchant account, Check-in/Visit, Review, Media, Menu, Voucher/Reward, Points ledger, Moderation/Reports.

### Core loops

- **Content & Trust loop**: Check-in xác thực → Review → Trust ↑ → Ranking ↑ → Discovery ↑
- **Loyalty loop**: Earn points → Redeem voucher → Quay lại → Retention ↑
- **Merchant loop**: Claim + profile + ưu đãi → Traffic → phản hồi review → Quality ↑

## Monetization direction (định hướng)

### Surfaces

- Highlight placements (slot có nhãn)
- Gói Merchant (mini web app premium, công cụ nâng cao)
- Gói voucher/loyalty (thiết lập chiến dịch ưu đãi)
- Local ads (theo vị trí/khu vực)

### Guardrails

- Paid placement không được giả làm organic ranking.
- Sponsored/paid phải có nhãn và slot riêng.
- Không có cơ chế “trả tiền để xoá review xấu”.

## MVP scope statement (v0)

### Includes

- Discovery + venue page chuẩn
- Claim/verification cơ bản
- Check-in xác thực (QR tối thiểu) + review flow
- Loyalty basic (earn/burn + voucher đơn giản)
- Merchant dashboard tối giản (profile/menu/voucher/reply review)
- Mini web app: landing + menu + QR entry

### Excludes (để v1/v2)

- QR ordering full, booking full
- AI recommendation/personalization nặng
- CRM/campaign automation phức tạp

## AI support (v0: “assist”)

- Merchant: gợi ý viết mô tả quán, chuẩn hoá menu, checklist publish, gợi ý ưu đãi.
- User: gợi ý câu hỏi khi review, tóm tắt review, gợi ý quán tương tự mức cơ bản.