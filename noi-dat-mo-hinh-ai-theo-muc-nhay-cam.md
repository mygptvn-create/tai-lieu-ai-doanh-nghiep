# Đặt mô hình AI ở đâu: bảng quyết định theo mức nhạy cảm của dữ liệu

Dành cho IT manager, CIO, CAIO. Mục tiêu là chọn nơi xử lý dữ liệu phù hợp với mức nhạy cảm, thay vì dùng một cách cho mọi trường hợp.

## Các phương án

| Phương án | Dữ liệu được xử lý ở đâu |
|---|---|
| A. Dịch vụ AI qua mạng của nhà cung cấp | Trên hạ tầng của nhà cung cấp mô hình |
| B. Dịch vụ AI trên nền tảng đám mây của công ty | Trong tài khoản đám mây riêng của công ty, theo cam kết của nhà cung cấp |
| C. Mô hình tự đặt trên máy chủ của công ty | Trong trung tâm dữ liệu hoặc máy chủ của công ty |
| D. Kết hợp: che hoặc ẩn dữ liệu nhạy cảm trước khi gửi ra ngoài | Phần đã che ở ngoài, phần gốc ở trong công ty |

## Bước 1. Phân loại dữ liệu

Mỗi công ty có cách phân loại riêng. Nếu chưa có, bắt đầu với bốn mức sau và điều chỉnh theo quy định nội bộ.

| Mức | Ví dụ | Do ai xác nhận |
|---|---|---|
| Công khai | Nội dung website, catalogue, bài đăng | [ ] |
| Nội bộ | Quy trình, hướng dẫn nhân viên, tài liệu đào tạo | [ ] |
| Mật | Hợp đồng, giá vốn, kế hoạch kinh doanh, dữ liệu khách hàng | [ ] |
| Đặc biệt nhạy cảm | Dữ liệu cá nhân nhạy cảm, y tế, tài chính cá nhân, bí mật nhà nước nếu có | [ ] |

## Bước 2. Bảng gợi ý ban đầu

Đây là điểm xuất phát để thảo luận, không phải kết luận. Mỗi công ty cần điều chỉnh theo quy định pháp luật và hợp đồng của mình. Ô ghi "Đang thảo luận" là chỗ thực tế mỗi nơi một khác, mời bạn góp ý qua [Issues](../../issues) kèm bối cảnh (ngành, loại dữ liệu).

| Mức dữ liệu | A | B | C | D |
|---|---|---|---|---|
| Công khai | Phù hợp | Phù hợp | Không cần thiết | Không cần thiết |
| Nội bộ | [Đang thảo luận] | Phù hợp | Phù hợp | Cân nhắc |
| Mật | Không nên | [Đang thảo luận] | Phù hợp | Cân nhắc, kiểm tra kỹ phần che |
| Đặc biệt nhạy cảm | Không | Không, trừ khi có phê duyệt riêng | Phù hợp, có kiểm soát truy cập chặt | Không dựa vào việc che |

## Bước 3. Câu hỏi bắt buộc với từng phương án

Với phương án A và B (dữ liệu rời khỏi hệ thống công ty):
- Nhà cung cấp có dùng dữ liệu của công ty để huấn luyện mô hình không? Điều khoản ghi ở đâu?
- Dữ liệu được lưu bao lâu, ở quốc gia nào, ai truy cập được?
- Có thể yêu cầu xóa dữ liệu và nhận xác nhận không?
- Có nhật ký truy cập để kiểm toán không?

Với phương án C (tự đặt):
- Công ty có đủ nhân sự bảo trì, vá lỗi, theo dõi hiệu năng và chi phí phần cứng không?
- Chất lượng mô hình tự đặt có đạt yêu cầu của nghiệp vụ không? Đã đo trên bộ câu hỏi kiểm thử của chính công ty chưa?
- Giấy phép của mô hình có cho phép dùng thương mại không?

Với phương án D (che dữ liệu):
- Cách che có đáng tin không? Đã thử với dữ liệu thật để xem còn sót thông tin định danh không?
- Phần che có làm AI mất ngữ cảnh khiến trả lời sai không?

## Bước 4. Ghi lại quyết định

| Nhóm dữ liệu / ứng dụng | Phương án chọn | Lý do | Người duyệt | Ngày | Xem xét lại khi |
|---|---|---|---|---|---|
| [ ] | [ ] | [ ] | [ ] | [ ] | [ ] |

Xem thêm [phân loại và tuân thủ trong hướng dẫn kỹ thuật](https://mygpt.vn/huong-dan-prompt/) và [mẫu chính sách sử dụng AI](chinh-sach-su-dung-ai-mau.md). Nội dung theo giấy phép CC BY 4.0, ghi nguồn MyGPT - https://mygpt.vn
