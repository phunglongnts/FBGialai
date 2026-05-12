# 3. Restaurant Lifecycle

## Mục tiêu của Restaurant Lifecycle (bám North Star v0)

Thiết kế vòng đời “quán” + luồng claim/verify/publish để:

- Tạo **điểm chạm QR** tại quán → tăng **Verified Visits / tuần**.
- Giảm venue trùng lặp, giả mạo, claim tranh chấp.
- Tạo tiêu chuẩn dữ liệu tối thiểu (menu/giờ/địa chỉ) để discovery & ranking hoạt động ổn.

## Định nghĩa: Venue vs Merchant Account

- **Venue**: thực thể địa điểm/quán (ai cũng có thể nhìn thấy; có thể tồn tại dù chưa có chủ quán claim).
- **Merchant Account**: tài khoản quản trị gắn với 1+ venue (owner/staff).
- **Claim**: hành vi “nhận quản lý” venue.
- **Verification**: xác minh claim (và/hoặc xác minh venue) theo policy.

> Nguyên tắc: venue nên được “seed”/tạo sớm để discovery chạy; merchant claim/verify là lớp tăng chất lượng + mở công cụ.
> 

## 1) Venue state machine (vòng đời quán)

### Venue statuses (gợi ý)

1) **Draft / Pending** (tuỳ chọn): venue mới tạo nhưng chưa đủ dữ liệu để hiển thị rộng.

2) **Listed (Unverified)**: hiển thị công khai, nhưng có nhãn/giới hạn một số bề mặt.

3) **Verified**: venue đã được xác thực (qua owner verification hoặc ops).

4) **Active**: đang hoạt động, đủ điều kiện nhận check-in/QR, voucher/loyalty.

5) **Temporarily Closed**: đóng tạm thời (giữ dữ liệu, giảm hiển thị).

6) **Suspended/Hidden**: vi phạm/chưa giải quyết tranh chấp (ẩn khỏi discovery chính).

7) **Archived**: không còn dùng (moved/closed lâu dài).

### Triggers chuyển trạng thái

- Listed → Verified: owner verification pass hoặc ops verify.
- Active ↔ Temporarily Closed: owner cập nhật + ops có quyền override.
- Any → Suspended: fraud, tranh chấp claim, spam listing.
- Any → Archived: venue đóng vĩnh viễn/di dời (cần “merged” venue nếu trùng).

## 2) Venue creation (tạo quán) & chống trùng lặp

### Ai được tạo venue?

- **Ops seed** (khuyến nghị v0): nhập danh sách quán ban đầu để tránh rác.
- **User tạo venue** (mở dần): phải có chống trùng & moderation queue.
- **Merchant tự tạo**: cho phép, nhưng vẫn phải qua publish requirements.

### Dedup rules (tối thiểu)

- Matching theo: tên + địa chỉ + geo radius.
- Nếu nghi trùng: hiển thị “đã có quán này chưa?” + đề xuất chọn existing.
- Ops có tool: merge venues, chuyển review/check-in/voucher history.

## 3) Merchant claim flow (luồng nhận quản lý)

### Claim statuses

- **Unclaimed**
- **Claim requested**
- **Proof submitted**
- **Approved**
- **Rejected**
- **Disputed** (có tranh chấp)
- **Revoked** (thu hồi quyền)

### Proof (bằng chứng) gợi ý cho v0

Chọn 1–2 cách “đủ mạnh nhưng làm được”:

- OTP tới số điện thoại niêm yết/cập nhật tại quán (có rủi ro, cần policy)
- Ảnh giấy phép/hoá đơn/biển hiệu + ảnh quán + selfie tại quán
- Video ngắn quay bảng hiệu + vị trí
- “On-site code”: ops cấp mã tại quán (rất mạnh nhưng tốn vận hành)

### Tranh chấp claim

- Nếu đã có owner: claim mới vào **Disputed**.
- Ops quyết định:
    - approve owner mới + revoke owner cũ
    - hoặc giữ owner cũ
- Log đầy đủ để audit.

## 4) Verification system (xác minh) — tách 2 loại

### (A) Verify Merchant (owner verification)

- Mục tiêu: ai được phép bật QR, tạo voucher, chỉnh sửa thông tin nhạy cảm.
- Kết quả: cấp role **Merchant Owner** + permission sets.

### (B) Verify Venue (venue verification)

- Mục tiêu: giảm venue giả + tăng trust trong discovery.
- Có thể suy ra từ owner verification hoặc ops verify độc lập.

## 5) Invite token rules (mời staff / chia quyền)

Mục tiêu: chủ quán mời nhân viên mà không chia password.

- Owner tạo **invite token** theo role (staff/menu editor/voucher manager…).
- Token có:
    - thời hạn (ví dụ 24–72h)
    - giới hạn lượt dùng (1 lần)
    - scope rõ (venue nào, quyền gì)
- Có khả năng revoke token & revoke staff.

## 6) Publish requirements (tiêu chuẩn để “lên sóng” & để chạy v0)

### Minimum data để Listed

- Tên quán
- Địa chỉ (chuẩn hoá)
- Vị trí map (lat/lng)
- 1 ảnh đại diện
- Giờ mở cửa (tối thiểu)
- Danh mục (cafe/ăn vặt/nhậu…)

### Minimum data để Active (bật check-in/QR)

- Owner verified (hoặc ops approve)
- QR check-in enabled
- Chính sách check-in (cooldown, điểm thưởng nếu có)
- Ít nhất X mục menu hoặc 1 menu PDF/ảnh
- Số điện thoại liên hệ (tuỳ)

### Minimum để tạo voucher/loyalty

- Có QR check-in hoạt động
- Có staff/owner chịu trách nhiệm redeem (nếu cần)
- Điều kiện sử dụng rõ (thời hạn, số lượng, min spend…)

## 7) Gắn lifecycle với Verified Visits (v0)

Đề xuất “đòn bẩy” để v0 tăng verified visits:

- Venue chỉ được bật “check-in reward” khi đạt Active.
- User chỉ được redeem một số voucher khi có verified visit gần đây.
- Discovery slot ưu tiên nhẹ cho venue:
    - có QR check-in
    - có tỷ lệ verified visits tăng
    - có dữ liệu đầy đủ (menu/giờ/ảnh)

## Checklist quyết định cần chốt cho v0

1) v0 có cho user tạo venue không, hay ops seed trước?

2) Verification chọn hình thức nào (OTP/ảnh/video/on-site code)?

3) Có cho merchant tạo voucher trước khi verify không?

4) Chính sách merge venue & xử lý “quán đổi chủ” như thế nào?

5) Khi venue Temporarily Closed thì check-in/QR có tắt tự động không?

---

### Subpages (giữ làm nơi viết chi tiết quy trình & UI)

- Restaurant Status
- Merchant Claim Flow
- Verification System
- Invite Token Rules
- Publish Requirements