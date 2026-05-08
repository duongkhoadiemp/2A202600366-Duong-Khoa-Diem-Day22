# Marketing Claims Audit — AI Short Video Automation

**Ngày rà soát:** 08/05/2026  
**Người rà soát:** Founder

## Phạm vi rà soát

Dự án hiện chưa có landing page chính thức và chưa có bài post pin MXH độc lập. Vì vậy, bản audit này chỉ rà soát các claim marketing đã xuất hiện trong:

1. `pitch_memo.md`
2. `twitter_pitch.md`
3. `ai_vc_critique_log.md`

Không tự thêm claim ngoài các tài liệu trên.

## Bảng claim audit

| # | Câu gốc | Vị trí | Mức | Evidence hiện có | Honest version | Action |
|---|---------|--------|-----|------------------|----------------|--------|
| 1 | “TikTok Shop seller không làm content theo lịch thương hiệu 3 tháng; họ phải tìm angle bán được cho từng SKU trong khoảng 48–96 giờ trước khi trend nguội.” | `pitch_memo.md` — Problem | B | Có trong pitch memo, nhưng chưa có phỏng vấn seller hoặc dữ liệu thị trường chứng minh mốc 48–96 giờ là phổ biến. | “Giả thuyết hiện tại: TikTok Shop seller thường phải phản ứng nhanh theo SKU và trend ngắn; mốc 48–96 giờ sẽ được kiểm chứng qua phỏng vấn và pilot.” | Giữ nhưng ghi là giả thuyết cần validate. |
| 2 | “Quy trình từ sản phẩm → angle → hook → script → prompt → render đang bị chia nhỏ qua nhiều công cụ và quyết định rời rạc.” | `pitch_memo.md` — Problem | B | Có trong pitch memo, nhưng chưa có bản đồ workflow thật từ seller. | “Qua giả thuyết vận hành ban đầu, quy trình từ sản phẩm đến render có thể bị chia nhỏ qua nhiều công cụ; pilot sẽ kiểm chứng mức độ đau thật của seller.” | Cần phỏng vấn 3–5 seller. |
| 3 | “AI video commerce ở SEA không phải cuộc chơi ‘tạo video đẹp hơn’, mà là cuộc chơi tìm hook bán được trong cửa sổ trend ngắn.” | `pitch_memo.md` — Insight | B | Là insight chiến lược trong pitch, chưa có dữ liệu so sánh hoặc case study. | “Giả thuyết của dự án là với seller TikTok Shop SEA, việc tìm hook phù hợp cho từng SKU có thể quan trọng hơn chỉ tạo video đẹp.” | Giữ dạng hypothesis. |
| 4 | “Seller không cần thêm một studio AI phức tạp; họ cần biết video nào đáng test hôm nay.” | `pitch_memo.md` — Insight | C | Claim nói trực tiếp nhu cầu seller nhưng chưa có customer interview xác nhận. Cụm “video nào đáng test” dễ bị hiểu là hệ thống biết trước video hiệu quả. | “Seller có thể cần một workflow đơn giản giúp tạo và chọn các phương án video để đem đi test nhanh hơn.” | Sửa trước khi dùng public. |
| 5 | “Sản phẩm được thiết kế từ góc nhìn economics và vận hành, không từ góc nhìn demo.” | `pitch_memo.md` — Solution | B | Có trong pitch memo, nhưng chưa có tài liệu thiết kế sản phẩm/MVP chứng minh cụ thể. | “Sản phẩm đang được định hướng thiết kế theo economics và vận hành của seller, thay vì chỉ tối ưu demo video.” | Giữ nhưng nói là định hướng. |
| 6 | “Mỗi lượt render phải có mục đích rõ ràng và có cơ hội tạo dữ liệu học cho lần sau.” | `pitch_memo.md` — Solution | B | Có trong pitch memo, nhưng chưa có cơ chế học từ dữ liệu thật. | “Mỗi lượt render trong MVP sẽ được gắn với angle, hook, script và mục tiêu test để có cơ sở học từ kết quả sau này.” | Cần thiết kế log dữ liệu test. |
| 7 | “Sản phẩm là workflow AI end-to-end cho TikTok Shop seller.” | `pitch_memo.md` — Solution | C | Claim mạnh. Nếu MVP chưa chạy đủ từ nhập sản phẩm → angle → hook → script → prompt → render → đo kết quả thì dễ bị hiểu sai. | “Sản phẩm hướng tới workflow AI từ sản phẩm đến angle, hook, script, prompt và video test cho TikTok Shop seller.” | Sửa ngay trong pitch. |
| 8 | “Seller nhập sản phẩm và tệp khách hàng, hệ thống đề xuất angle, hook, script, prompt và video đáng test.” | `pitch_memo.md` — Solution | C | Chưa có bằng chứng MVP đã làm đủ toàn bộ chuỗi. Cụm “video đáng test” dễ tạo kỳ vọng quá mức. | “Seller nhập sản phẩm và tệp khách hàng; MVP sẽ hỗ trợ đề xuất angle, hook, script và prompt để seller chọn phương án đem đi render/test.” | Sửa trước khi nộp pitch public. |
| 9 | “Lợi thế ngắn hạn là workflow fit với cách seller SEA vận hành: nhanh, theo SKU, theo trend ngắn.” | `pitch_memo.md` — Solution | B | Có trong pitch memo, nhưng chưa có pilot hoặc phỏng vấn chứng minh fit. | “Lợi thế ngắn hạn cần kiểm chứng là workflow được thiết kế quanh cách seller SEA thường vận hành: nhanh, theo SKU, theo trend ngắn.” | Giữ dạng cần kiểm chứng. |
| 10 | “Lợi thế dài hạn là thiết kế hệ thống để thu performance data từ ngày đầu, gắn kết quả test về từng hook, angle, script và nhóm sản phẩm.” | `pitch_memo.md` — Solution | B | Claim ở mức thiết kế. Chưa có feedback loop hoặc data moat thật. | “Lợi thế dài hạn giả định là feedback loop từ performance data; pilot dùng để kiểm chứng seller có sẵn sàng chia sẻ dữ liệu này không.” | Cần ghi rõ chưa có data moat. |
| 11 | “Short-form commerce khiến vòng đời trend ngắn hơn.” | `pitch_memo.md` — Why Now | B | Là nhận định thị trường, chưa có nguồn dữ liệu trong tài liệu nộp kèm. | “Dự án giả định short-form commerce tạo áp lực phản ứng nhanh hơn với trend; cần bổ sung nguồn thị trường hoặc interview seller.” | Cần bổ sung evidence ngoài nếu dùng để gọi vốn. |
| 12 | “AI text/video model đã đủ tốt để hỗ trợ từng bước tạo content.” | `pitch_memo.md` — Why Now | B | Có logic sản phẩm, nhưng chưa có benchmark model trong tài liệu. | “AI text/video model hiện có thể hỗ trợ một số bước trong quy trình tạo content, nhưng chất lượng từng bước cần được kiểm chứng bằng pilot.” | Sửa mềm hơn. |
| 13 | “Cơ hội không nằm ở việc thay thế Veo, Kling hay Seedance, mà ở lớp workflow giúp seller biết video nào đáng render cho từng SKU.” | `pitch_memo.md` — Why Now | B/C | Phần “không thay thế model” hợp lý. Nhưng “biết video nào đáng render” vẫn mạnh nếu chưa có data. | “Cơ hội của dự án là lớp workflow phía trên các model video, giúp seller chuẩn bị và ưu tiên phương án render theo từng SKU.” | Sửa cụm “biết video nào đáng render”. |
| 14 | “Dự án đang ở giai đoạn validation.” | `pitch_memo.md` — Traction / Proof | A | Có ghi rõ trong tài liệu. Đây là claim trung thực, không thổi phồng traction. | Giữ nguyên. | Không cần sửa. |
| 15 | “Feedback loop chưa có data thật.” | `pitch_memo.md` — Traction / Proof | A | Có ghi rõ trong tài liệu. Đây là bằng chứng dự án không giả vờ đã có moat. | Giữ nguyên. | Không cần sửa. |
| 16 | “Mục tiêu của pilot không phải chứng minh flywheel đã hoạt động, mà chứng minh seller đủ tin workflow để đem video đi test và chia sẻ kết quả.” | `pitch_memo.md` — Traction / Proof | A | Đây là mục tiêu pilot, không phải claim đã đạt. Cách viết tương đối an toàn. | Giữ nguyên, nhưng khi nói public cần nhấn mạnh đây là mục tiêu pilot. | Không cần sửa lớn. |
| 17 | “Trong pilot, dữ liệu sẽ được thu theo 3 tầng: seller nhập tay kết quả đơn giản, hệ thống ghi nhận proxy metrics như view/click/engagement, sau đó mới tính tích hợp sâu hơn với TikTok Seller Center hoặc API nếu đủ điều kiện.” | `pitch_memo.md` — Traction / Proof | B | Là kế hoạch thu dữ liệu, chưa triển khai thật. | “Kế hoạch pilot dự kiến thu dữ liệu theo 3 tầng: seller nhập tay, proxy metrics, và chỉ xem xét tích hợp sâu hơn nếu đủ điều kiện.” | Giữ dạng kế hoạch. |
| 18 | “Chúng tôi đang gọi 500 triệu VND vòng pre-seed để xây MVP và chạy pilot với 10–20 TikTok Shop sellers.” | `pitch_memo.md` — Ask | A | Đây là ask/mục tiêu gọi vốn cụ thể, không phải claim hiệu quả sản phẩm. | Giữ nguyên. | Không cần sửa. |
| 19 | “Mục tiêu pilot là có ít nhất 7/10 seller đem một video đi test thật.” | `pitch_memo.md` — Ask | A | Đây là success criteria, không phải kết quả đã đạt. | Giữ nguyên, nhưng phải luôn ghi là “mục tiêu pilot”, không ghi như traction. | Không cần sửa. |
| 20 | “Ít nhất 5 seller chia sẻ performance data sau test.” | `pitch_memo.md` — Ask | A | Đây là success criteria, không phải kết quả đã đạt. | Giữ nguyên, nhưng phải luôn ghi là “mục tiêu pilot”. | Không cần sửa. |
| 21 | “Tôi tin thị trường này không thắng bằng video đẹp nhất. Nó thắng bằng hệ thống biết SKU nào cần hook nào — và học được điều đó từ kết quả bán hàng thật.” | `twitter_pitch.md` — Script đọc 45–60 giây | C | Câu mạnh, dễ bị hiểu là hệ thống đã biết SKU nào cần hook nào. Hiện feedback loop chưa có data thật. | “Tôi tin giả thuyết đáng kiểm chứng là: seller không chỉ cần video đẹp, mà cần hệ thống học dần SKU nào phù hợp với hook nào từ kết quả test thật.” | Sửa trước khi pitch public. |
| 22 | “Các AI content tool phương Tây chưa build đủ sâu.” | `twitter_pitch.md` — Script đọc 45–60 giây | C | Claim cạnh tranh rộng, chưa có benchmark hoặc bảng so sánh tool. | “Chúng tôi đang kiểm chứng liệu một workflow thiết kế riêng cho TikTok Shop seller SEA có phù hợp hơn các AI content tool tổng quát hay không.” | Sửa ngay nếu không có benchmark. |

## Thống kê

- Tổng số claim: 22
- Mức A: 6
- Mức B: 11
- Mức C: 5

## TOP 3 priority sửa ngay

### 1. Claim “workflow AI end-to-end”

**Vấn đề:**  
Câu này dễ khiến người đọc hiểu MVP đã hoàn thiện toàn bộ chuỗi từ nhập sản phẩm đến render và đo performance.

**Sửa thành:**  
“Sản phẩm hướng tới workflow AI từ sản phẩm đến angle, hook, script, prompt và video test cho TikTok Shop seller.”

**Lý do sửa:**  
Tránh claim quá mức khi dự án vẫn đang validation.

---

### 2. Claim “video đáng test / video đáng render”

**Vấn đề:**  
Cụm này xuất hiện nhiều lần và dễ bị hiểu là AI biết trước video nào sẽ hiệu quả, trong khi dự án chưa có feedback loop thật.

**Sửa thành:**  
“Hệ thống hỗ trợ seller tạo và ưu tiên các phương án angle, hook, script và prompt để đem đi render/test.”

**Lý do sửa:**  
Nói đúng năng lực hiện tại hơn: hỗ trợ chuẩn bị và ưu tiên phương án, không đảm bảo kết quả.

---

### 3. Claim “AI content tool phương Tây chưa build đủ sâu”

**Vấn đề:**  
Đây là claim cạnh tranh rộng. Nếu chưa có benchmark các công cụ khác thì có rủi ro thổi phồng.

**Sửa thành:**  
“Chúng tôi đang kiểm chứng liệu một workflow thiết kế riêng cho TikTok Shop seller SEA có phù hợp hơn các AI content tool tổng quát hay không.”

**Lý do sửa:**  
Chuyển từ khẳng định mạnh sang giả thuyết cần kiểm chứng.

## Kết luận WS1

Dự án chưa có landing page nên không rà soát landing page. Dựa trên các tài liệu pitch hiện có, phần lớn claim đang ở mức B vì còn là giả thuyết validation, chưa có dữ liệu pilot hoặc customer interview. Các claim mức C chủ yếu nằm ở 3 nhóm:

1. Nói sản phẩm như đã “end-to-end”.
2. Nói AI biết “video nào đáng test / đáng render”.
3. So sánh mạnh với AI content tool phương Tây nhưng chưa có benchmark.

Hành động ngay trong tuần này là sửa các câu mức C trong pitch memo và twitter pitch trước khi dùng để nộp, gọi vốn hoặc trình bày công khai.