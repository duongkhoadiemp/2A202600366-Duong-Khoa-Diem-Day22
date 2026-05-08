# Territorial Scope — AI Short Video Automation

**Date:** 08/05/2026  
**Người rà soát:** DƯƠNG KHOA ĐIỀM  
**Workshop:** WS2 — 3 câu hỏi xác định luật áp dụng

---

## Phạm vi rà soát

Bản rà soát này dựa trên các tài liệu hiện có của dự án và phần xác nhận trực tiếp của founder.

Nguồn đã dùng:

1. `submissionn.md`
2. `Hypothesis.md`
3. `MVP Boundary.md`
4. `PRD Skeleton.md`
5. `marketing_claims_audit.md`
6. Founder confirmation ngày 08/05/2026

Dự án hiện là MVP **Video Test Pack bằng AI cho TikTok Shop seller**. Seller gửi input qua Google Form gồm ảnh sản phẩm và mô tả ngắn. Output là 1 pack gồm 3 video dọc 9:16, mỗi video 15–30 giây, mỗi video dùng 1 hook angle khác nhau, có text overlay hook + USP, không voiceover, trả qua Zalo/Telegram trong ≤24h.

MVP hiện chưa build web app/dashboard, chưa automation pipeline hoàn chỉnh, chưa batch processing tự động, chưa tích hợp TikTok/Shopee API, không tự động đăng video, không tự động chạy ads và có human review trước khi gửi seller.

---

# Câu hỏi 1: User EU?

## 1.1. Có user/seller EU hiện tại hoặc trong pilot không?

**Trả lời:** Có.

Founder xác nhận hiện tại hoặc pilot sắp tới có seller/user ở EU.

## 1.2. Có kế hoạch mở rộng EU trong 12 tháng tới không?

**Trả lời:** Chưa biết.

Hiện chưa có roadmap rõ ràng về việc mở rộng sang EU trong 12 tháng tới.

## 1.3. Kết luận EU AI Act / GDPR

**Kết luận:** EU scope = **YES / NEED LEGAL REVIEW**

Dù chưa chắc mở rộng EU trong 12 tháng, việc đã có seller/user EU khiến dự án không nên kết luận “EU không áp dụng”. Cần rà soát tối thiểu ở mức dữ liệu cá nhân, consent, nội dung AI, deepfake/avatar và minh bạch nội dung AI.

## 1.4. Hành động cần làm

1. Ghi lại seller/user EU là ai, ở quốc gia nào.
2. Xác định dữ liệu nào của seller/user EU được thu.
3. Không thu dữ liệu cá nhân EU quá mức cần thiết.
4. Thêm privacy/consent notice trong Google Form.
5. Không tạo deepfake/người thật/người nổi tiếng nếu chưa có consent rõ ràng.
6. Thông báo hoặc dán nhãn khi video có AI hỗ trợ tạo/chỉnh sửa.

---

# Câu hỏi 2: Dữ liệu Việt Nam?

## 2.1. Dự án có xử lý dữ liệu seller Việt Nam không?

**Kết luận:** Có khả năng rất cao.

Target user trong tài liệu là TikTok Shop seller Việt Nam, có từ 10 SKU trở lên và đăng video thường xuyên. MVP cần recruit khoảng 20–30 TikTok seller để test. Vì vậy, dù chưa có customer list chính thức, phạm vi sản phẩm rõ ràng nhắm đến seller Việt Nam.

## 2.2. Các loại dữ liệu đang hoặc sẽ xử lý

### Nhóm 1 — Dữ liệu input sản phẩm

**Trạng thái:** Có.

Dữ liệu gồm:

1. Ảnh sản phẩm.
2. Mô tả ngắn.
3. Tên sản phẩm.
4. Điểm bán hàng chính.

**Mức rủi ro:** Trung bình.

**Lý do:** Đây chủ yếu là dữ liệu sản phẩm/dữ liệu kinh doanh. Tuy nhiên, ảnh sản phẩm có thể chứa mặt người thật, thông tin cá nhân, thương hiệu nhạy cảm hoặc claim y tế/tài chính.

---

### Nhóm 2 — Dữ liệu shop

**Trạng thái:** Có.

Founder xác nhận Google Form có thu tên shop hoặc link TikTok Shop.

Ví dụ:

1. Tên shop.
2. Link TikTok Shop.
3. Ngành hàng.
4. SKU/sản phẩm muốn tạo video.

**Mức rủi ro:** Trung bình.

**Lý do:** Tên shop/link shop có thể gắn với cá nhân hoặc hộ kinh doanh nhỏ. Không nên public hoặc gửi sang vendor nếu không cần thiết.

---

### Nhóm 3 — Dữ liệu liên hệ seller

**Trạng thái:** Chưa biết.

Founder chưa xác nhận Google Form có thu tên, email, số điện thoại, Zalo, Telegram hay không.

**Kết luận:** Cần chốt trước khi chạy pilot.

Nếu có thu tên/email/SĐT/Zalo/Telegram thì đây là dữ liệu cá nhân rõ ràng và PDPL áp dụng.

**Action:** Trước khi chạy form thật, cần chốt tối thiểu các trường:

- Tên người gửi: Có/Không
- Email: Có/Không
- SĐT/Zalo/Telegram: Có/Không
- Tên shop/link shop: Có
- Quốc gia của seller: Nên có, vì đã có user EU

---

### Nhóm 4 — Dữ liệu khách hàng của seller

**Trạng thái:** Không.

Founder xác nhận seller không được upload:

1. Danh sách khách hàng.
2. Đơn hàng.
3. Số điện thoại người mua.
4. Địa chỉ giao hàng.
5. Lịch sử mua hàng.

**Mức rủi ro:** Giảm đáng kể.

**Quy tắc cần ghi trong form:**  
“Không upload danh sách khách hàng, số điện thoại người mua, địa chỉ giao hàng, mã đơn hàng hoặc dữ liệu cá nhân của người mua.”

---

### Nhóm 5 — Dữ liệu output AI

**Trạng thái:** Có.

Output gồm:

1. 3 video dọc 9:16.
2. Mỗi video 15–30 giây.
3. Mỗi video có 1 hook angle khác nhau.
4. Có text overlay hook + USP.
5. Không voiceover.

**Mức rủi ro:** Trung bình đến cao, tùy ngành hàng.

**Lý do:** Đây là nội dung quảng cáo do AI hỗ trợ tạo. Nếu hook hoặc USP nói quá công dụng sản phẩm, đặc biệt với mỹ phẩm, thực phẩm chức năng, thuốc, y tế hoặc tài chính, có thể gây nhầm lẫn cho người xem.

---

## 2.3. Có chuyển dữ liệu ra nước ngoài không?

**Kết luận:** Có.

Founder xác nhận:

1. Dùng Claude/Gemini/Kling/Seedance bằng API.
2. Ảnh sản phẩm và mô tả sản phẩm của seller có thể được upload sang Claude/Gemini/Kling/Seedance.
3. Server/cloud tương lai chưa xác định; khi lớn mạnh sẽ thuê cloud.

Theo PRD, model selection gồm:

- Image: Gemini Image / Imagen.
- Video: Seedance 2.0 hoặc Kling.
- LLM: Claude cho prompt.

Vì các vendor/model này không phải hệ thống nội bộ đặt tại Việt Nam, cần xem đây là rủi ro chuyển dữ liệu ra nước ngoài hoặc xử lý bởi bên thứ ba nước ngoài.

## 2.4. Kết luận PDPL / CTIA

### PDPL áp dụng?

**Kết luận:** Có khả năng áp dụng.

**Lý do:**

- Target user là TikTok Shop seller Việt Nam.
- Có thu tên shop/link TikTok Shop.
- Có thể thu thông tin liên hệ seller.
- Có xử lý ảnh sản phẩm, mô tả sản phẩm, output video và dữ liệu vận hành request.
- Nếu seller là cá nhân/hộ kinh doanh, nhiều dữ liệu shop có thể gắn với cá nhân.

### Có cần CTIA?

**Kết luận:** Có khả năng cần CTIA.

**Lý do:**

- Ảnh sản phẩm và mô tả sản phẩm được upload sang Claude/Gemini/Kling/Seedance.
- Các vendor AI được dùng qua API.
- Có yếu tố user EU.
- Server/cloud tương lai chưa xác định.

### Có cần DPIA?

**Kết luận:** Có khả năng cần DPIA khi bắt đầu pilot thật.

**Lý do:**

- Nếu Google Form thu tên, email, SĐT, Zalo, Telegram hoặc định danh seller, thì dự án có xử lý dữ liệu cá nhân.
- Nếu có user EU, cần cẩn trọng với consent, data minimization và mục đích xử lý.

---

# Câu hỏi 3: Tầng rủi ro Luật AI Việt Nam

## 3.1. Mô tả hệ thống AI

Input:

1. Ảnh sản phẩm.
2. Mô tả ngắn.
3. Tên sản phẩm.
4. Điểm bán hàng chính.
5. Tên shop hoặc link TikTok Shop.

Output:

1. 3 video dọc 9:16.
2. Mỗi video 15–30 giây.
3. Mỗi video dùng 1 hook angle khác nhau.
4. Có text overlay hook + USP.
5. Không voiceover.
6. Có thể có người mẫu ảo / mặt người thật / deepfake hoặc yếu tố giống người thật — founder xác nhận có, nhưng chưa mô tả chi tiết loại nào.

Vận hành:

1. Nhận input qua Google Form.
2. Tạo output bằng AI tools qua API.
3. Có review thủ công trước khi gửi pack.
4. Trả output qua Zalo/Telegram.
5. Không tự động đăng video lên TikTok.
6. Không tự động chạy ads.
7. Không tích hợp TikTok/Shopee API trong MVP.

## 3.2. AI có thay thế quyết định của con người không?

**Kết luận:** Không trong MVP hiện tại.

**Lý do:**

- Không tự động đăng video.
- Không tự động chạy ads.
- Không tự động set ngân sách.
- Không tích hợp TikTok/Shopee API.
- Founder xác nhận có review thủ công từng video trước khi gửi seller.
- Seller vẫn là người quyết định có đăng video hay không.

**Rủi ro tăng nếu sau này:**

1. Hệ thống tự động đăng video.
2. Hệ thống tự động chạy ads.
3. Hệ thống tự động chọn ngân sách.
4. Hệ thống tự động target khách hàng.
5. Hệ thống tự động tối ưu hook dựa trên dữ liệu người mua mà không có người duyệt.

## 3.3. AI có tạo nội dung có thể gây nhầm lẫn không?

**Kết luận:** Có.

**Lý do:**

Dự án tạo video quảng cáo cho sản phẩm thương mại. Nội dung có hook, USP và hình ảnh/video AI. Người xem có thể hiểu nhầm nếu:

1. Video AI làm sản phẩm trông đẹp hơn thực tế.
2. Chất liệu, màu sắc, kích thước, bao bì sản phẩm bị sai.
3. Hook nói quá công dụng sản phẩm.
4. USP không đúng với mô tả thật.
5. Video tạo người mẫu ảo / mặt người thật / deepfake mà không dán nhãn.
6. Ngành hàng là mỹ phẩm, thực phẩm chức năng, thuốc, y tế hoặc tài chính.

## 3.4. Có dùng dữ liệu nhạy cảm không?

**Kết luận hiện tại:** Chưa có bằng chứng dùng dữ liệu nhạy cảm của người mua cuối, nhưng có rủi ro phát sinh.

**Điểm an toàn hiện có:**

- Không nhận danh sách khách hàng.
- Không nhận đơn hàng.
- Không nhận số điện thoại người mua.
- Không nhận địa chỉ giao hàng.
- Không tích hợp TikTok/Shopee API.

**Điểm cần kiểm soát:**

- Google Form chưa chốt có thu thông tin liên hệ seller không.
- Có nhận ảnh sản phẩm; ảnh có thể chứa mặt người thật hoặc thông tin cá nhân.
- Có tạo người mẫu ảo / mặt người thật / deepfake hoặc yếu tố giống người thật.
- Có nhận ngành hàng mỹ phẩm, thực phẩm chức năng, sản phẩm y tế, tài chính.

## 3.5. Phân loại tầng rủi ro

**Phân loại đề xuất:** Trung bình, có điều kiện kiểm soát chặt.

**Lý do:**

Dự án là generative AI tạo nội dung quảng cáo/video cho TikTok Shop. Hệ thống không trực tiếp quyết định tuyển dụng, tín dụng, y tế, giáo dục, hành pháp hoặc tài chính cá nhân. Tuy nhiên, output là nội dung AI có thể gây nhầm lẫn cho người xem, đặc biệt vì:

1. Có tạo video quảng cáo.
2. Có hook và USP.
3. Có khả năng dùng người mẫu ảo/mặt người thật/deepfake.
4. Có nhận ngành hàng nhạy cảm như mỹ phẩm, thực phẩm chức năng, y tế, tài chính.
5. Ảnh sản phẩm và mô tả sản phẩm được gửi sang vendor AI nước ngoài.

**Ghi chú quan trọng:**  
Nếu sản phẩm nhận các ngành hàng y tế, thuốc, thực phẩm chức năng, tài chính, hoặc tạo deepfake/người thật mà không kiểm soát rõ, một số use case cụ thể có thể bị đẩy lên rủi ro cao hơn. Vì vậy, tầng “Trung bình” chỉ hợp lý nếu MVP có human review, giới hạn claim, cấm một số nội dung và dán nhãn AI.

## 3.6. Nghĩa vụ tương ứng cần chuẩn bị

1. Lưu log input/output cho từng request.
2. Lưu lại seller nào gửi request, sản phẩm nào, ngày nào, output nào.
3. Có checklist review thủ công trước khi gửi video.
4. Không cho seller upload dữ liệu khách hàng/người mua.
5. Không tự động đăng video hoặc chạy ads.
6. Dán nhãn hoặc thông báo nội dung có AI hỗ trợ tạo/chỉnh sửa.
7. Cấm claim y tế/tài chính/công dụng quá mức nếu không có bằng chứng.
8. Với mỹ phẩm/thực phẩm chức năng/y tế/tài chính: yêu cầu seller cung cấp bằng chứng claim hoặc từ chối làm claim nhạy cảm.
9. Nếu có người mẫu ảo/deepfake/mặt người thật: phải có rule rõ ràng về consent, nhãn AI, không giả mạo người thật.
10. Chuẩn bị DPIA/CTIA nếu bắt đầu thu dữ liệu cá nhân và chuyển dữ liệu sang vendor AI nước ngoài.
11. Rà soát lại EU AI Act/GDPR vì đã có user/seller EU.
12. Chốt chính sách lưu/xóa dữ liệu.

---

# 4. 4 deadlines đã note vào Notion / Calendar

- [ ] **1/1/2026 — PDPL hiệu lực**
  - Trạng thái: Đã qua.
  - Việc cần làm: Chuẩn bị hồ sơ xử lý dữ liệu cá nhân nếu Google Form thu tên/email/SĐT/Zalo/Telegram hoặc dữ liệu định danh seller.

- [ ] **1/3/2026 — Luật AI Việt Nam hiệu lực**
  - Trạng thái: Đã qua.
  - Việc cần làm: Tự phân loại tầng rủi ro AI.
  - Kết luận hiện tại: Trung bình, có điều kiện kiểm soát chặt.

- [ ] **2/8/2026 — EU AI Act high-risk áp dụng mạnh hơn**
  - Trạng thái: Cần theo dõi.
  - Việc cần làm: Vì đã có seller/user EU, cần rà soát EU AI Act/GDPR, đặc biệt phần dữ liệu cá nhân, nội dung AI, deepfake/người mẫu ảo và consent.

- [ ] **1/3/2027 — Hết ân hạn cho startup non-health/edu/finance**
  - Trạng thái: Cần chuẩn bị trước.
  - Việc cần làm: Hoàn thiện log, nhãn AI, review checklist, vendor audit, DPIA/CTIA, privacy notice và quy trình xử lý sự cố.

---

# Kết luận WS2

## 1. EU AI Act / GDPR

**Kết luận:** Có yếu tố EU, cần legal review.

**Lý do:** Founder xác nhận hiện tại hoặc pilot sắp tới có seller/user EU. Kế hoạch mở rộng EU 12 tháng chưa biết, nhưng riêng user EU đã đủ để không bỏ qua EU scope.

## 2. PDPL Việt Nam

**Kết luận:** Có khả năng áp dụng.

**Lý do:** Target user là TikTok Shop seller Việt Nam. Dự án có thu tên shop/link TikTok Shop và có khả năng thu thông tin liên hệ seller qua Google Form.

## 3. CTIA / chuyển dữ liệu ra nước ngoài

**Kết luận:** Có khả năng cần CTIA.

**Lý do:** Founder xác nhận dùng Claude/Gemini/Kling/Seedance bằng API và upload ảnh sản phẩm/mô tả sản phẩm sang các vendor này. Server/cloud tương lai chưa xác định.

## 4. Tầng rủi ro AI

**Kết luận:** Trung bình, có điều kiện kiểm soát chặt.

**Lý do:** Đây là generative AI tạo video quảng cáo, hook và USP cho TikTok Shop. MVP có human review và không tự động đăng/chạy ads nên chưa phải high-risk theo hướng tự động ra quyết định. Tuy nhiên, có yếu tố deepfake/người thật và ngành hàng nhạy cảm nên phải kiểm soát mạnh.

---

# Các điểm còn mở cần chốt sau WS2

1. Google Form có thu tên/email/SĐT/Zalo/Telegram không?
2. Server hoặc nơi lưu file tạm thời là Google Drive, máy cá nhân hay cloud nào?
3. Deepfake/người thật cụ thể là loại nào: người mẫu ảo, mặt người thật, clone người thật, hay template nhân vật AI?
4. MVP có giới hạn ngành hàng không?
5. Nếu vẫn nhận mỹ phẩm/thực phẩm chức năng/y tế/tài chính, rule kiểm duyệt claim là gì?
6. Dữ liệu input/output được lưu trong bao lâu?
7. Có xóa ảnh sản phẩm và video output sau khi giao pack không?
8. Có thông báo cho seller rằng video được AI hỗ trợ tạo không?
9. Có yêu cầu seller chịu trách nhiệm xác nhận claim sản phẩm trước khi dùng video public không?
10. Có policy từ chối request nếu sản phẩm là thuốc, claim chữa bệnh, tài chính rủi ro hoặc nội dung giả mạo người thật không?
