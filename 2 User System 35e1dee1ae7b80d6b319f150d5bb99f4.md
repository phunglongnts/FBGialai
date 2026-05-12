# 2. User System

## Mục tiêu của User System (bám North Star v0)

Thiết kế hệ user/role để tối ưu **Verified Visits / tuần** và đảm bảo:

- Review/loyalty đáng tin (giảm gian lận).
- Merchant có động lực tạo QR/check-in thật.
- Ops/Moderator có công cụ can thiệp theo cấp độ.

## User states (trạng thái) & vai trò (roles)

> Gợi ý tách “state” (trạng thái theo hành vi) và “role” (quyền hệ thống). Một người có thể chuyển state theo thời gian.
> 

### Roles (quyền hệ thống)

- **Guest**: chưa đăng nhập.
- **Consumer**: user đã đăng nhập.
- **Trusted Consumer**: user đạt ngưỡng trust (state cao).
- **Merchant Owner**: chủ quán (account đại diện quán).
- **Merchant Staff**: nhân viên được phân quyền.
- **Moderator/Admin**: vận hành & quản trị.

### States (trạng thái theo trust)

- **New**: vừa đăng ký, hạn chế một số hành vi nhạy cảm.
- **Normal**: dùng bình thường.
- **Trusted**: được “nới” quyền (review weight cao hơn, ít bị friction).
- **Restricted**: bị hạn chế do hành vi bất thường.
- **Banned**: chặn.

## Core objects liên quan User System

- **User profile**: tên, avatar, số điện thoại (tuỳ), khu vực, sở thích (tuỳ).
- **Trust score**: điểm tin cậy (không nhất thiết hiển thị).
- **Verified visit history**: lịch sử check-in xác thực.
- **Contributions**: review, ảnh, menu suggestion (nếu có).
- **Merchant membership**: liên kết user ↔ merchant account (owner/staff) + permission set.

## Core flows (luồng chính) theo từng nhóm

### 1) Guest → Consumer (onboarding tối giản)

Mục tiêu: giảm rào cản nhưng vẫn hướng tới check-in xác thực.

- Guest xem discovery/search/venue page.
- CTA đăng nhập khi:
    - muốn check-in
    - muốn review
    - muốn lưu/quản lý loyalty/voucher
- V0 nên ưu tiên 1 phương thức đăng nhập dễ: OTP phone hoặc Google/Apple.

**Friction rule**: guest không được review; guest có thể xem review nhưng bị giới hạn thao tác.

### 2) Consumer → Verified Visit (trục chính v0)

Mục tiêu: tạo “verified visit” thật, chống farm.

- Entry points:
    - QR tại quán (ưu tiên)
    - “I’m here” dựa location (phụ) — nếu có, phải có anti-fraud mạnh
- Sau check-in:
    - gợi ý review (không bắt buộc)
    - thưởng điểm (nếu loyalty bật)
    - mở quyền redeem voucher của quán (tuỳ chính sách)

**Anti-fraud tối thiểu**

- Cooldown theo quán (ví dụ: 1 check-in/24h/venue).
- Giới hạn số check-in/ngày.
- Cần QR dynamic hoặc token rotation (nếu có thể) để giảm share QR.

### 3) Review flow theo trust

Mục tiêu: review “đủ chất” + hạn chế spam.

- New user: review có thể vào “pending/limited visibility” cho tới khi đạt điều kiện.
- Trusted: review được ưu tiên hiển thị, weight cao hơn.
- Review eligibility gợi ý:
    - Review “Verified” nếu gắn với verified visit
    - Review “Unverified” vẫn cho đăng nhưng weight thấp + dễ bị lọc

### 4) Consumer → Trusted Consumer (cơ chế thăng hạng)

Mục tiêu: tạo động lực đóng góp chất lượng.

Tín hiệu tăng trust (gợi ý):

- Số verified visits đa dạng theo thời gian (không dồn 1 ngày)
- Review được “helpful” / ít bị report
- Không có hành vi bất thường (farm điểm, spam)

Tín hiệu giảm trust:

- Tỷ lệ report cao
- Nhiều check-in bất thường
- Review trùng nội dung

**Quyền lợi Trusted**

- Weight review cao hơn
- Ít friction hơn
- Có thể unlock badge / missions (liên kết Loyalty System)

### 5) Merchant Owner/Staff (quyền & trách nhiệm)

Mục tiêu: Merchant tự vận hành “đúng chuẩn” để tạo verified visits.

- Owner: claim, verification, quản lý staff, bật/tắt QR, tạo voucher, trả lời review.
- Staff: cập nhật menu/giờ mở cửa, xử lý voucher redemption, hỗ trợ khách.

**Permission sets (gợi ý)**

- Profile editor
- Menu editor
- Voucher manager
- Review responder
- Check-in/QR manager
- Analytics viewer (v1)

### 6) Moderator/Admin (playbook can thiệp)

Mục tiêu: can thiệp theo cấp độ, không “giết” trải nghiệm.

- Triage report: spam, fake review, fraud loyalty, venue dispute.
- Actions:
    - Hide review (tạm)
    - Restrict user (tạm)
    - Shadow-ban (nếu cần)
    - Suspend venue visibility (nếu vi phạm)
    - Resolve claim dispute

## Quy tắc hiển thị (visibility) liên quan User System

- Review hiển thị theo:
    - verified/unverified
    - trust level của reviewer
    - moderation status (pending/hidden)
- Loyalty redemption có thể yêu cầu:
    - verified visit trong X ngày
    - trust level tối thiểu (tuỳ chính sách)

## Checklist quyết định cần chốt cho v0

1) Đăng nhập: OTP phone hay Google/Apple?

2) Check-in: chỉ QR hay có thêm location “I’m here”?

3) Cooldown check-in theo quán và theo ngày là bao nhiêu?

4) Review unverified: cho hiển thị ở đâu (tab riêng / weight thấp / ẩn mặc định)?

5) Trusted threshold: dựa trên rule-based hay score?

---

### Subpages (giữ làm nơi triển khai chi tiết)

- Guest
- Consumer
- Trusted Consumer
- Merchant Owner
- Merchant Staff
- Admin & Moderator