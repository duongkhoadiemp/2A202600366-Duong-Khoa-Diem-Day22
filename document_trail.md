# Document Trail — AI Short Video Automation

**Date:** 08/05/2026  
**Người rà soát:** DƯƠNG KHOA ĐIỀM  
**Workshop:** WS3 — Hồ sơ chứng cứ bảo vệ founder

---

## Phạm vi rà soát

Bản document trail này dùng cho MVP **Video Test Pack cho TikTok Shop seller**.

MVP hiện tại:

- Nhận input qua Google Form.
- Input gồm ảnh sản phẩm và mô tả ngắn.
- Output là 1 Video Test Pack gồm 3 video dọc 9:16.
- Mỗi video dài 15–30 giây, dùng 1 hook angle khác nhau.
- Có text overlay: hook + USP.
- Không voiceover.
- Trả output qua Zalo/Telegram trong ≤24h.
- Không build web app/dashboard riêng.
- Không automation pipeline hoàn chỉnh.
- Không tích hợp TikTok/Shopee API.
- Có human review trước khi gửi pack.
- Không tự động đăng video hoặc chạy ads.

Một số phần dưới đây là **Founder Operating Assumptions** — tức quyết định vận hành tạm thời cho MVP để giảm rủi ro compliance, chưa phải hồ sơ pháp lý đã hoàn tất.

---

# 1. Bảng đối chiếu 5 loại hồ sơ

| # | Loại hồ sơ | Mục đích bảo vệ | Status | Link/Path hiện tại | Deadline build |
|---|---|---|---|---|---|
| 1 | Nhật ký kiểm thử claim AI | Chống rủi ro Điều 198: video/hook/USP nói quá công dụng sản phẩm | ✗ Chưa có hồ sơ riêng | Chưa có. Tạm dựa vào `marketing_claims_audit.md` cho claim cấp pitch, chưa có log cho từng video output | Build bản v1 trong 7 ngày |
| 2 | Hồ sơ rà soát vendor | Chống rủi ro dữ liệu/vendor: Claude, Gemini, Kling, Seedance xử lý ảnh/mô tả sản phẩm | ✗ Chưa có | Chưa có vendor/data-flow log riêng | Build bản v1 trong 7 ngày |
| 3 | Nhật ký giám sát request/lạm dụng bất thường | Chống rủi ro user dùng sản phẩm để spam, claim sai, deepfake, hàng cấm, lừa đảo | ✗ Chưa có | Chưa có abuse/request log | Build bản v1 trong 7 ngày |
| 4 | DPIA / CTIA | Tuân thủ dữ liệu cá nhân và chuyển dữ liệu ra nước ngoài | ✗ Chưa có | Chưa có DPIA/CTIA draft | Build bản nháp trong 14 ngày |
| 5 | Phê duyệt nội dung marketing/output | Chống rủi ro founder biết claim sai nhưng vẫn cho public | △ Có một phần | Đã có `marketing_claims_audit.md`, nhưng chưa có quy trình duyệt từng Video Test Pack | Build checklist duyệt output trong 7 ngày |

---

# 2. Đánh giá từng loại hồ sơ

## 2.1. Nhật ký kiểm thử claim AI

**Status:** Chưa có hồ sơ riêng.

Hiện tại dự án đã có `marketing_claims_audit.md` để rà soát claim trong pitch và Twitter pitch. Tuy nhiên, đó mới là claim ở cấp marketing/fundraising. MVP vẫn cần một log riêng cho từng Video Test Pack.

### Vì sao cần?

Video output có thể chứa hook, USP hoặc hình ảnh khiến người xem hiểu sai về sản phẩm. Rủi ro đặc biệt cao nếu ngành hàng là:

- Mỹ phẩm.
- Thực phẩm chức năng.
- Sản phẩm y tế.
- Tài chính/đầu tư.
- Sản phẩm có claim công dụng mạnh.

### Template cần build

```md
## AI Claim Test Log

**Request ID:**  
**Ngày tạo pack:**  
**Tên shop:**  
**Sản phẩm:**  
**Ngành hàng:**  
**Video số:** 1 / 2 / 3  

### Checklist kiểm tra
- [ ] Video đúng sản phẩm thật
- [ ] Không sai màu/chất liệu/kích thước/bao bì
- [ ] Hook không phóng đại công dụng
- [ ] USP có trong mô tả seller cung cấp
- [ ] Không claim chữa bệnh/điều trị
- [ ] Không cam kết kết quả chắc chắn
- [ ] Không dùng mặt/người thật khi chưa có quyền
- [ ] Không vi phạm chính sách ads nền tảng

**Kết luận:** Pass / Revise / Reject  
**Người review:**  
**Ghi chú sửa:**  
```

---

## 2.2. Hồ sơ rà soát vendor

**Status:** Chưa có.

Dự án dự kiến dùng:

- Claude cho prompt.
- Gemini Image / Imagen cho ảnh.
- Seedance 2.0 hoặc Kling cho video.

Founder xác nhận ảnh sản phẩm và mô tả sản phẩm có thể được upload sang các vendor này qua API.

### Vì sao cần?

Đây là hồ sơ quan trọng vì có rủi ro:

- Chuyển dữ liệu ra nước ngoài.
- Vendor lưu hoặc xử lý dữ liệu input.
- Không rõ dữ liệu có được dùng để train model hay không.
- Không rõ vị trí xử lý/lưu trữ dữ liệu.
- Không rõ cơ chế xóa dữ liệu.

### Template cần build

| Vendor | Dùng để làm gì | Dữ liệu gửi sang | Có dữ liệu cá nhân không? | Quốc gia/vùng xử lý | Có policy xóa/lưu data không? | Risk | Action |
|---|---|---|---|---|---|---|---|
| Claude | Tạo prompt/hook/script | Mô tả sản phẩm, điểm bán hàng chính | Có thể có nếu seller nhập thông tin cá nhân | Chưa xác nhận | Chưa xác nhận | Medium | Rà ToS + Data Policy |
| Gemini / Imagen | Xử lý/tạo ảnh | Ảnh sản phẩm | Có thể có nếu ảnh chứa người thật | Chưa xác nhận | Chưa xác nhận | Medium/High | Không upload ảnh chứa người thật nếu chưa có quyền |
| Kling / Seedance | Tạo video | Prompt, ảnh sản phẩm, mô tả sản phẩm | Có thể có | Chưa xác nhận | Chưa xác nhận | Medium/High | Cần rule lưu/xóa dữ liệu |

---

## 2.3. Nhật ký giám sát request/lạm dụng bất thường

**Status:** Chưa có.

MVP hiện chưa có hệ thống tự động phát hiện abuse. Vì chạy Wizard of Oz/manual backend, có thể dùng Google Sheet để ghi log thủ công.

### Vì sao cần?

Dự án có thể bị user dùng để tạo:

- Video spam.
- Claim sai về sản phẩm.
- Quảng cáo thuốc/sản phẩm chữa bệnh.
- Quảng cáo tài chính rủi ro.
- Deepfake/người thật không consent.
- Nội dung lừa đảo hoặc gây nhầm lẫn.

### Template cần build

| Request ID | Ngày | Tên shop | Ngành hàng | Dấu hiệu rủi ro | Mức rủi ro | Quyết định | Người duyệt | Ghi chú |
|---|---|---|---|---|---|---|---|---|
| REQ-001 | ... | ... | Mỹ phẩm | Claim trị mụn/chữa bệnh | High | Reject / Revise | Founder | Yêu cầu sửa claim |
| REQ-002 | ... | ... | Tài chính | Cam kết lợi nhuận | High | Reject | Founder | Không nhận ngành tài chính |

---

## 2.4. DPIA / CTIA

**Status:** Chưa có.

Cần có bản nháp sớm vì MVP có các yếu tố:

- Target TikTok Shop seller Việt Nam.
- Có thể thu thông tin liên hệ seller.
- Có thu tên shop/link TikTok Shop.
- Có nhận ảnh sản phẩm/mô tả sản phẩm.
- Có gửi dữ liệu sang vendor AI nước ngoài qua API.
- Có yếu tố seller/user EU.

### Vì sao cần?

Nếu Google Form thu tên, email, số điện thoại, Zalo/Telegram hoặc dữ liệu gắn với cá nhân/hộ kinh doanh, dự án có xử lý dữ liệu cá nhân. Nếu dữ liệu được gửi sang Claude/Gemini/Kling/Seedance, cần xem xét rủi ro chuyển dữ liệu ra nước ngoài.

### Template bản nháp cần build

```md
## DPIA / CTIA Draft

### 1. Dữ liệu thu thập
- Tên người gửi:
- Zalo/Telegram:
- Tên shop:
- Link TikTok Shop:
- Ngành hàng:
- Ảnh sản phẩm:
- Mô tả sản phẩm:
- Điểm bán hàng chính:

### 2. Mục đích xử lý
Tạo Video Test Pack gồm 3 video/hook để seller test trên TikTok Shop.

### 3. Vendor nhận dữ liệu
- Claude:
- Gemini / Imagen:
- Kling:
- Seedance:

### 4. Rủi ro
- Dữ liệu được gửi sang vendor nước ngoài.
- Ảnh sản phẩm có thể chứa người thật/thương hiệu.
- Output có thể gây nhầm lẫn nếu claim sai.
- Có yếu tố user/seller EU.

### 5. Biện pháp giảm thiểu
- Thu dữ liệu tối thiểu.
- Không nhận dữ liệu khách hàng/người mua.
- Có checkbox consent trong Google Form.
- Có human review output.
- Lưu dữ liệu tối đa 30 ngày.
- Xóa file trung gian nếu không cần review.
```

---

## 2.5. Phê duyệt nội dung marketing/output

**Status:** Có một phần.

Đã có `marketing_claims_audit.md` để rà soát claim trong pitch. Tuy nhiên, MVP còn cần quy trình duyệt từng output video trước khi gửi seller.

### Vì sao cần?

Vì sản phẩm tạo video quảng cáo, mỗi output có thể trở thành nội dung public trên TikTok Shop. Nếu video chứa claim sai, founder cần chứng minh đã có quy trình review chứ không bỏ mặc AI tạo gì cũng gửi.

### Template cần build

```md
## Output Approval Checklist

**Request ID:**  
**Tên shop:**  
**Sản phẩm:**  
**Ngành hàng:**  
**Ngày review:**  
**Người review:**  

### Checklist
- [ ] Sản phẩm trong video đúng với ảnh/mô tả seller gửi
- [ ] Không sai màu/chất liệu/kích thước/bao bì
- [ ] Text overlay không nói quá công dụng
- [ ] Không có claim chữa bệnh/điều trị
- [ ] Không có claim tài chính/lợi nhuận
- [ ] Không dùng mặt người thật/người nổi tiếng
- [ ] Nếu có avatar/người mẫu AI, không mô phỏng người thật cụ thể
- [ ] Không tạo cảm giác video là bằng chứng thực tế nếu chỉ là AI-generated
- [ ] Có thể gửi seller

**Decision:** Approve / Revise / Reject  
**Founder sign-off:**  
```

---

# 3. TOP 1 ưu tiên

## TOP 1: Hồ sơ rà soát vendor + DPIA/CTIA mini

**Loại:**  
#2 — Hồ sơ rà soát vendor  
kết hợp với  
#4 — DPIA / CTIA draft

## Lý do chọn

Đây là rủi ro lớn nhất hiện tại vì MVP có gửi ảnh sản phẩm và mô tả sản phẩm sang vendor AI nước ngoài qua API. Ngoài ra, dự án có khả năng thu thông tin seller Việt Nam, có yếu tố seller/user EU, và có thể tạo video AI có người mẫu/avatar. Nếu không có hồ sơ data flow, founder rất khó chứng minh dữ liệu được xử lý có kiểm soát.

---

# 4. Kế hoạch build trong 1 tuần

## Người chịu trách nhiệm

**DƯƠNG KHOA ĐIỀM — Founder / Product Owner**

## Tần suất cập nhật

- Vendor/data-flow log: cập nhật mỗi khi thêm hoặc đổi vendor/model.
- DPIA/CTIA draft: cập nhật khi đổi luồng dữ liệu hoặc bắt đầu pilot thật.
- Output approval checklist: dùng cho từng Video Test Pack.
- Abuse/request log: cập nhật hằng tuần hoặc ngay khi có request rủi ro cao.
- Claim test log: dùng cho từng output có claim công dụng sản phẩm.

---

# 5. Sample kế hoạch 7 ngày

## Day 1 — Chốt dữ liệu Google Form

- Chỉ thu dữ liệu tối thiểu.
- Không thu dữ liệu khách hàng/người mua.
- Thêm warning: không upload số điện thoại, địa chỉ, đơn hàng, CCCD, dữ liệu cá nhân người mua.
- Thêm checkbox consent xử lý dữ liệu bằng AI.

## Day 2 — Lập vendor/data-flow log

- Liệt kê Claude, Gemini/Imagen, Kling, Seedance.
- Ghi rõ vendor nào nhận dữ liệu gì.
- Ghi rõ dữ liệu nào có thể chứa thông tin cá nhân.
- Ghi trạng thái ToS/Data Policy: chưa rà / đã rà / cần luật sư.

## Day 3 — Viết DPIA/CTIA draft

- Mô tả dữ liệu thu.
- Mô tả mục đích xử lý.
- Mô tả vendor nhận dữ liệu.
- Mô tả rủi ro và biện pháp giảm thiểu.

## Day 4 — Tạo output approval checklist

- Checklist đúng sản phẩm.
- Checklist không sai màu/chất liệu.
- Checklist không claim y tế/tài chính.
- Checklist không deepfake/người thật không consent.

## Day 5 — Tạo sensitive category rule

- Không nhận thuốc.
- Không nhận sản phẩm y tế.
- Không nhận tài chính/đầu tư.
- Mỹ phẩm/TPCN chỉ nhận claim mô tả thông thường.
- Không nhận claim chữa bệnh, điều trị, cam kết hiệu quả.

## Day 6 — Tạo abuse/request log

- Log request bị reject/revise.
- Ghi lý do reject.
- Ghi người duyệt.
- Ghi action đã làm.

## Day 7 — Review lại với WS1 + WS2

- Đối chiếu claim marketing.
- Đối chiếu territorial scope.
- Chốt TOP rủi ro còn mở.
- Chuẩn bị đầu vào cho `compliance_audit_v2.md`.

---

# 6. Founder Operating Assumptions

Các giả định vận hành sau được dùng để giảm rủi ro trong MVP:

1. MVP chỉ thu dữ liệu cần thiết để tạo Video Test Pack.
2. MVP không nhận dữ liệu khách hàng/người mua cuối.
3. MVP không tự động đăng video hoặc chạy ads.
4. MVP có human review trước khi gửi output.
5. MVP có quyền từ chối request rủi ro cao.
6. MVP không clone mặt, không clone giọng, không deepfake người thật cụ thể nếu chưa có consent rõ ràng.
7. MVP không nhận thuốc, sản phẩm y tế, tài chính/đầu tư.
8. Mỹ phẩm và thực phẩm chức năng chỉ được dùng claim mô tả thông thường, không claim chữa bệnh/điều trị/cam kết hiệu quả.
9. Dữ liệu input/output lưu tối đa 30 ngày trong giai đoạn MVP, sau đó xóa nếu không cần phục vụ review.
10. Mọi vendor AI phải được ghi trong vendor/data-flow log trước khi dùng cho request thật.

---

# 7. Kết luận WS3

Hiện dự án chưa có đầy đủ 5 loại hồ sơ chứng cứ. Rủi ro lớn nhất không nằm ở việc thiếu dashboard hay automation, mà nằm ở việc:

1. Có gửi dữ liệu sang vendor AI nước ngoài.
2. Có tạo video quảng cáo có thể gây claim sai.
3. Có khả năng nhận ngành hàng nhạy cảm.
4. Có yếu tố user/seller EU.
5. Có thể dùng người mẫu/avatar/deepfake nếu không kiểm soát.

Vì vậy, ưu tiên số 1 trong 1 tuần tới là build **vendor/data-flow log + DPIA/CTIA draft**, sau đó mới mở rộng sang claim test log, abuse log và output approval checklist.
