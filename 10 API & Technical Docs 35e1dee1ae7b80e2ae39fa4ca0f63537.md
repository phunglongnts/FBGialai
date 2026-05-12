# 10. API & Technical Docs

## Mục tiêu của API & Technical Docs (bám North Star v0)

Tài liệu kỹ thuật phải giúp team ship v0 nhanh nhưng không “vỡ” về sau:

- API rõ ràng cho các trục: **Venue → Check-in → Review → Voucher/Redemption**.
- Có rule về auth/roles/permissions.
- Có chuẩn event/telemetry để đo **Verified Visits / tuần**.
- Có conventions để backend/frontend/mini web app thống nhất.

## 1) Conventions (chuẩn chung)

### Base

- Base URL: `/api/v1/...`
- JSON only
- UTC timestamps (ISO-8601)

### Pagination

- Cursor-based: `?cursor=...&limit=...`

### Idempotency

- Với các endpoint “có tiền/điểm” hoặc dễ double-submit:
    - `Idempotency-Key` header (uuid)
    - Server lưu key trong TTL (ví dụ 24h)

### Error format

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "...",
    "details": {"field": "reason"}
  }
}
```

## 2) Auth, roles & permissions

### Auth methods (v0)

- OTP phone hoặc OAuth (Google/Apple)

### Access model

- **Guest**: read-only (browse venue/reviews)
- **Consumer**: check-in/review/redeem
- **Merchant Owner/Staff**: manage venue/menu/vouchers + redeem confirmations
- **Moderator/Admin**: moderation actions, venue merge, revoke claim

### Permission sets (merchant)

- `profile_editor`
- `menu_editor`
- `voucher_manager`
- `redeem_operator`
- `review_responder`

## 3) Core resources (REST-ish)

> V0 khuyến nghị bám resource rõ ràng, tránh RPC lung tung.
> 

### Venue

- `GET /venues` (search/browse)
- `GET /venues/{venueId}`
- `PATCH /venues/{venueId}` (merchant/editor)

### Menu

- `GET /venues/{venueId}/menu`
- `POST /venues/{venueId}/menu/items`
- `PATCH /venues/{venueId}/menu/items/{itemId}`
- `DELETE /venues/{venueId}/menu/items/{itemId}`

### Check-in (North Star)

- `POST /venues/{venueId}/checkins`
    - body: `{ "qrToken": "...", "source": "qr" }`
    - returns: checkinId, status
- `GET /users/me/checkins` (history)

### Reviews

- `GET /venues/{venueId}/reviews?type=verified|unverified`
- `POST /venues/{venueId}/reviews`
    - body: `{ rating, text, mediaIds?, relatedCheckinId? }`
- `POST /reviews/{reviewId}/reactions` (helpful)
- `POST /reviews/{reviewId}/reports`

### Vouchers & Redemption

- `GET /venues/{venueId}/vouchers`
- `POST /venues/{venueId}/vouchers` (merchant)
- `POST /vouchers/{voucherId}/redeem` (consumer)
    - returns: redemptionCode + TTL
- `POST /redemptions/{redemptionId}/confirm` (staff)
- `POST /redemptions/{redemptionId}/void` (owner/mod)

### Claim/Verification (liên kết Restaurant Lifecycle)

- `POST /venues/{venueId}/claim`
- `POST /venues/{venueId}/claim/proofs`
- `POST /venues/{venueId}/claim/approve` (ops)
- `POST /venues/{venueId}/claim/reject` (ops)

## 4) Request/Response examples (v0)

### Create verified check-in

Request:

```json
{
  "qrToken": "TOKEN_FROM_QR",
  "source": "qr"
}
```

Response:

```json
{
  "checkinId": "chk_123",
  "status": "success",
  "verified": true,
  "earnedPoints": 10
}
```

### Redeem voucher

Response:

```json
{
  "redemptionId": "red_456",
  "code": "A1B2C3",
  "expiresInSeconds": 180
}
```

## 5) Webhooks / events (internal hoặc external)

### Event schema (tham chiếu Architecture doc)

- `event_id`, `user_id`, `venue_id?`, `timestamp`, `metadata`

### Events cần track v0

- `checkin.verified_succeeded`
- `review.created`
- `voucher.redeemed`

## 6) Mini web app endpoints (SSR/edge caching nếu cần)

- `GET /w/venues/{slug}` (public venue page)
- `GET /w/venues/{slug}/menu`
- `GET /w/venues/{slug}/checkin` (entry)

> Nếu mini web app gọi API `/api/v1`, cần CORS + session strategy rõ.
> 

## 7) Non-functional (v0)

### Rate limits

- Check-in attempts/user/hour
- Review creates/user/day
- Redeem attempts/user/day

### Logging & audit

- Ops actions phải có audit log
- Ledger adjustments phải có reason + actor

## Checklist quyết định cần chốt cho v0

1) Idempotency-Key áp dụng cho endpoint nào (check-in, redeem, confirm)?

2) Mini web app auth: dùng cookie session hay token?

3) CORS + domain strategy (path vs subdomain)?

4) Pagination chuẩn (cursor schema)?

5) Versioning: v1/v2 thay đổi breaking làm sao?