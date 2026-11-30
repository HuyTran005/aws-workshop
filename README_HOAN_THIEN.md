# Workshop ProShop v2 – bản hợp nhất cá nhân

## Nội dung
- Nền: FCJ_Workshop_Cap_Nhat_Worklog.zip (bản cá nhân mới nhất).
- Proposal, 3 Blog chung và 10 chương Workshop lấy từ aws-workshop-phuc.zip; giữ hình minh chứng nhóm, thêm ghi nguồn Blog và ghi chú về giả định chi phí.
- Giữ thông tin/ảnh cá nhân, Worklog 14 tuần, 2 sự kiện và bài Facebook đã duyệt. Bài Facebook cá nhân đặt ở Blog 4; chưa xác minh tiêu đề/ngày đăng vì không có nội dung bài gốc.
- Self-Evaluation và Feedback giữ ngôi kể cá nhân, bổ sung liên hệ với phạm vi Storage & Messaging, không nhận kết quả nhóm là kết quả cá nhân.
- Tuần 3, 6, 7: gợi ý tự học tại nhà cần xác nhận; tuần 11–14: kế hoạch dự kiến. Tuần 8–10 cần đối chiếu nhật ký thực tế.
- Các số liệu, địa chỉ demo và ảnh minh chứng từ bản nhóm trưởng là thông tin theo tài liệu nguồn; không xác nhận dịch vụ còn hoạt động. Kiểm tra lại Free Tier, giá, quyền công khai ảnh và thông tin tài khoản trước khi triển khai.

## Chạy và nộp
1. Giải nén, mở thư mục fcj-workshop-template-main bằng VS Code.
2. Cài Hugo (bản tương thích theme; workflow hiện dùng 0.134.3 extended). Chạy `hugo server`.
3. Kiểm tra hai ngôn ngữ ở localhost:1313; build bằng `hugo --minify`.
4. Nếu đăng GitHub Pages, đổi baseURL trong config.toml thành URL repository của chính bạn (không dùng URL nhóm trưởng).
5. Trước khi công khai, rà lại số điện thoại/email, ảnh thẻ và ảnh minh chứng console của nhóm để tránh công khai dữ liệu không cần thiết.

Đã kiểm tra ZIP, cấu trúc Markdown và đường dẫn ảnh/nội dung nội bộ. Chưa build Hugo do môi trường không có binary Hugo.
