# 11. Product Roadmap

## Mục tiêu của Roadmap (bám North Star v0)

Roadmap phải thể hiện rõ:

- v0 tập trung tối đa vào **Verified Visits / tuần** (loop: discovery → check-in QR → review verified → loyalty/voucher).
- v1 mở rộng “in-store mini web app” và các luồng transactional nhẹ.
- v2 mới nâng cấp AI, campaign, analytics nâng cao.

## Nguyên tắc cắt scope

1) **V0 phải tạo được loop** và có anti-abuse tối thiểu.

2) Chỉ ship cái gì **tăng verified visits** hoặc **giữ chân quay lại**.

3) Những thứ “nặng” (ordering full, booking full, AI reco thật) để sau.

## v0 — Launch MVP (Verified Visits-first)

### Outcome

Tạo thói quen **check-in QR** và xây **review/loyalty đáng tin** ở quy mô địa phương nhỏ.

### Must-have scope

- **Venue data + discovery**
    - Venue page chuẩn (giờ/địa chỉ/ảnh/menu basic)
    - Home blocks tối thiểu + Search lexical
    - Ranking rules cơ bản + exploration slots
- **Check-in QR (Verified Visits)**
    - QR static + anti-fraud (cooldown/caps)
    - Check-in success screen → gợi ý review/voucher
- **Review (verified-first)**
    - Verified vs Unverified classification
    - Basic moderation pipeline (report → hide/keep)
    - Merchant reply review (tối thiểu)
- **Loyalty basic + Voucher**
    - Points earn từ verified check-in (và review nếu cần)
    - Voucher publish + redeem flow (code TTL)
    - Staff/owner confirm redeem (web view đơn giản)
- **Merchant onboarding**
    - Claim + verification cơ bản
    - Dashboard checklist (bật QR, menu, voucher)
- **Ops/Admin tối thiểu**
    - Merge venue (manual tooling)
    - Revoke claim, suspend venue/user, ledger adjust (có log)

### Not included (explicit)

- QR ordering full
- Booking full
- Social graph phức tạp
- AI recommendation/personalization nặng

### Exit criteria (đề xuất)

- ≥ N venues Active (có QR)
- Verified visits/tuần đạt mục tiêu nội bộ
- Tỷ lệ review verified tăng dần, report rate trong ngưỡng

## v1 — Expansion (Mini web app + transactional lite)

### Outcome

Tăng chuyển đổi in-store và mở kênh web để giảm rào cản cài app.

### Scope

- **Mini web app chuẩn hoá**
    - Landing + menu + check-in entry + voucher entry
    - Template + customizations nhẹ
- **Booking lite**
    - Form request / link-out (Zalo/phone)
- **Ordering lite (nếu cần)**
    - Submit order request (không cần payment)
- **Merchant tools mở rộng vừa đủ**
    - Menu import từ ảnh/PDF (semi-auto)
    - Voucher targeting cơ bản (theo thời gian/khu vực)
- **Anti-abuse nâng cấp**
    - QR token rotation (nếu v0 bị share/farm)
    - Anomaly detection rules tốt hơn

### Exit criteria (đề xuất)

- Mini web app tạo % đáng kể verified check-ins
- Merchant tự vận hành voucher/redeem ổn định

## v2 — Intelligence & Monetization scale

### Outcome

Tối ưu hoá discovery/retention bằng AI và mở rộng doanh thu merchant.

### Scope

- **AI recommendation**
    - Personalization (taste, time, location)
    - Explainability cơ bản
- **Smart campaigns**
    - Segment/cohort (aggregate)
    - Trigger-based offers (ví dụ: lapsed users)
- **Merchant analytics nâng cao**
    - Funnel: views → directions → check-in → redeem → return
    - Benchmarks theo khu vực/category
- **Monetization**
    - Paid placements có nhãn + guardrails
    - Merchant subscription tiers

## Rủi ro & phụ thuộc (nên theo dõi song song)

- Cold start data (thiếu review) → dựa vào completeness + verified visits
- Fraud (check-in/voucher) → cooldown + rotation + audit logs
- Ops bandwidth (verify/merge/dispute) → cần playbook & tooling tối thiểu

## Checklist quyết định cần chốt

1) v0 rollout theo khu vực nào (phường/xã/thành phố) để đủ density?

2) v0 target N venues active (QR) là bao nhiêu?

3) v1 có làm booking lite trước hay mini web app chuẩn trước?

4) Khi nào kích hoạt QR dynamic (theo fraud threshold)?

5) Monetization bắt đầu ở v1 hay v2 (và guardrails)?