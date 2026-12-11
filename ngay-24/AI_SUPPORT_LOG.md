# Nhật ký hỗ trợ AI

Ghi rõ việc AI làm, bạn làm, và bạn đã kiểm lại thế nào. Không dùng AI thì thay bảng bằng dòng `Không dùng AI trong bài này.` Xem [hướng dẫn](../docs/08-nhiem-vu-5-trinh-bay-va-nop.md#ai-log).

Công cụ: Claude Code (model Claude Opus 5.5) trong VS Code, ngày 11/12/2026.

| Việc | AI làm gì? | Bạn làm gì? | Đã kiểm lại và sửa thế nào? |
|---|---|---|---|
| Đọc đề, chọn sản phẩm (NV0) | Đọc đề, rubric và file Excel; tính nháp NPV của cả 3 đề để so sánh | Chọn Đề bài 2 · ChấmNhanh | Cả 6 đầu vào ghi `Chưa` vì không dùng số nào từ các lab trước |
| Phần A · ba báo cáo | Phân loại 11 giao dịch, lập ba báo cáo bằng công thức, soạn câu 1–4 và Bài 5 | Đã đọc lại, chấp nhận không sửa | Mọi ô tự kiểm báo Đạt. Tiền cuối kỳ tính hai cách (cộng thu chi trực tiếp và gián tiếp) cùng ra 921 triệu |
| NV1–3 · nhập số sheet 1–3 | Chép số của Đề bài 2 vào ô vàng, soạn cột nguồn / lý do | Đã đọc lại, chấp nhận không sửa | Tính lại bằng Python ngoài Excel, khớp: chi phí 1.619 đồng/bài, NPV cơ sở 3.513 triệu, NPV xấu −3.234 triệu, hết tiền tháng 17 |
| NV4 · 5 câu quyết định | Soạn cả 5 câu, đề xuất Thử nghiệm nhỏ, tự đặt quy mô 20 trung tâm và mốc 4,6 triệu | Đã đọc lại, chấp nhận không sửa | Tính thử bằng Python: kịch bản xấu mà cắt đội còn 3 người từ tháng 10 thì tiền thấp nhất còn 376 triệu; chia đối tác 25% còn biên 50%. Bản đầu 465 chữ, đã rút ngắn |
| NV5 · 3 slide | Soạn 3 slide | Đã đọc lại, chấp nhận không sửa | `kiem_nop_bai.py` báo Slide 2 khớp 9/9 số. Bản đầu viết "lãi 3,51 tỷ", đã sửa thành NPV vì NPV không phải lợi nhuận |
