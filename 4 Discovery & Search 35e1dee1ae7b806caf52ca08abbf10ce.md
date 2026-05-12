# 4. Discovery & Search

## Mục tiêu của Discovery & Search (bám North Star v0)

Tối ưu discovery/search để tăng **Verified Visits / tuần** bằng cách:

- Đưa đúng quán tới đúng người, đúng thời điểm (intent + context).
- Ưu tiên venue có dữ liệu đủ chuẩn và có khả năng tạo check-in QR thật.
- Tách rõ **Ranking** (phù hợp + chất lượng) và **Exploration** (fair exposure) để không mâu thuẫn.

## 1) Surfaces (các bề mặt hiển thị)

V0 nên chốt các bề mặt tối thiểu, vì mỗi bề mặt sẽ cần rule ranking khác nhau:

- **Home**
    - Nearby picks
    - Trending in area (theo verified visits / activity)
    - New & noteworthy (exploration)
    - Deals/Rewards (nếu có loyalty/voucher)
- **Search results** (intent rõ)
- **Category / Collection pages** (Cafe, Nhậu, Ăn vặt…)
- **Map view** (tuỳ chọn)
- **Venue page** (trang quán) — nơi chuyển đổi sang check-in/review

## 2) Discovery funnel (phễu) & metric map

### Funnel (đề xuất)

Impression → Click (venue page) → Intent action (call/direction/save) → **Check-in QR** → Review → Return

### Core metrics theo bề mặt

- Home/Search CTR
- Venue page → Check-in conversion
- Check-in completion rate (QR scan → success)
- Verified visits per venue / week

## 3) Thông tin đầu vào cho ranking (candidate features)

Chia 3 nhóm để dễ triển khai & tránh tranh cãi.

### (A) Relevance / Intent match (phù hợp)

- Query match (tên quán, món, tag)
- Khoảng cách / khu vực
- Giờ mở cửa (đang mở)
- Price range (nếu có)
- Loại hình (cafe/nhậu…)

### (B) Quality / Trust (chất lượng đáng tin)

- Rating bayesian / Wilson (tránh quán ít review lên quá cao)
- Tỷ lệ **verified reviews** (review gắn verified visit)
- Review freshness (gần đây)
- Reviewer trust score (weight)
- Tỷ lệ report / ẩn review

### (C) Supply health / Completeness (độ đầy đủ dữ liệu)

- Hồ sơ đầy đủ (ảnh, giờ mở, địa chỉ chuẩn)
- Có menu / số item menu
- Có QR check-in enabled
- Có owner verified (nếu có)

> V0: ưu tiên (A) + một phần (B,C) đơn giản. Sau đó tăng dần sophistication.
> 

## 4) Ranking vs Exploration (Fair exposure) — quy tắc tách lớp

### Ranking layer (cho intent rõ)

- Search results: ưu tiên relevance + quality.
- Không “ép” quán mới lên cao nếu không phù hợp query.

### Exploration layer (cho feed/home)

Tạo các **slot** riêng trong Home/Category để đảm bảo fair exposure:

- Slot: **New venues** (quán mới listed)
- Slot: **Low-data but eligible** (ít review nhưng hồ sơ đủ, có QR)
- Slot: **Hidden gems** (tỷ lệ quay lại/verified visits tốt, chưa nổi)

**Guardrails**

- Slot exploration vẫn có ngưỡng tối thiểu: không suspended, hồ sơ đủ, không có fraud signal.
- Exploration có quota theo khu vực + giới hạn tần suất lặp.

## 5) Candidate generation (tạo danh sách ứng viên)

Trước khi ranking, cần tạo danh sách quán ứng viên theo bề mặt:

- Nearby: radius + category filters
- Search: lexical + semantic (sau)
- Category: tag/category + open-now

V0 có thể bắt đầu bằng rules đơn giản:

- Nearby radius 1–3km (tuỳ mật độ)
- Boost cho open-now
- Exclude temporarily closed / suspended

## 6) Venue page (điểm chuyển đổi)

Vì North Star là verified visits, venue page cần thiết kế như “conversion page”:

- CTA chính: **Check-in (QR)**
- CTA phụ: Directions / Call / Save
- Hiển thị badge: Verified venue/owner, QR available
- Review section: tách Verified vs Unverified (v0: **Unverified ở tab riêng, ẩn mặc định**)
- Deals/Rewards: chỉ hiện khi có điều kiện redeem (v0: **unlock sau verified visit**)

## 7) Cold start (thiếu data) — chiến lược v0

V0 thường thiếu review, nên nên dùng tín hiệu thay thế:

- Completeness score (ảnh/giờ/menu)
- Verified owner/QR enabled
- Activity signals nhẹ (view/save)
- Ops curation (featured list địa phương)

## 8) Abuse / manipulation trong discovery

Các hành vi cần chặn (đặc biệt khi có paid highlight/voucher):

- Merchant tự tạo review giả → dùng verified-visit gating + reviewer trust
- Farm check-in → cooldown + token rotation
- Keyword stuffing (nhồi tag) → moderation + giới hạn tag

## Checklist quyết định cần chốt cho v0

1) Home v0 có những block nào? (Nearby, Trending, New, Deals…)

2) Search v0 ưu tiên lexical hay có semantic ngay?

3) Có tách tab Verified/Unverified reviews trên venue page không?

4) Boost rules cho quán có QR enabled / owner verified mức nào?

5) Exploration quota theo khu vực: bao nhiêu slot/bao nhiêu lần lặp?

---

### Subpages (giữ làm nơi triển khai chi tiết)

- Homepage Structure
- Discovery Blocks
- Search System
- Ranking Philosophy
- Fair Exposure System