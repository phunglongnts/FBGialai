# 9. Architecture & Data Model

## Mục tiêu của Architecture & Data Model (bám North Star v0)

Kiến trúc & data model phải phục vụ 3 mục tiêu v0:

1) Đo và tối ưu **Verified Visits / tuần** (end-to-end tracking).

2) Xây **trust layer** đủ mạnh (review/loyalty không bị phá).

3) Giữ hệ thống **đơn giản để ship** (rules-first, model-first; ML để sau).

## 1) Nguyên tắc kiến trúc (v0)

- **Event-first**: mọi hành vi quan trọng (check-in, review, redeem…) phải được ghi thành event để audit.
- **Ledger cho điểm**: điểm/loyalty dùng sổ cái (append-only), tránh chỉnh sửa trực tiếp balance.
- **Tách read vs write** (ở mức khái niệm):
    - Write: tạo event, enforce rules.
    - Read: dựng feed/ranking từ aggregates (có cache).
- **Idempotency**: check-in/redeem cần idempotent key để tránh double submit.
- **Moderation-ready**: mọi object có trạng thái hiển thị (visibility) và log hành động ops.

## 2) Core services/modules (map theo hệ thống bạn đã chia)

### User & Auth

- Identity (OTP/Google/Apple)
- Session
- Roles & permissions (consumer/merchant/staff/mod)

### Venue Service

- Venue profile, hours, location
- Venue status state machine (listed/active/suspended…)
- Dedup/merge tooling

### Check-in Service (North Star)

- QR entry + token handling
- Check-in creation + anti-fraud rules
- Verified visit events

### Review Service

- Review write + classification (verified/unverified)
- Visibility state (pending/hidden)
- Reactions/helpful votes

### Loyalty Service

- Points ledger
- Voucher + redemption
- Eligibility rules

### Trust & Moderation

- Trust signals computation
- Report/queue/case management
- Enforcement actions

### Discovery/Search

- Candidate generation
- Ranking + exploration slots
- Aggregates (trending, popular, new…)

## 3) Data model (entities) — tối thiểu v0

> Mục này nên là “single source of truth” cho dev/PM.
> 

### 3.1 Identity & access

- **User**
    - id, name, phone/email, created_at, status
- **UserRoleBinding**
    - user_id, role (consumer/merchant_owner/merchant_staff/mod/admin), scope (venue_id/merchant_id)
- **MerchantAccount**
    - id, status, created_at
- **MerchantMembership**
    - merchant_id, user_id, permission_set, status

### 3.2 Venue

- **Venue**
    - id, name, slug, category, price_range?, phone?, address, geo(lat,lng), hours
    - status: draft/listed/verified/active/closed/suspended/archived
    - owner_verification_status
    - created_by (ops/user/merchant)
- **VenueMerge**
    - source_venue_id, target_venue_id, reason, created_by

### 3.3 Check-in / Verified visits

- **QrCode**
    - venue_id, mode (static/dynamic), current_token?, rotation_policy?
- **CheckIn**
    - id, user_id, venue_id, created_at
    - type: verified_qr / unverified_location (nếu có)
    - status: success/failed
    - dedupe_key (idempotent)
    - metadata (device, ip, coarse location…)

### 3.4 Reviews

- **Review**
    - id, user_id, venue_id, created_at
    - rating, text, media_count
    - classification: verified/unverified
    - visibility: visible/pending/hidden
    - related_checkin_id? (nếu verified)
- **ReviewReaction**
    - review_id, user_id, type(helpful/not_helpful)

### 3.5 Loyalty

- **PointLedgerEntry**
    - id, user_id, created_at
    - type: earn/burn/adjust
    - source: checkin/review/redeem/ops_adjust
    - amount, reference_id (checkin_id/redeem_id), note
- **Voucher**
    - id, venue_id (hoặc merchant_id), type, value, start/end, quantity_cap, status
    - eligibility_policy (json/rules)
- **Redemption**
    - id, voucher_id, user_id, venue_id, created_at
    - status: issued/redeemed/voided/expired
    - code, code_ttl
    - staff_user_id? (ai xác nhận)

### 3.6 Moderation & trust

- **Report**
    - reporter_user_id, target_type(review/venue/user), target_id, reason, created_at
- **ModerationCase**
    - id, type, status(open/closed), priority, assignee?
    - actions_log
- **TrustScoreSnapshot** (optional)
    - user_id, score, computed_at, breakdown?

## 4) Event taxonomy (nên chuẩn hoá sớm)

Mọi event quan trọng đều có schema chung: event_id, user_id, venue_id?, timestamp, metadata.

### Events cần có v0

- `venue.viewed`
- `venue.directions_clicked`
- `checkin.attempted`
- `checkin.verified_succeeded`
- `review.created`
- `voucher.viewed`
- `voucher.redeem_issued`
- `voucher.redeemed`
- `report.created`

## 5) Aggregates / materialized views (để discovery chạy nhanh)

- Verified visits per venue per day/week
- Review counts (verified/unverified)
- Rating aggregate (bayesian inputs)
- Trending score (time-decay) theo khu vực
- Voucher performance (views→redeems)

## 6) Trust Layer (rules-first cho v0)

### Trust signals (input)

- Verified visits cadence (đều theo thời gian)
- Review quality (helpful, report rate)
- Anomaly flags (farm patterns)

### Trust outputs

- Review weight
- Eligibility (redeem, posting limits)
- Moderation priority

> V0 khuyến nghị rules-based + score đơn giản. ML/personalization để v2.
> 

## 7) Visibility Rules (hệ thống hiển thị)

### Review visibility

- Default: verified review ưu tiên hiển thị
- Unverified: tab riêng hoặc weight thấp + dễ bị lọc
- Pending/Hidden: không hiển thị công khai nhưng vẫn lưu để audit

### Venue visibility

- Listed: có thể hiển thị nhưng hạn chế bề mặt
- Suspended: ẩn khỏi search/home (trừ trang direct nếu cần)

## 8) Ranking Signals (liên kết Discovery)

- Relevance: query match, distance, open-now
- Quality: rating bayesian, verified review ratio, freshness
- Supply health: completeness, QR enabled, owner verified
- Exploration: quota slots (new/low-data/hidden gems)

## Checklist quyết định cần chốt cho v0

1) Dynamic QR/token rotation có làm v0 không?

2) Review classification & visibility policy (tab riêng hay blended)?

3) Ledger schema & ops adjust policy (ai được adjust, log format)?

4) Trending score: dùng verified visits hay view/save (fallback) khi cold start?

5) Venue merge tool: bắt buộc có v0 hay làm thủ công?

---

### Subpages (giữ làm nơi triển khai sâu)

- Core Architecture
- Database Structure
- Trust Layer
- Visibility Rules
- Ranking Signals