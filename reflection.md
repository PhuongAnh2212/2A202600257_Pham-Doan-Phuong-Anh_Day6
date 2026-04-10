# Individual reflection — Phạm Đoàn Phương Anh (2A202600257)

**1\. Reflection**

Trong team, mình đóng vai trò leader, chịu trách nhiệm kết nối các phần rời rạc thành một hệ thống hoàn chỉnh. Công việc chính của mình không chỉ là gộp code mà còn là phân tích những điểm mismatch giữa các module (frontend, backend, agent, voice-to-text), từ đó debug và thiết kế lại cách các thành phần giao tiếp với nhau.

Cụ thể, mình xây dựng luồng giao tiếp giữa voice input → Whisper (speech-to-text) → agent → tool → backend → frontend. Trong quá trình này, vấn đề lớn nhất không nằm ở việc “làm cho nó chạy được”, mà là làm cho hệ thống **robust khi AI fail**.

Ban đầu, team assume rằng agent chỉ cần gọi tool và extract được 3 thông tin chính (điểm đi, điểm đến, phương tiện) là đủ để booking. Nhưng khi test thực tế, mình nhận ra đây là một assumption khá “lý tưởng” — trong thực tế, output của model rất dễ bị:

* thiếu thông tin  
* hiểu sai entity (địa điểm mơ hồ)  
* hoặc không parse được thành format chuẩn

Điểm mình thấy đắt giá nhất là việc xử lý các **failure cases** này. Thay vì tin hoàn toàn vào một model, mình thiết kế thêm một lớp fallback:

* Dùng một model ngôn ngữ khác để **refine lại output** từ model đầu (sau Whisper), giúp tăng độ ổn định  
* Thiết kế UI cho phép user **edit nhanh bằng text input** nếu voice không chính xác  
* Giữ interaction đơn giản bằng cách cho user chọn sẵn phương tiện (ô tô / xe máy) thay vì để AI đoán hoàn toàn

Những quyết định này giúp hệ thống chuyển từ “AI demo có thể fail” thành “product có thể dùng được trong thực tế”.

Ngoài ra, mình cũng đóng vai trò điều phối kỹ thuật trong team: đọc và hiểu code của mọi người, tìm lỗi integration, và đảm bảo toàn bộ pipeline hoạt động end-to-end. Đây là phần không quá visible nhưng lại critical để demo chạy ổn định.

**2\. Điều học được**

Trước hackathon, mình nghĩ vấn đề chính của AI product là chọn model hoặc viết prompt tốt. Nhưng sau khi build thực tế, mình nhận ra:

* **AI không bao giờ đủ reliable để đứng một mình** → luôn cần fallback  
* **System design quan trọng hơn model choice**  
* Một sản phẩm AI tốt không phải là “model thông minh nhất”, mà là **hệ thống xử lý được khi model sai**

Hệ thống được xây dựng bởi AI cho ra kết quả rất không đáng tin nên cần phải nghĩ một ý tưởng khác để thay thế, vì vậy mình đã nghĩ ngay đến trò **"Tam Sao Thất Bản"**, cùng tính chất với cách giải quyết của team: người nói -> model thu thập thông tin -> model nói lại với 1 model khác -> kết quả sẽ chuẩn hơn vì mỗi model đều có tri thức có sẵn (knowledge based), nên chúng không cần phải nói chuyện với nhau (Không phải multi agent), các model có thể tự sửa lỗi cho nhau theo knowledge based sẵn có. 

Hơn thế nữa, trong lúc quan sát teammate cố gắng để handle hết test case thì mình cũng tự nghĩ thêm cách để giải quyết vấn đề và vẫn nhẹ nhàng, để mọi người không phải test quá nhiều case edge về việc text từ voice có quá nhiều nhiễu (đây chắc chắn là một bài khó mà mình và teammate chưa làm bao giờ) => mình đã dùng một model LLM khác để viết đè lên kết quả từ model trước, đây cũng là một phương pháp mà các thầy/cô đã giới thiệu ở các bài học trước

Mình cũng học được rằng vai trò leader không chỉ là chia task, mà là:

* nhìn ra assumption sai của team  
* quyết định trade-off giữa “đúng về kỹ thuật” và “chạy được trong demo”  
* và giữ scope không bị phình ra (đặc biệt khi có nhiều ý tưởng hấp dẫn)

**3\. Nếu làm lại**

Nếu có cơ hội làm lại, mình sẽ:

* Thiết kế fallback flow **ngay từ đầu**, thay vì đợi khi AI fail mới xử lý  
* Test end-to-end sớm hơn, không chỉ test từng component riêng lẻ  
* Định nghĩa rõ hơn các **error states** (AI fail kiểu gì → xử lý ra sao)

Điều này sẽ giúp team tiết kiệm rất nhiều thời gian debug ở giai đoạn cuối.

**4\. AI giúp gì / AI sai gì**

* **Giúp:** AI hỗ trợ rất tốt trong việc generate code nhanh, debug từng phần nhỏ, và gợi ý cách tổ chức pipeline giữa các component  
* **Sai/mislead:** AI thường assume case “happy path” và ít đề cập đến failure modes. Nếu làm theo hoàn toàn, hệ thống sẽ rất dễ vỡ khi gặp input thực tế

Bài học lớn nhất là:  
Không được để AI chơi mình, mình phải làm chủ được AI và hơn hết là cần phải giao tiếp hiệu qủa với các đồng đội hơn mỗi đồng đội từ những lĩnh vực khác nhau qua
