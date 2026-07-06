# BÀI 1: Phân tích & Lựa chọn (Lựa chọn công cụ tối ưu & Hạn chế chuyển đổi ngữ cảnh)

## 1. Đáp án lựa chọn
**Đáp án: Phương án C**

---

## 2. Phân tích chi tiết tại sao Phương án C là tối ưu nhất

Phương án C là sự kết hợp hoàn hảo giữa các công cụ AI khác nhau dựa trên đặc thù của từng tác vụ, mức độ phức tạp của ngữ cảnh (Context), và mục tiêu tối ưu hóa năng suất lập trình (Developer Productivity) cũng như hạn chế tối đa việc chuyển đổi ngữ cảnh (Context Switching).

### a. Viết tài liệu hướng dẫn sử dụng API (API Guide) bằng Web Chat
*   **Đặc thù tác vụ:** Viết tài liệu là tác vụ thuần ngôn ngữ tự nhiên kết hợp định dạng Markdown. Nó đòi hỏi khả năng lập luận ngôn ngữ tốt, hành văn mạch lạc, cấu trúc rõ ràng.
*   **Tại sao Web Chat tối ưu:** Các mô hình Web Chat (như Claude hoặc ChatGPT) thường có giao diện rộng rãi, dễ đọc, hỗ trợ định dạng Markdown trực quan và có khả năng sinh văn bản sáng tạo, trau chuốt ngôn từ rất tốt. Việc thiết kế tài liệu API mang tính thiết kế cấp cao (high-level) nên không yêu cầu AI phải can thiệp trực tiếp vào mã nguồn của dự án trong IDE.

### b. Tái cấu trúc (Refactor) lớp dữ liệu Book trên 4 tệp tin bằng Trợ lý lập trình cấp cao (Agentic/Repository-wide Assistant)
*   **Đặc thù tác vụ:** Đây là tác vụ phức tạp liên quan đến cấu trúc toàn cục của dự án. Thay đổi định nghĩa `Book` sẽ kéo theo sự thay đổi logic ở cả tầng dữ liệu (`BookRepository`), tầng nghiệp vụ (`BookService`), tầng điều hướng/API (`BookController`) và bản thân lớp thực thể (`Book.java`).
*   **Tại sao Agentic Assistant tối ưu:** 
    *   **Hiểu ngữ cảnh toàn dự án (Repository-wide Context):** Công cụ này có khả năng quét và lập chỉ mục (index) toàn bộ mã nguồn, hiểu được mối quan hệ phụ thuộc giữa các file.
    *   **Tự động cập nhật đồng bộ:** Thay vì lập trình viên phải mở từng file và chỉnh sửa thủ công, Agentic Assistant có thể tự động tạo ra một kế hoạch sửa đổi và áp dụng code mới lên cả 4 file cùng một lúc, đảm bảo tính nhất quán (consistency) và tránh lỗi biên dịch do sửa sót.

### c. Sửa lỗi cú pháp nhỏ (Quick Fix) bằng Trợ lý lập trình tiêu chuẩn (Inline Completion)
*   **Đặc thù tác vụ:** Đây là lỗi cực kỳ nhỏ, mang tính cục bộ (local) tại một dòng hoặc một vài dòng cụ thể của file đang mở (ví dụ: thiếu `;`, sai kiểu dữ liệu).
*   **Tại sao Inline Completion tối ưu:**
    *   **Ngay lập tức & Tiết kiệm tài nguyên:** Lập trình viên không cần chuyển cửa sổ hay gõ prompt phức tạp. Trợ lý inline ngay lập tức phát hiện và gợi ý sửa lỗi trực tiếp tại con trỏ chuột khi đang gõ.
    *   **Không tốn thời gian giải thích:** Không cần mô tả bối cảnh vì ngữ cảnh xung quanh dòng code bị lỗi đã đủ để AI đưa ra đề xuất chính xác trong tích tắc.

---

## 3. Nhược điểm và giới hạn của hai phương án còn lại

### a. Nhược điểm của Phương án A (Sử dụng Web Chat cho cả 3 tác vụ)
*   **Gây chuyển đổi ngữ cảnh liên tục (Context Switching):** Lập trình viên phải liên tục chuyển qua lại giữa IDE và trình duyệt Web Chat. Điều này làm giảm khả năng tập trung sâu (Deep Work), tăng độ mỏi nhận thức (Cognitive Load).
*   **Rủi ro sai lệch ngữ cảnh (Context Window):** Đối với tác vụ Refactor 4 file, lập trình viên phải copy-paste thủ công 4 file vào Web Chat. Nếu các file quá dài hoặc mối quan hệ phức tạp, Web Chat có thể bị quá tải cửa sổ ngữ cảnh, dẫn đến việc bỏ sót thông tin quan trọng hoặc sinh code không tương thích.
*   **Tốn thời gian & Dễ phát sinh lỗi thủ công:** Việc copy-paste ngược từ Web Chat về IDE rất dễ nhầm lẫn dòng, ghi đè sai vị trí hoặc thiếu sót code.

### b. Nhược điểm của Phương án B (Sử dụng Inline Code Assistant cho cả 3 tác vụ)
*   **Không tối ưu cho việc viết tài liệu dài:** Inline Code Assistant hoạt động ngay trong dòng code hoặc file code, không gian hiển thị hẹp, không phù hợp để soạn thảo và định dạng một tài liệu Markdown dài, cần tính liên kết nghiệp vụ cao.
*   **Quá tải khi Refactor đa file:** Inline Assistant hoạt động chủ yếu dựa trên ngữ cảnh cục bộ (dòng code hiện tại hoặc file hiện tại). Nó không có khả năng tự động thực hiện các thay đổi đồng thời trên nhiều file phân tán (`Book.java`, `BookService.java`, v.v.) mà lập trình viên vẫn phải mở từng file ra, kích hoạt gợi ý inline ở từng nơi và tự kết nối chúng. Điều này làm tăng nguy cơ bất đồng bộ mã nguồn.
