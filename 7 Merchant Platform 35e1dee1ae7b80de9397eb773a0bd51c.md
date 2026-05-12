# 7. Merchant Platform

## Mục tiêu của Merchant Platform (bám North Star v0)

Merchant platform phải giúp quán **bật được QR check-in** và **duy trì verified visits** một cách đơn giản.

Mục tiêu v0:

- Claim/verify nhanh (từ Restaurant Lifecycle).
- Hoàn thiện hồ sơ + menu tối thiểu để discovery chạy tốt.
- Bật QR check-in + (tuỳ) cấu hình thưởng điểm.
- Tạo voucher cơ bản + quy trình redeem đơn giản.
- Nhìn được hiệu quả tối thiểu (để merchant thấy “có lợi”).

## 1) Nguyên tắc thiết kế (để v0 không thành SaaS nặng)

1) **Action-first**: dashboard mở ra là thấy việc cần làm để tăng khách/verified visits.

2) **Tối giản thao tác**: 80% merchant chỉ cần 5–7 thao tác chính.

3) **Guardrails**: không cho cấu hình khiến loyalty/review bị abuse.

4) **One venue first**: v0 ưu tiên merchant quản lý 1 venue; multi-venue để v1.

## 2) Merchant Dashboard (trang chính)

### Dashboard sections (v0)

- **Today / This week**
    - Verified visits (tuần)
    - Redeems (tuần) (nếu có voucher)
    - New reviews (verified/unverified)
- **Quick actions**
    - Bật/tắt QR check-in
    - Tạo voucher mới
    - Cập nhật giờ mở cửa
    - Trả lời review
- **Setup checklist** (rất quan trọng v0)
    - Hoàn thiện hồ sơ
    - Thêm ảnh
    - Thêm menu tối thiểu
    - In/treo QR tại quán
    - Cấu hình thưởng điểm (nếu có)

### Merchant success loop (để “giáo dục”)

- Hoàn thiện venue → Bật QR → Check-in tăng → Review verified tăng → Discovery tốt hơn → Khách tăng

## 3) Menu Management (dữ liệu để discovery + mini web app)

### V0 scope

- CRUD menu item: tên, giá, mô tả ngắn, ảnh (tuỳ)
- Nhóm menu (category) đơn giản
- Import đơn giản từ ảnh/PDF (v1) — v0 có thể chỉ upload ảnh menu

### Guardrails

- Chuẩn hoá giá (đơn vị)
- Giới hạn “tag nhồi” trong menu để tránh SEO spam

## 4) QR Check-in Management (trục chính v0)

### QR lifecycle

- Generate QR cho venue
- Rotate token (nếu có)
- Pause QR (khi venue closed/suspended)

### Check-in reward config (nếu bật v0)

- Points per verified check-in: X
- Cooldown policy (platform-level, merchant không tự sửa)

### In-store UX

- Merchant có trang “QR poster” để in (A4/A5) + hướng dẫn khách check-in.

## 5) Voucher Management (v0: cơ bản nhưng chặt)

### Voucher setup (v0)

- Type: % / fixed / free item
- Validity: start/end
- Quantity cap
- Eligibility: yêu cầu verified visit trong X ngày (platform default)
- Cost (v0): **không tốn points** — voucher **unlock sau verified visit** (platform policy)

### Redemption ops

- Staff view: danh sách redemption gần đây + trạng thái
- Redeem verify: nhập/scan code
- Void redemption (ops/owner, có log) — dùng khi nhầm/lỗi

## 6) Loyalty Tools (merchant-facing)

V0 merchant không cần thấy “ledger” phức tạp, chỉ cần:

- Config voucher
- Xem số lượt earn/burn (aggregate)
- Cảnh báo abuse (nếu có)

## 7) Review management (merchant response)

### V0 scope

- Xem review theo tab: Verified / Unverified
- Trả lời review (1 lần hoặc threaded tuỳ)
- Report review (khi nghi spam)

### Guardrails

- Không cho xoá review
- Có escalation tới moderator

## 8) Mini CRM (v0: rất nhẹ hoặc để v1)

Nếu muốn có “CRM” v0, chỉ nên là:

- Danh sách người đã follow venue
- Thống kê cohort quay lại (aggregate)

Không nên làm messaging/segment automation v0.

## 9) Analytics tối thiểu (để merchant thấy hiệu quả)

### V0 metrics nên có

- Verified visits / week
- Trend vs tuần trước
- Redeems / week
- Top voucher performance (nếu có)
- Review count + rating summary

### Attribution (v0 đơn giản)

- “Traffic từ app” (click directions/call)
- “Check-ins” (verified)

## 10) Permission sets (liên kết User System)

- Owner: full access
- Staff (menu): menu edit
- Staff (redeem): redeem vouchers
- Staff (support): reply reviews

## Checklist quyết định cần chốt cho v0

1) Merchant có bắt buộc verify mới được bật QR không?

2) Voucher v0: **unlock sau verified visit** (không tốn points) — điều kiện nào?

3) Staff redeem dùng web view hay app riêng?

4) Có cho multi-venue ngay v0 không?

5) Dashboard v0 hiển thị 3 chỉ số nào là “must-have”?

---

### Subpages (giữ làm nơi triển khai chi tiết)

- Merchant Dashboard
- Menu Management
- Campaign Management
- Voucher Management
- Loyalty Tools
- Mini CRM