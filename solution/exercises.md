# Ngày 1 — Bài Tập & Phản Ánh
## Nền Tảng LLM API | Phiếu Thực Hành

**Thời lượng:** 1:30 giờ  
**Cấu trúc:** Lập trình cốt lõi (60 phút) → Bài tập mở rộng (30 phút)

---

## Phần 1 — Lập Trình Cốt Lõi (0:00–1:00)

Chạy các ví dụ trong Google Colab tại: https://colab.research.google.com/drive/172zCiXpLr1FEXMRCAbmZoqTrKiSkUERm?usp=sharing

Triển khai tất cả TODO trong `template.py`. Chạy `pytest tests/` để kiểm tra tiến độ.

**Điểm kiểm tra:** Sau khi hoàn thành 4 nhiệm vụ, chạy:
```bash
python template.py
```
Bạn sẽ thấy output so sánh phản hồi của GPT-4o và GPT-4o-mini.

---

## Phần 2 — Bài Tập Mở Rộng (1:00–1:30)

### Bài tập 2.1 — Độ Nhạy Của Temperature
Gọi `call_openai` với các giá trị temperature 0.0, 0.5, 1.0 và 1.5 sử dụng prompt **"Hãy kể cho tôi một sự thật thú vị về Việt Nam."**

**Bạn nhận thấy quy luật gì qua bốn phản hồi?** (2–3 câu)

- Ở mức 0.0 và 0.5, câu trả lời chính xác,văn nghiêm túc và thường lặp lại các câu phổ biến ví dụ như (Việt Nam là đất nước có một trong những loại cà phê độc đáo nhất thế giới - cà phê trứng).
- Khi lên 1.0 và 1.5, ngôn ngữ trở nên hoa mỹ, ngẫu hứng hơn, nhưng ở mức 1.5, câu chữ có thể bắt đầu mất kiểm soát, phóng đại hoặc xuất hiện các chi tiết thiếu chính xác.

**Bạn sẽ đặt temperature bao nhiêu cho chatbot hỗ trợ khách hàng, và tại sao?**

- Nếu khách hàng yêu cầu thông tin đúng sự thật thì sẽ đặt ở ngưỡng an toàn khoảng 0-0.7, giúp AI bám sát dữ liệu nguồn và trả lời giống nhau cho cùng một câu hỏi, tránh việc tự ý sáng tạo ra các nội dung không có thật.  
---

### Bài tập 2.2 — Đánh Đổi Chi Phí
Xem xét kịch bản: 10.000 người dùng hoạt động mỗi ngày, mỗi người thực hiện 3 lần gọi API, mỗi lần trung bình ~350 token.

**Ước tính xem GPT-4o đắt hơn GPT-4o-mini bao nhiêu lần cho workload này:**

GPT-4o: 2.50$ / 1M input tokens và 10.00$ / 1M output tokens.
GPT-4o-mini: 0.15$ / 1M input tokens và 0.60$ / 1M output tokens.


Tính workload:

Tổng số request/ngày: 10.000 * 3 = 30.000 requests.
Tổng số token/ngày: 30.000 * 350 = 10.500.000 tokens.

Giả sử input tokens =  output tokens = 5.250.000 tokens/ngày

Chi phí GPT-4o: 5.250.000 * (2.5/1.000.000) + 5.250.000 * (10/1.000.000) ~= 65.625$/ngày
Chi phí GPT-4o-mini: 5.250.000 * (0.15/1.000.000) + 5.250.000 * (0.6/1.000.000) ~= 3.94$/ngày

Kết luận: GPT-4o đắt hơn GPT-4o-mini khoảng ~16 lần. Theo em thực tế thì tùy cách mình promt và cách cấu hình phản hồi của ChatBot, ...

**Mô tả một trường hợp mà chi phí cao hơn của GPT-4o là xứng đáng, và một trường hợp GPT-4o-mini là lựa chọn tốt hơn:**

Nên dùng GPT-4o khi cần xử lý các tác vụ logic phức tạp, đòi hỏi độ chính xác cực cao hoặc sáng tạo chuyên sâu. Ví dụ: Phân tích dữ liệu tài chính phức tạp hoặc Viết mã nguồn cho một hệ thống lớn. Trong các trường hợp này, một sai sót nhỏ do mô hình yếu hơn có thể gây thiệt hại kinh tế lớn hơn nhiều so với tiền phí API.

Nên dùng GPT-4o-mini khi thực hiện các tác vụ lặp đi lặp lại, đơn giản và cần tốc độ nhanh. Ví dụ: Phân loại cảm xúc khách hàng, tóm tắt email ngắn, hoặc làm chatbot trả lời các câu hỏi thường gặp. Ở đây, GPT-4o-mini cung cấp hiệu suất gần tương đương nhưng tiết kiệm chi phí khổng lồ khi mở rộng quy mô.

---

### Bài tập 2.3 — Trải Nghiệm Người Dùng với Streaming
**Streaming quan trọng nhất trong trường hợp nào, và khi nào thì non-streaming lại phù hợp hơn?** (1 đoạn văn)

Streaming quan trọng nhất trong các ứng dụng Chatbot tương tác trực tiếp với con người, nơi mà sự kiên nhẫn của người dùng có hạn; việc nhìn thấy chữ xuất hiện từng dòng tạo cảm giác hệ thống đang hoạt động và giảm bớt sự khó chịu khi phải chờ đợi một câu trả lời dài. Ngược lại, Non-streaming phù hợp hơn cho các tác vụ xử lý ngầm hoặc API liên kết giữa các hệ thống. Ví dụ, khi cần gọi API để trích xuất dữ liệu từ một văn bản rồi lưu vào cơ sở dữ liệu hoặc gửi qua một email hoàn chỉnh, việc đợi nhận toàn bộ JSON object sẽ giúp mã lập trình sạch sẽ và dễ xử lý logic hơn là nhận từng mảnh dữ liệu nhỏ.


## Danh Sách Kiểm Tra Nộp Bài
- [ ] Tất cả tests pass: `pytest tests/ -v`
- [ ] `call_openai` đã triển khai và kiểm thử
- [ ] `call_openai_mini` đã triển khai và kiểm thử
- [ ] `compare_models` đã triển khai và kiểm thử
- [ ] `streaming_chatbot` đã triển khai và kiểm thử
- [ ] `retry_with_backoff` đã triển khai và kiểm thử
- [ ] `batch_compare` đã triển khai và kiểm thử
- [ ] `format_comparison_table` đã triển khai và kiểm thử
- [ ] `exercises.md` đã điền đầy đủ
- [ ] Sao chép bài làm vào folder `solution` và đặt tên theo quy định 
