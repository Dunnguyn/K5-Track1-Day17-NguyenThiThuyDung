# Lab ngày 17 — Product Discovery

Thông tin thành viên: [TEAM.md](TEAM.md). Hình thức: cá nhân.


## 1. Case đã chọn

**Case 5 — Ghi chú: Gom việc từ ghi chú.** Đây là solution directive dùng để phân tích ngược; không giới thiệu solution này với người tham gia trong problem interview.

- **Trigger:** Mỗi tối, AI đọc các ghi chú mới trong ngày.
- **Input:** Ghi chú nhanh bằng chữ, ảnh chụp hoặc tin nhắn thoại.
- **AI action:** Tìm câu có dạng việc cần làm, đoán hạn chót nếu ghi chú nhắc đến ngày giờ, gom và xếp việc theo hạn, đặt nhắc việc cho từng mục.
- **Output:** Danh sách việc cần làm được xếp theo hạn và lời nhắc cho từng mục.
- **User control:** Người dùng có thể sửa, xóa hoặc bỏ nhắc từng mục.

Người phù hợp để phỏng vấn: người trong 7 ngày gần đây đã ghi lại một việc cần làm bằng ghi chú, ảnh chụp hoặc tin nhắn tự gửi và sau đó phải tìm lại.

## 2. Problem Hypothesis Brief

### Phân tích ngược — giả thuyết

- **Actor:** Người có nhiều việc học hoặc công việc cần theo dõi.
- **Situation:** Một việc xuất hiện khi họ đang bận học hoặc làm việc và họ ghi lại nhanh.
- **Job:** Ghi lại và theo dõi việc cùng thông tin liên quan để xử lý đúng lúc.
- **Pain có thể có:** Khó tìm lại hoặc theo dõi thông tin ở nhiều nơi; có thể tốn thời gian, bỏ sót hoặc không rõ hạn. Chưa biết các điều này có xảy ra hay đáng kể không.

**Problem Hypothesis:**

Người có nhiều việc học hoặc công việc cần theo dõi, khi ghi lại việc cần làm trong lúc bận, có thể lưu thông tin ở nhiều nơi và gặp khó khăn khi tìm lại hoặc theo dõi các việc đó. Điều này có thể khiến họ tốn thời gian kiểm tra lại, bỏ sót việc hoặc không nắm rõ thời hạn.

**JTBD Hypothesis:**

Khi có một việc cần làm xuất hiện trong lúc tôi đang học hoặc làm việc, tôi muốn ghi lại và theo dõi được việc đó cùng thông tin liên quan, để có thể nhớ và xử lý công việc vào thời điểm phù hợp.

**Các giả thuyết cần kiểm tra:**

- **H1a:** Người dùng ghi việc ở nhiều nơi.
- **H1b:** Người dùng có thể gặp khó khăn khi tìm lại hoặc theo dõi việc.
- **H1c:** Khó khăn này có thể tạo ra chi phí hoặc hệ quả đáng kể.
- **H1d:** Người dùng có cách tự xử lý hoặc workaround.
- **H2:** Cách ghi và theo dõi hiện tại đã đủ thuận tiện, nên vấn đề không đáng kể với người được hỏi.
- **H3:** Vấn đề chính có thể nằm ở việc ưu tiên hoặc bắt đầu thực hiện công việc, thay vì tìm lại ghi chú.

Tất cả đều là giả thuyết, không phải evidence.

### Evidence Map

Đây là bản đồ lập trước phỏng vấn; cột trạng thái phản ánh thời điểm lập. Kết quả thực tế ở phần 4. Lời khen hay ý định sử dụng trong tương lai không chứng minh pain.

| Giả thuyết | Evidence hoặc hành vi quá khứ cần tìm | Dấu hiệu ủng hộ | Dấu hiệu làm yếu đi |
|---|---|---|---|
| H1a | Các nơi đã ghi việc và cách tìm lại trong những lần cụ thể | Việc được ghi ở nhiều nơi | Chỉ dùng một nơi cho các việc được kể |
| H1b | Các bước tìm lại và theo dõi một việc cụ thể | Có trở ngại thực tế khi tìm hoặc theo dõi | Tìm và theo dõi thuận tiện trong tình huống được kể | 
| H1c | Thời gian, công sức và hệ quả thực tế của trở ngại, nếu có | Có chi phí hoặc hệ quả đáng kể theo trải nghiệm được kể | Không có trở ngại hoặc hệ quả nhỏ, không đáng kể với người đó |
| H1d | Hành động đã dùng để tự xử lý hoặc tránh trở ngại | Có cách xử lý cụ thể đã dùng | Không cần hoặc không dùng cách xử lý nào trong tình huống được kể | 
| H2 | Trải nghiệm gần đây với cách làm hiện tại và lý do | Cách làm thuận tiện và đáp ứng nhu cầu trong tình huống cụ thể | Người đó kể trở ngại hoặc hệ quả đáng kể | 
| H3 | Điều xảy ra sau khi tìm được việc, gồm ưu tiên và bắt đầu làm | Trở ngại nổi bật nằm ở ưu tiên hoặc bắt đầu làm | Trở ngại nổi bật nằm ở tìm lại hoặc theo dõi, không phải ưu tiên hay bắt đầu |

## 3. Conversation Guide — khoảng 15 phút

**Guide chuẩn bị trước phỏng vấn.** Transcript cho thấy các câu hỏi tương ứng đã được sử dụng, với cách diễn đạt và thứ tự có điều chỉnh; xem transcript để biết lời hỏi thực tế.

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

### Câu hỏi đào sâu

- Sau đó chuyện gì xảy ra? Bạn đã làm gì, ở đâu và vì sao?
- Nếu có điều cần xử lý thêm, bạn xử lý ra sao? Việc đó mất bao lâu và có hệ quả gì?
- Nếu mọi việc thuận tiện: điều gì giúp bạn thấy thuận tiện? Bạn đã làm gì tiếp theo?

### Ba phản xạ

- **Deflect lời khen:** Cảm ơn rồi chuyển về trải nghiệm: “Bạn kể một lần gần đây liên quan đến việc này được không?”
- **Anchor câu chung chung hoặc dự đoán tương lai:** “Lần gần nhất chuyện đó xảy ra là khi nào? Bạn đã làm gì?”
- **Dig ý tưởng hoặc yêu cầu tính năng:** “Điều gì trong trải nghiệm trước đây khiến bạn nghĩ đến điều đó? Hiện bạn xử lý thế nào?”

### Kết thúc (khoảng 3 phút)

Cảm ơn người tham gia và hỏi: “Bạn có đồng ý để mình liên hệ lại về buổi thử prototype ngày 19 không?” Nếu đồng ý, lưu thông tin liên hệ riêng tư, không ghi vào README hoặc repo công khai.

Tự rà soát trước buổi hỏi: bắt đầu từ sự kiện gần đây; Big 3 gắn với điều cần học; đào sâu hành vi, workaround và hệ quả; không lộ solution; có câu hỏi làm giả thuyết yếu đi; xác nhận người tham gia đáp ứng tiêu chí.

## 4. Insight Summary

Tổng hợp sơ bộ từ [transcript P01 và P02](interview/2A202603552-transcript.md); cần nghe lại bản ghi để đối chiếu transcript Whisper. Các diễn giải dưới đây chưa xác nhận giả thuyết cho nhóm người dùng rộng hơn.

| Người phỏng vấn | Người dùng nói hoặc làm gì? | Tôi hiểu điều đó nghĩa là gì? | Giả thuyết liên quan | Ủng hộ / làm yếu / chưa rõ | Nguồn / mốc transcript |
|---|---|---|---|---|---|
| Nguyễn Thị Thùy Dung | P01 tìm từ khóa không ra vì chỉ gửi ảnh; tìm ảnh mất 5–7 phút, sau đó chờ bạn trả lời khoảng 15 phút. | Lưu nhanh bằng ảnh có thể khiến tìm lại và kiểm tra thông tin tốn thời gian. | H1b, H1c, H1d | Ủng hộ trong trường hợp P01 | P01 02:31, 03:17, 04:01 |
| Nguyễn Thị Thùy Dung | P02 ghim ghi chú, tìm trong vài giây, nhưng phải đối chiếu email và sửa lịch; báo thức cũ vẫn reo. | Tìm lại nhanh không đồng nghĩa các thông tin liên quan luôn được cập nhật đồng bộ. | H1b, H1d, H2 | Bằng chứng trái chiều | P02 02:37–03:48 |

- **Insight 1:** Ghi nhanh tiện khi đang bận nhưng cách lưu có thể ảnh hưởng việc tìm lại. P01 nói: “Ban đầu mình thử tìm bằng từ khóa “báo cáo”, nhưng không ra vì mình chỉ gửi ảnh mà không ghi nội dung.” (P01 02:31).
- **Insight 2:** Ngay cả khi tìm lại nhanh, thay đổi thông tin có thể kéo theo việc kiểm tra và cập nhật thủ công. P02 nói: “khi một việc thay đổi thì mình phải tự nhớ xem còn những việc nào liên quan cần sửa theo.” (P02 04:37).
- **Insight 3:** Việc tìm lại không phải lúc nào cũng khó: P01 nói “Nếu mới lưu trong ngày thì thường tìm khá nhanh” (04:47); P02 cho biết ghi chú được ghim nên tìm nhanh (02:37).

| Giả thuyết | Đối chiếu sơ bộ |
|---|---|
| H1a | P01 nói dùng nhiều nơi (04:18); P02 dùng Notes cho trường hợp kể, đồng thời đối chiếu email. Có dấu hiệu ủng hộ ở P01, chưa đủ để khái quát. |
| H1b | P01 gặp khó khi tìm ảnh; P02 tìm ghi chú trong dưới 10 giây nhưng phải kiểm tra và sửa lịch. Hai trải nghiệm cho thấy trở ngại ở các khâu khác nhau, chưa đủ để kết luận việc tìm lại nói chung là khó. |
| H1c | P01 mất 5–7 phút tìm ảnh và chờ bạn xác nhận thêm khoảng 15 phút; bắt đầu muộn nhưng nộp đúng hạn. P02 tìm ghi chú dưới 10 giây, sau đó mất 10–15 phút kiểm tra và sửa lịch; báo thức cũ làm thức sớm khoảng một tiếng, nhưng P02 nói hậu quả không nghiêm trọng. Không gộp thời gian cập nhật của P02 thành chi phí tìm kiếm; mức độ đáng kể của vấn đề chưa rõ. |
| H1d | Có dấu hiệu ủng hộ: P01 hỏi bạn cùng nhóm; P02 đối chiếu email và cập nhật thủ công. |
| H2 | Có dấu hiệu ủng hộ ở việc tìm nhanh của P02 và một số lần của P01; cả hai cũng kể bất tiện. Chưa thể kết luận toàn bộ cách làm đã đủ tốt. |
| H3 | Chưa rõ: transcript chưa cho thấy ưu tiên hoặc bắt đầu làm là vấn đề chính; P02 nêu vấn đề cập nhật thông tin liên quan. |

- **Điều bất ngờ hoặc trái giả thuyết:** P02 tìm nhanh nhờ ghim, nhưng gặp bất tiện khi lịch thay đổi và báo thức cũ còn reo.
- **Ẩn số / cần hỏi thêm hoặc thử ngày 19:** Các tình huống này lặp lại thường xuyên đến đâu, mức độ ảnh hưởng với từng người, và cách họ xử lý các thay đổi liên quan trong những lần khác.
- **Điểm lặp:** Cả P01 và P02 đều kể phải kiểm tra lại thông tin bằng nguồn/người khác (P01 03:17; P02 03:00); lý do khác nhau, chưa đủ để kết luận cùng một nguyên nhân.

Đây là kết quả khám phá ban đầu, không tuyên bố giả thuyết đã được validated.

## 5. Reflection

Nguyễn Thị Thùy Dung — 2A202603552

1. Qua cuộc phỏng vấn, tôi nhìn ra điều gì mới về người dùng hoặc giả thuyết?
Điều mới về người dùng hoặc giả thuyết: P01 gặp khó khi tìm lại ảnh đã lưu trong Zalo sau vài ngày có nhiều nội dung mới. P02 tìm ghi chú được ghim trong Notes rất nhanh; phần tốn công là đối chiếu và sửa lịch trình khi chuyến bay thay đổi. Vậy nên giả thuyết “người dùng khó tìm lại ghi chú” chỉ phù hợp với một số tình huống, còn vấn đề theo dõi thông tin thay đổi cũng cần tìm hiểu thêm.

   
2. Câu hỏi nào giúp người dùng kể một tình huống cụ thể? Tôi đã dẫn dắt hoặc bỏ lỡ tín hiệu ở đâu?
Câu “Kể mình nghe lần gần nhất…” giúp cả hai người chọn một câu chuyện cụ thể. Các câu “Bạn đã làm gì?” và “Có điều gì khiến bạn phải xử lý thêm không?” giúp lộ ra việc P01 phải nhắn hỏi bạn cùng nhóm, còn P02 phải kiểm tra email và sửa lịch. Khi nghe lại, tôi thấy người nghe có dấu hiệu muốn chia sẻ thêm nhưng chưa được tôi khai thác kỹ hơn.

   
3. Nếu phỏng vấn lại, tôi sẽ thay đổi gì: hỏi ai, hỏi gì?
Nếu phỏng vấn lại: Tôi muốn chọn thêm một người có lịch dày nhưng chỉ dùng một nơi để ghi việc, để kiểm tra xem khó khăn đến từ nhiều nơi lưu hay từ việc lịch thay đổi. Câu hỏi thêm: “Lần gần nhất thông tin trong một việc đã ghi thay đổi, bạn biết cần cập nhật những đâu bằng cách nào?” Với người hay lưu ảnh, hỏi: “Bạn đã thử những cách nào để tìm lại đúng ảnh, theo thứ tự nào?”

## 6. AI Support Log

- Người dùng: Nguyễn Thị Thùy Dung.
- Công cụ: ChatGPT.
- Mục đích đã thực hiện theo thông tin người dùng cung cấp: hỗ trợ phân tích hướng làm cá nhân, so sánh case, gợi ý Problem Hypothesis và Conversation Guide cho Case 5.
- AI hỗ trợ tạo cấu trúc và mẫu tài liệu repo thông qua agent: Codex
- AI hỗ trợ tổng hợp insight sơ bộ từ transcript P01 và P02 do tôi cung cấp.
- Whisper được dùng để chuyển giọng nói thành chữ cho transcript P01 và P02, theo thông tin trong file transcript.
- Điểm AI tổng hợp chưa rõ: đối chiếu H1b/H1c trước đây gộp chi phí thời gian của hai người mà chưa nêu rõ P01 mất thời gian tìm ảnh và chờ xác nhận, còn P02 tìm nhanh nhưng mất thời gian kiểm tra, sửa lịch. Đã làm rõ sự phân biệt này trong README.
- Việc tôi đã nghe lại, kiểm tra và sửa transcript Whisper.

