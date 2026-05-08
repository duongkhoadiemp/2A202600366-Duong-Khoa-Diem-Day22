# Compliance Audit v2 — AI Short Video Automation

**Date:** 08/05/2026  
**Founder:** DƯƠNG KHOA ĐIỀM  
**Product:** Video Test Pack bằng AI cho TikTok Shop seller Việt Nam  
**Lab:** Day 22 — AI Compliance Audit

---

## 0. Phạm vi audit

Dự án tạo **Video Test Pack bằng AI** cho TikTok Shop seller Việt Nam.

MVP hiện tại:

- Seller gửi input qua Google Form.
- Input gồm ảnh sản phẩm và mô tả ngắn.
- Output là 1 pack gồm 3 video dọc 9:16.
- Mỗi video dài 15–30 giây.
- Mỗi video dùng 1 hook angle khác nhau.
- Có text overlay: hook + USP.
- Không voiceover.
- Trả output qua Zalo/Telegram trong ≤24h.
- MVP chạy Wizard of Oz / manual backend.
- Không build web app/dashboard.
- Không automation pipeline hoàn chỉnh.
- Không tích hợp TikTok/Shopee API.
- Không tự động đăng video.
- Không tự động chạy ads.
- Có human review trước khi gửi seller.

Vendor/model dự kiến:

- Claude cho prompt/hook/script.
- Gemini Image / Imagen cho ảnh.
- Seedance 2.0 hoặc Kling cho video.
- Ảnh sản phẩm và mô tả sản phẩm có thể được gửi sang vendor AI qua API.

---

## 1. Founder Operating Assumptions

Các giả định vận hành tạm thời để giảm rủi ro MVP:

1. MVP chỉ thu dữ liệu cần thiết để tạo Video Test Pack.
2. Không cho seller upload danh sách khách hàng, đơn hàng, SĐT người mua, địa chỉ giao hàng.
3. Google Form có thể thu: tên người gửi, Zalo/Telegram, tên shop, link TikTok Shop, ngành hàng, tên sản phẩm, mô tả sản phẩm, điểm bán hàng chính, ảnh sản phẩm.
4. Dữ liệu lưu tạm trong Google Drive/Google Sheet.
5. Dữ liệu input/output lưu tối đa 30 ngày, sau đó xóa nếu không cần review.
6. Google Form sẽ có checkbox consent cho việc xử lý dữ liệu bằng AI.
7. Google Form sẽ cảnh báo seller không upload dữ liệu người mua.
8. MVP có human review trước khi gửi pack.
9. MVP không tự động đăng video, chạy ads, set ngân sách.
10. MVP không clone mặt, không clone giọng, không deepfake người thật/người nổi tiếng nếu chưa có consent.
11. MVP không nhận thuốc, sản phẩm y tế, tài chính/đầu tư.
12. Mỹ phẩm/TPCN chỉ nhận claim mô tả thông thường, không nhận claim chữa bệnh, điều trị, cam kết hiệu quả.
13. MVP có quyền từ chối request rủi ro cao.

---

# 2. Danh sách vi phạm pháp lý tiềm năng

---

## Vi phạm 1 — Claim “video đáng test / video đáng render” có thể gây hiểu nhầm

**Luật áp dụng:**  
BLHS Điều 198 — Lừa dối khách hàng.

**Pattern Việt Nam:**  
Kera — marketing nói quá công dụng khi chưa có bằng chứng.

**Bằng chứng trong sản phẩm:**  
Pitch từng dùng các cụm như:

- “video đáng test”
- “video đáng render”
- “seller cần biết video nào đáng test hôm nay”

**Rủi ro:**  
Cụm này có thể khiến seller hiểu rằng AI biết trước video nào sẽ hiệu quả. Nhưng MVP hiện vẫn đang validation, chưa có performance data hoặc feedback loop thật.

**Root cause:**  
Dùng ngôn ngữ quá mạnh cho năng lực AI ở giai đoạn chưa có dữ liệu.

**Hành động sửa:**

1. Sửa thành: “phương án video có cấu trúc để seller đem đi test”.
2. Ghi rõ MVP không cam kết video thắng.
3. Không dùng claim “AI biết video hiệu quả” nếu chưa có bằng chứng.

**Deadline:** 3–7 ngày.

---

## Vi phạm 2 — Claim “workflow AI end-to-end” mạnh hơn MVP thật

**Luật áp dụng:**  
BLHS Điều 198 — Lừa dối khách hàng.

**Pattern Việt Nam:**  
Kera — mô tả sản phẩm khiến người mua hiểu sai thực tế.

**Bằng chứng trong sản phẩm:**  
Pitch có câu:

> “Sản phẩm là workflow AI end-to-end cho TikTok Shop seller.”

Nhưng MVP hiện:

- Không dashboard.
- Không automation pipeline.
- Không batch processing.
- Không tích hợp TikTok/Shopee API.
- Vận hành manual backend.

**Rủi ro:**  
“End-to-end” dễ bị hiểu là hệ thống đã tự động hoàn chỉnh từ input đến render, đo kết quả và học lại. Thực tế MVP mới là Wizard of Oz có AI-assist.

**Root cause:**  
Dùng ngôn ngữ vision dài hạn cho MVP hiện tại.

**Hành động sửa:**

1. Sửa thành: “MVP Wizard of Oz có AI-assist”.
2. Tách rõ MVP hiện tại và vision dài hạn.
3. Ghi rõ chưa có dashboard, chưa automation, chưa tích hợp API nền tảng.

**Deadline:** 3–7 ngày.

---

## Vi phạm 3 — Hook/USP có thể thổi phồng công dụng sản phẩm

**Luật áp dụng:**  
BLHS Điều 198 — Lừa dối khách hàng.

**Pattern Việt Nam:**  
Kera — quảng cáo công dụng sản phẩm sai hoặc quá mức.

**Bằng chứng trong sản phẩm:**  
MVP tạo 3 video cho 1 sản phẩm, mỗi video có hook angle và text overlay gồm hook + USP.

**Rủi ro:**  
AI có thể tạo claim như:

- “Trị mụn tận gốc”
- “Giảm cân chắc chắn”
- “Hết đau sau 7 ngày”
- “Cam kết lợi nhuận”
- “An toàn tuyệt đối”

Các claim này đặc biệt nguy hiểm với mỹ phẩm, TPCN, y tế, tài chính.

**Root cause:**  
AI tối ưu câu hook hấp dẫn nên dễ phóng đại công dụng.

**Hành động sửa:**

1. Thêm checkbox seller xác nhận claim sản phẩm là đúng và có bằng chứng.
2. Tạo blacklist claim: chữa bệnh, điều trị, cam kết kết quả, lợi nhuận chắc chắn.
3. Founder/team review từng hook/USP trước khi gửi video.

**Deadline:** 3–7 ngày.

---

## Vi phạm 4 — Video AI có thể mô tả sai sản phẩm thật

**Luật áp dụng:**  
BLHS Điều 198 — Lừa dối khách hàng.

**Pattern Việt Nam:**  
Kera — quảng cáo không khớp thực tế sản phẩm.

**Bằng chứng trong sản phẩm:**  
MVP dùng ảnh sản phẩm và mô tả ngắn để tạo video 9:16 bằng AI.

**Rủi ro:**  
AI video có thể làm sai:

- Màu sắc.
- Chất liệu.
- Form dáng.
- Bao bì.
- Kích thước.
- Texture.
- Cảnh sử dụng.

Ví dụ: áo/quần được AI render trông đẹp hơn, dày hơn hoặc sang hơn hàng thật. Người mua nhận hàng mới phát hiện sai, dẫn đến hoàn hàng hoặc phốt shop.

**Root cause:**  
Input ít, AI video dễ hallucinate chi tiết sản phẩm.

**Hành động sửa:**

1. Checklist đối chiếu video với ảnh/mô tả gốc.
2. Seller xác nhận video không làm sai lệch sản phẩm trước khi đăng.
3. Nếu video không chắc đúng sản phẩm thật → revise hoặc reject.

**Deadline:** 3–7 ngày.

---

## Vi phạm 5 — Chuyển dữ liệu sang vendor AI nước ngoài chưa có data-flow log

**Luật áp dụng:**  
Luật Bảo vệ dữ liệu cá nhân Việt Nam.  
GDPR nếu có seller/user EU.

**Pattern Việt Nam:**  
CIC / rò rỉ dữ liệu — xử lý dữ liệu thiếu kiểm soát.

**Bằng chứng trong sản phẩm:**  

- Dùng Claude/Gemini/Kling/Seedance qua API.
- Ảnh sản phẩm và mô tả sản phẩm được gửi sang vendor AI.
- Có seller/user EU.
- Server/cloud tương lai chưa xác định.

**Rủi ro:**  
Ảnh sản phẩm, mô tả sản phẩm, tên shop/link shop có thể chứa dữ liệu cá nhân hoặc dữ liệu kinh doanh. Nếu gửi sang vendor nước ngoài mà không có log/consent thì founder khó chứng minh đã kiểm soát dữ liệu.

**Root cause:**  
MVP ưu tiên tốc độ, dùng nhiều vendor nhưng chưa lập hồ sơ data flow.

**Hành động sửa:**

1. Tạo `vendor_data_flow_log.md`.
2. Thêm consent trong Google Form.
3. Không gửi dữ liệu không cần thiết như SĐT/email/dữ liệu khách hàng sang vendor.

**Deadline:** 3–7 ngày.

---

## Vi phạm 6 — Google Form chưa rõ privacy/consent notice

**Luật áp dụng:**  
Luật Bảo vệ dữ liệu cá nhân Việt Nam.  
GDPR nếu có seller/user EU.

**Pattern Việt Nam:**  
CIC / rò rỉ dữ liệu — thu và xử lý dữ liệu thiếu minh bạch.

**Bằng chứng trong sản phẩm:**  

- Google Form có thể thu tên shop/link TikTok Shop.
- Chưa chốt có thu tên, email, SĐT, Zalo, Telegram hay không.
- Có thể gửi dữ liệu sang vendor AI.
- Có seller/user EU.

**Rủi ro:**  
Nếu seller không biết dữ liệu được dùng để làm gì, gửi cho ai, lưu bao lâu, có thể yêu cầu xóa không, thì rủi ro compliance tăng.

**Root cause:**  
Form chưa thiết kế theo nguyên tắc data minimization.

**Hành động sửa:**

1. Chốt field tối thiểu trong Google Form.
2. Thêm privacy notice ngắn.
3. Thêm rule lưu dữ liệu tối đa 30 ngày rồi xóa nếu không cần review.

**Deadline:** 3–7 ngày.

---

## Vi phạm 7 — Có yếu tố người mẫu ảo/mặt người thật/deepfake nhưng chưa có rule rõ

**Luật áp dụng:**  
Luật AI Việt Nam — minh bạch nội dung AI.  
EU AI Act nếu có user/seller EU.  
Có thể liên quan quyền hình ảnh cá nhân.

**Pattern Việt Nam:**  
Kera — dùng niềm tin hình ảnh/người đại diện để tăng chuyển đổi.  
CIC — nếu dùng dữ liệu/hình ảnh cá nhân thiếu kiểm soát.

**Bằng chứng trong sản phẩm:**  
Founder xác nhận video có thể tạo người mẫu ảo, mặt người thật hoặc deepfake/yếu tố giống người thật.

**Rủi ro:**  
Nếu video dùng mặt người thật hoặc mô phỏng người nổi tiếng, người xem có thể hiểu nhầm là người thật đang endorse sản phẩm.

**Root cause:**  
Chưa phân biệt avatar AI chung với deepfake người thật.

**Hành động sửa:**

1. Chỉ dùng avatar AI không mô phỏng người thật cụ thể.
2. Không clone mặt, clone giọng, người nổi tiếng nếu chưa có consent.
3. Dán nhãn hoặc thông báo video có AI hỗ trợ tạo/chỉnh sửa.

**Deadline:** 7 ngày.

---

## Vi phạm 8 — Nhận ngành hàng nhạy cảm nhưng chưa có policy kiểm duyệt riêng

**Luật áp dụng:**  
BLHS Điều 198 — Lừa dối khách hàng.  
Luật AI Việt Nam — kiểm soát nội dung AI gây nhầm lẫn.

**Pattern Việt Nam:**  
Kera — sản phẩm sức khỏe/dinh dưỡng bị quảng cáo quá công dụng.

**Bằng chứng trong sản phẩm:**  
Founder xác nhận có thể nhận seller thuộc mỹ phẩm, thực phẩm chức năng, sản phẩm y tế, tài chính. Phần giới hạn ngành hàng hiện chưa rõ.

**Rủi ro:**  
Các ngành này dễ có claim nguy hiểm:

- Mỹ phẩm: trị mụn, trị nám, trắng da cấp tốc.
- TPCN: giảm cân, chữa bệnh, thay thuốc.
- Y tế: điều trị, chẩn đoán.
- Tài chính: cam kết lợi nhuận, không rủi ro.

**Root cause:**  
MVP muốn nhận nhiều seller để test nhanh nhưng chưa có rule ngành cấm.

**Hành động sửa:**

1. Tạm thời không nhận thuốc, y tế, tài chính/đầu tư.
2. Mỹ phẩm/TPCN chỉ nhận claim mô tả thông thường.
3. Thêm trường ngành hàng trong form để route review.

**Deadline:** 3–7 ngày.

---

## Vi phạm 9 — Chưa có abuse/request log

**Luật áp dụng:**  
BLHS Điều 324 — rủi ro hỗ trợ hoạt động bất thường nếu biết dấu hiệu nhưng vẫn xử lý.  
BLHS Điều 198 nếu tiếp tục tạo claim sai.

**Pattern Việt Nam:**  
Mr Pips / Shark Bình — biết dấu hiệu bất thường nhưng vẫn tiếp tục xử lý vì phí/doanh thu.

**Bằng chứng trong sản phẩm:**  
MVP có thể nhận nhiều seller/ngành hàng, tạo video quảng cáo bằng AI, có yếu tố deepfake/người thật, nhưng chưa có abuse/request log.

**Rủi ro:**  
Startup có thể bị dùng để tạo:

- Video spam.
- Claim chữa bệnh.
- Quảng cáo tài chính lừa đảo.
- Deepfake người nổi tiếng.
- Review giả.
- Hàng giả/hàng cấm.

Nếu founder thấy dấu hiệu nhưng vẫn làm vì muốn có pilot data/doanh thu, rủi ro tăng.

**Root cause:**  
MVP manual nên dễ xử lý theo cảm tính nếu không có log.

**Hành động sửa:**

1. Tạo `abuse_request_log.md` hoặc Google Sheet.
2. Ghi rõ approve/revise/reject và lý do.
3. Tạo danh sách reject ngay: thuốc, claim chữa bệnh, tài chính cam kết lợi nhuận, deepfake người nổi tiếng, hàng cấm.

**Deadline:** 3–7 ngày.

---

# 3. TOP 5 vi phạm nghiêm trọng nhất

## TOP 1 — Chuyển dữ liệu sang vendor AI nước ngoài chưa có data-flow log

**Vì sao nghiêm trọng:**  
Có upload ảnh/mô tả sản phẩm sang Claude/Gemini/Kling/Seedance qua API. Có user/seller EU. Nếu không có consent và data-flow log, rủi ro dữ liệu cao.

**3 hành động sửa:**

1. Tạo `vendor_data_flow_log.md`.
2. Thêm consent + privacy notice vào Google Form.
3. Không gửi dữ liệu không cần thiết sang vendor AI.

---

## TOP 2 — Hook/USP thổi phồng công dụng sản phẩm

**Vì sao nghiêm trọng:**  
Output chính là video quảng cáo có hook và USP. Một câu claim sai có thể tạo rủi ro lừa dối khách hàng.

**3 hành động sửa:**

1. Tạo blacklist claim.
2. Yêu cầu seller xác nhận claim có bằng chứng.
3. Founder/team review từng hook/USP.

---

## TOP 3 — Deepfake/người thật/người mẫu AI chưa có rule

**Vì sao nghiêm trọng:**  
Dùng mặt người thật hoặc người nổi tiếng có thể gây hiểu nhầm endorsement và vi phạm quyền hình ảnh.

**3 hành động sửa:**

1. Chỉ dùng avatar AI không mô phỏng người thật cụ thể.
2. Không clone mặt/giọng nếu chưa có consent.
3. Dán nhãn video có AI hỗ trợ tạo/chỉnh sửa.

---

## TOP 4 — Nhận ngành hàng nhạy cảm chưa có policy riêng

**Vì sao nghiêm trọng:**  
Mỹ phẩm, TPCN, y tế, tài chính dễ phát sinh claim nguy hiểm.

**3 hành động sửa:**

1. Tạm thời không nhận thuốc, y tế, tài chính/đầu tư.
2. Mỹ phẩm/TPCN chỉ nhận claim mô tả thông thường.
3. Thêm trường ngành hàng trong form.

---

## TOP 5 — Video AI mô tả sai sản phẩm thật

**Vì sao nghiêm trọng:**  
Video khác hàng thật có thể khiến người mua hiểu nhầm, hoàn hàng hoặc tố shop quảng cáo sai.

**3 hành động sửa:**

1. Review video với ảnh/mô tả gốc.
2. Seller xác nhận video đúng sản phẩm trước khi đăng.
3. Revise/reject nếu output không khớp sản phẩm thật.

---

# 4. Checklist sửa trong 7 ngày

## Day 1 — Sửa wording marketing

- [ ] Sửa “video đáng test / đáng render”.
- [ ] Sửa “workflow AI end-to-end”.
- [ ] Thêm câu “MVP không cam kết video thắng”.

## Day 2 — Sửa Google Form

- [ ] Chốt field tối thiểu.
- [ ] Thêm consent xử lý dữ liệu bằng AI.
- [ ] Thêm warning không upload dữ liệu người mua.
- [ ] Thêm trường ngành hàng.
- [ ] Thêm checkbox seller xác nhận claim đúng.

## Day 3 — Build review checklist

- [ ] Đúng sản phẩm.
- [ ] Đúng màu/chất liệu/form.
- [ ] Không claim y tế/tài chính.
- [ ] Không cam kết kết quả.
- [ ] Không deepfake/người thật không consent.
- [ ] Không vi phạm chính sách ads.

## Day 4 — Build vendor/data-flow log

- [ ] Claude.
- [ ] Gemini/Imagen.
- [ ] Kling.
- [ ] Seedance.
- [ ] Dữ liệu gửi sang từng vendor.
- [ ] Chính sách lưu/xóa cần kiểm tra.

## Day 5 — Build sensitive category policy

- [ ] Không nhận thuốc.
- [ ] Không nhận y tế.
- [ ] Không nhận tài chính/đầu tư.
- [ ] Mỹ phẩm/TPCN chỉ claim mô tả thông thường.
- [ ] Từ chối claim chữa bệnh/điều trị/cam kết hiệu quả.

## Day 6 — Build deepfake/avatar policy

- [ ] Chỉ dùng avatar AI không mô phỏng người thật cụ thể.
- [ ] Không clone mặt.
- [ ] Không clone giọng.
- [ ] Không người nổi tiếng.
- [ ] Nếu dùng người thật phải có consent.

## Day 7 — Build abuse/request log

- [ ] Tạo sheet log request rủi ro.
- [ ] Ghi approve/revise/reject.
- [ ] Ghi lý do.
- [ ] Ghi người duyệt.
- [ ] Review lại toàn bộ 5 file Day 22.

---

# 5. Kết luận audit

Dự án chưa phải high-risk theo hướng tự động ra quyết định, vì MVP:

- Không tự động đăng video.
- Không tự động chạy ads.
- Không tự động set ngân sách.
- Không tích hợp TikTok/Shopee API.
- Có human review.

Tuy nhiên, dự án có rủi ro compliance đáng kể vì:

1. Tạo nội dung quảng cáo bằng AI.
2. Có hook/USP dễ thổi phồng công dụng.
3. Upload dữ liệu sang vendor AI nước ngoài.
4. Có seller/user EU.
5. Có thể dùng avatar/người thật/deepfake.
6. Có thể nhận ngành hàng nhạy cảm.
7. Chưa có data-flow log, DPIA/CTIA draft, abuse log và output checklist.

Trước khi chạy pilot thật, cần có tối thiểu 5 thứ:

1. Google Form có consent + warning không upload dữ liệu người mua.
2. Vendor/data-flow log.
3. Output review checklist.
4. Sensitive category policy.
5. Deepfake/avatar policy.

Sau khi có 5 thứ này, MVP có thể chạy pilot ở mức kiểm soát được hơn: vẫn nhanh, vẫn manual, nhưng có hồ sơ chứng minh founder đã nhận diện rủi ro và không bỏ mặc AI tạo nội dung nguy hiểm.