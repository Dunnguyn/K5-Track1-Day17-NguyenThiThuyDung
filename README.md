# Lab ngày 17 — Product Discovery

Người thực hiện: Nguyễn Thị Thùy Dung · Mã học viên: `MA_HOC_VIEN` · Tên nhóm: `TEN_NHOM` · Hình thức: cá nhân.

Đây là bản chuẩn bị trước phỏng vấn. **CHƯA CÓ DỮ LIỆU PHỎNG VẤN**; mọi giả thuyết dưới đây đều cần được kiểm tra. Việc thực hiện cá nhân và số cuộc phỏng vấn cần thực hiện đang chờ giảng viên/TA xác nhận. Case 5 được giữ xuyên suốt ngày 17, ngày 18 và Lab ngày 19.

## 1. Case đã chọn

**Case 5 — Ghi chú: Gom việc từ ghi chú.** Đây là solution directive dùng để phân tích ngược; không giới thiệu solution này với người tham gia trong problem interview.

- **Trigger:** Mỗi tối, AI đọc các ghi chú mới trong ngày.
- **Input:** Ghi chú nhanh bằng chữ, ảnh chụp hoặc tin nhắn thoại.
- **AI action:** Tìm câu có dạng việc cần làm, đoán hạn chót nếu ghi chú nhắc đến ngày giờ, gom và xếp việc theo hạn, đặt nhắc việc cho từng mục.
- **Output:** Danh sách việc cần làm được xếp theo hạn và lời nhắc cho từng mục.
- **User control:** Người dùng có thể sửa, xóa hoặc bỏ nhắc từng mục.

Người phù hợp để phỏng vấn: người trong 7 ngày gần đây đã ghi lại một việc cần làm bằng ghi chú, ảnh chụp hoặc tin nhắn tự gửi và sau đó phải tìm lại.

## 2. Problem Hypothesis Brief

### 2.1. Solution directive

Directive ở phần 1 là điểm xuất phát để phân tích ngược, không phải bằng chứng rằng vấn đề tồn tại.

### 2.2. Actor, situation, job và pain có thể có — giả thuyết

- **Actor:** Người có nhiều việc học hoặc công việc cần theo dõi.
- **Situation:** Một việc xuất hiện khi họ đang bận học hoặc làm việc và họ ghi lại nhanh.
- **Job:** Ghi lại và theo dõi việc cùng thông tin liên quan để xử lý đúng lúc.
- **Pain có thể có:** Khó tìm lại hoặc theo dõi thông tin ở nhiều nơi; có thể tốn thời gian, bỏ sót hoặc không rõ hạn. Chưa biết các điều này có xảy ra hay đáng kể không.

### 2.3. Problem Hypothesis — giả thuyết

Người có nhiều việc học hoặc công việc cần theo dõi, khi ghi lại việc cần làm trong lúc bận, có thể lưu thông tin ở nhiều nơi và gặp khó khăn khi tìm lại hoặc theo dõi các việc đó. Điều này có thể khiến họ tốn thời gian kiểm tra lại, bỏ sót việc hoặc không nắm rõ thời hạn.

### 2.4. JTBD Hypothesis — giả thuyết

Khi có một việc cần làm xuất hiện trong lúc tôi đang học hoặc làm việc, tôi muốn ghi lại và theo dõi được việc đó cùng thông tin liên quan, để có thể nhớ và xử lý công việc vào thời điểm phù hợp.

### 2.5. Các giả thuyết cần kiểm tra

- **H1a:** Người dùng ghi việc ở nhiều nơi.
- **H1b:** Người dùng có thể gặp khó khăn khi tìm lại hoặc theo dõi việc.
- **H1c:** Khó khăn này có thể tạo ra chi phí hoặc hệ quả đáng kể.
- **H1d:** Người dùng có cách tự xử lý hoặc workaround.
- **H2:** Cách ghi và theo dõi hiện tại đã đủ thuận tiện, nên vấn đề không đáng kể với người được hỏi.
- **H3:** Vấn đề chính có thể nằm ở việc ưu tiên hoặc bắt đầu thực hiện công việc, thay vì tìm lại ghi chú.

Tất cả đều là giả thuyết, không phải evidence.

### 2.6. Evidence Map

Các dấu hiệu dưới đây là hướng tìm hiểu, không phải quote hay kết quả phỏng vấn. Đánh giá dựa trên hành vi và tình huống đã xảy ra; lời khen hay ý định sử dụng trong tương lai không chứng minh pain.

| Giả thuyết | Evidence hoặc hành vi quá khứ cần tìm | Dấu hiệu ủng hộ | Dấu hiệu làm yếu đi | Trạng thái hiện tại |
|---|---|---|---|---|
| H1a | Các nơi đã ghi việc và cách tìm lại trong những lần cụ thể | Việc được ghi ở nhiều nơi | Chỉ dùng một nơi cho các việc được kể | Chưa có dữ liệu |
| H1b | Các bước tìm lại và theo dõi một việc cụ thể | Có trở ngại thực tế khi tìm hoặc theo dõi | Tìm và theo dõi thuận tiện trong tình huống được kể | Chưa có dữ liệu |
| H1c | Thời gian, công sức và hệ quả thực tế của trở ngại, nếu có | Có chi phí hoặc hệ quả đáng kể theo trải nghiệm được kể | Không có trở ngại hoặc hệ quả nhỏ, không đáng kể với người đó | Chưa có dữ liệu |
| H1d | Hành động đã dùng để tự xử lý hoặc tránh trở ngại | Có cách xử lý cụ thể đã dùng | Không cần hoặc không dùng cách xử lý nào trong tình huống được kể | Chưa có dữ liệu |
| H2 | Trải nghiệm gần đây với cách làm hiện tại và lý do | Cách làm thuận tiện và đáp ứng nhu cầu trong tình huống cụ thể | Người đó kể trở ngại hoặc hệ quả đáng kể | Chưa có dữ liệu |
| H3 | Điều xảy ra sau khi tìm được việc, gồm ưu tiên và bắt đầu làm | Trở ngại nổi bật nằm ở ưu tiên hoặc bắt đầu làm | Trở ngại nổi bật nằm ở tìm lại hoặc theo dõi, không phải ưu tiên hay bắt đầu | Chưa có dữ liệu |

## 3. Conversation Guide — khoảng 15 phút

### Tuyển người và sàng lọc

Tiêu chí: người trong 7 ngày gần đây đã ghi lại một việc cần làm bằng ghi chú, ảnh chụp hoặc tin nhắn tự gửi, rồi sau đó phải tìm lại.

> Trong 7 ngày gần đây, bạn có lần nào ghi lại một việc cần làm bằng ghi chú, ảnh chụp hoặc tin nhắn tự gửi, rồi sau đó phải tìm lại thông tin đó không?

Câu này dùng để tuyển người, không tính là evidence chính.

### Mở đầu (khoảng 2 phút)

“Mình đang tìm hiểu cách mọi người ghi lại và theo dõi việc cần làm. Mình muốn nghe trải nghiệm thực tế của bạn; không có câu trả lời đúng hay sai. Bạn có đồng ý để mình ghi âm để xem lại, bóc transcript và phục vụ bài học không? Bản ghi sẽ không được chia sẻ công khai; nếu bài lab yêu cầu, mình chỉ chia sẻ riêng cho giảng viên/TA. Nếu bạn không đồng ý, mình sẽ không ghi âm.” Chỉ bắt đầu ghi khi người tham gia đồng ý.

### Story opener (khoảng 2 phút)

“Bạn kể cho mình nghe lần gần nhất bạn ghi lại một việc cần làm, rồi sau đó phải tìm lại nhé?”

### Big 3 (khoảng 8 phút)

| Điều cần học | Evidence cần tìm và liên hệ Evidence Map | Điều khiến giả thuyết yếu đi | Câu hỏi chính |
|---|---|---|---|
| Bối cảnh và hành vi ghi, tìm lại, theo dõi một việc cụ thể | Các bước và nơi ghi, tìm, theo dõi trong tình huống đã xảy ra (H1a, H1b) | Chỉ dùng một nơi; tìm và theo dõi thuận tiện | “Lần đó, từ lúc việc xuất hiện đến khi tìm lại và theo dõi nó, bạn đã làm những gì?” |
| Khó khăn, workaround và hệ quả thực tế, nếu có | Trở ngại, cách xử lý, thời gian hoặc hệ quả đã xảy ra (H1b, H1c, H1d) | Không có trở ngại, cách xử lý bổ sung hoặc hệ quả đáng kể | “Trong quá trình đó có điều gì khiến bạn phải xử lý thêm không? Nếu có, bạn đã làm gì và chuyện gì xảy ra tiếp theo?” |
| Cách làm hiện tại đã đủ tốt hay vấn đề nằm ở chỗ khác — **câu hỏi đáng sợ** vì có thể đổi hướng giả thuyết | Trải nghiệm với cách làm hiện tại; điều xảy ra sau khi tìm được việc, kể cả ưu tiên hoặc bắt đầu (H2, H3; đối chiếu H1b–H1c) | Cách làm không thuận tiện; trở ngại chính không nằm ở ưu tiên hay bắt đầu | “Sau khi tìm được việc lần đó, bạn tiếp tục thế nào? Nhìn lại, cách bạn làm khi ấy đáp ứng nhu cầu của bạn ra sao?” |

### Probe bank

- Sau đó chuyện gì xảy ra? Bạn đã làm gì tiếp theo?
- Lúc đó bạn chọn cách đó vì sao? Bạn đã tìm ở đâu, theo thứ tự nào?
- Nếu có điều cần xử lý thêm, bạn đã xử lý ra sao? Bạn từng dùng cách đó lần nào trước đây?
- Việc đó mất khoảng bao lâu? Có ảnh hưởng hoặc hệ quả nào thực sự xảy ra không?
- Nếu mọi việc diễn ra thuận tiện: điều gì trong cách làm khi ấy giúp bạn thấy thuận tiện? Bạn đã làm gì tiếp theo?
- Nếu câu trả lời chung chung: bạn nhớ một lần cụ thể gần đây không? Lần đó diễn ra thế nào?

### Ba phản xạ

- **Deflect lời khen:** Cảm ơn rồi chuyển về trải nghiệm: “Bạn kể một lần gần đây liên quan đến việc này được không?”
- **Anchor câu chung chung hoặc dự đoán tương lai:** “Lần gần nhất chuyện đó xảy ra là khi nào? Bạn đã làm gì?”
- **Dig ý tưởng hoặc yêu cầu tính năng:** “Điều gì trong trải nghiệm trước đây khiến bạn nghĩ đến điều đó? Hiện bạn xử lý thế nào?”

### Kết thúc (khoảng 3 phút)

Cảm ơn người tham gia và hỏi: “Bạn có đồng ý để mình liên hệ lại về buổi thử prototype ngày 19 không?” Nếu đồng ý, lưu thông tin liên hệ riêng tư, không ghi vào README hoặc repo công khai.

### Checklist tự rà soát — Checkpoint 2

- [ ] Bắt đầu từ sự kiện gần đây.
- [ ] Big 3 gắn trực tiếp điều cần học.
- [ ] Probe đào hành vi, workaround và hệ quả.
- [ ] Không lộ solution.
- [ ] Có câu hỏi có thể làm giả thuyết yếu đi.
- [ ] Người tham gia đáp ứng tiêu chí.

## 4. Insight Summary

**CHƯA CÓ DỮ LIỆU PHỎNG VẤN.** Điền sau khi có dữ liệu thực tế; tách điều người tham gia nói hoặc làm khỏi cách diễn giải.

| Người phỏng vấn | Người dùng nói hoặc làm gì? | Tôi hiểu điều đó nghĩa là gì? | Giả thuyết liên quan | Ủng hộ / làm yếu / chưa rõ | Nguồn / mốc transcript |
|---|---|---|---|---|---|
| | | | | | |

Mỗi insight cần dẫn ít nhất một quote nguyên văn hoặc hành vi thực tế có nguồn.

- Insight 1: 
- Insight 2: 
- Insight 3: 

| Giả thuyết | Đối chiếu |
|---|---|
| H1a | CHƯA ĐỦ DỮ LIỆU |
| H1b | CHƯA ĐỦ DỮ LIỆU |
| H1c | CHƯA ĐỦ DỮ LIỆU |
| H1d | CHƯA ĐỦ DỮ LIỆU |
| H2 | CHƯA ĐỦ DỮ LIỆU |
| H3 | CHƯA ĐỦ DỮ LIỆU |

- Điều bất ngờ hoặc trái giả thuyết: 
- Điều chưa biết / cần hỏi thêm hoặc thử trong ngày 19: 
- Kiểm tra điểm lặp: chỉ đánh dấu lặp khi có dữ liệu thực tế từ ít nhất 2 người khác nhau; nếu chỉ có 1 người, ghi không thể đánh giá điểm lặp.

Đây sẽ là kết quả khám phá ban đầu, không tuyên bố giả thuyết đã được validated.

## 5. Reflection

Nguyễn Thị Thùy Dung — `MA_HOC_VIEN`  
Trạng thái: **CHƯA THỰC HIỆN**.

1. Qua cuộc phỏng vấn, tôi nhìn ra điều gì mới về người dùng hoặc giả thuyết?

   
2. Câu hỏi nào giúp người dùng kể một tình huống cụ thể? Tôi đã dẫn dắt hoặc bỏ lỡ tín hiệu ở đâu?

   
3. Nếu phỏng vấn lại, tôi sẽ thay đổi gì: hỏi ai, hỏi gì?

## 6. AI Support Log

- Người dùng: Nguyễn Thị Thùy Dung.
- Công cụ: ChatGPT.
- Mục đích đã thực hiện theo thông tin người dùng cung cấp: hỗ trợ phân tích hướng làm cá nhân, so sánh case, gợi ý Problem Hypothesis và Conversation Guide cho Case 5.
- AI hỗ trợ tạo cấu trúc và mẫu tài liệu repo thông qua agent: Codex; công cụ giao diện / tên model: `[BỔ SUNG NẾU BIẾT]`.
- Những điểm AI sai/hời hợt và tôi tự sửa: 

## Checklist nộp bài

- [x] Chuẩn bị bản nháp case, giả thuyết, Evidence Map và Conversation Guide.
- [x] Chuẩn bị [TEAM.md](TEAM.md), [mẫu Interview Record](interview/MA_HOC_VIEN-notes.md), [mẫu link bản ghi](interview/MA_HOC_VIEN-recording-link.md) và [mẫu transcript](interview/MA_HOC_VIEN-transcript.md).
- [ ] Xác nhận với giảng viên/TA hình thức cá nhân và số cuộc phỏng vấn cần thực hiện.
- [ ] Xác nhận tên nhóm, mã học viên; cập nhật placeholder và đổi tên các file trong `interview/`.
- [ ] Tuyển người phù hợp, xin sự đồng ý và thực hiện phỏng vấn theo yêu cầu đã xác nhận.
- [ ] Hoàn thiện Interview Record, bản ghi được chia sẻ riêng nếu có, và transcript hợp lệ.
- [ ] Điền Insight Summary có nguồn và tự viết Reflection sau khi nghe lại.
- [ ] Tự rà soát AI Support Log, quyền truy cập và toàn bộ bài nộp.
