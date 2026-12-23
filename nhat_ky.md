# Nhật ký giữ - sửa - loại bỏ: trang Bình Giọt Sương

Họ tên: Phạm Thị Thu Hà
Lớp: CNTT3

Mỗi dòng là một đoạn mã bạn đã soát (ghi tệp và dòng). Ít nhất 6 dòng, trong đó ít nhất 2 dòng "Giữ".
Cột bằng chứng ghi điều công cụ báo hoặc điều bạn đo được: tên mục của script, thông báo của trình kiểm W3C, quy tắc bị gạch ngang trong ngăn Styles, giá trị trong ngăn Computed (`position`, `top`, `height`...), số đo của hình hộp trong ngăn Computed, vị trí phần tử sau khi cuộn ở chế độ thiết bị 390 px.

| Đoạn mã (tệp, dòng) | Quyết định | Lý do | Bằng chứng |
|---|---|---|---|
| `* { box-sizing: border-box; margin: 0; padding: 0; }` (`css/style.css`, dòng 2 đến 6) | Giữ | Quy tắc khởi tạo đúng yêu cầu; thẻ rộng 20rem tính cả đệm và viền | Ngăn Computed của thẻ: `box-sizing: border-box`, hình hộp ghi bề rộng 320 |
| `body { font-size: 1rem; line-height: 1.6; ... }` (`css/style.css`, dòng 8 đến 14) | Giữ | Font cơ bản, dòng cao và màu chữ khớp bảng thiết kế | Script mục "Cỡ chữ ghi bằng rem" đạt; Chromium Computed: `font-size: 16px`, `line-height: 25.6px`, `color: rgb(31, 42, 48)`, `background-color: rgb(244, 248, 249)` |
| `main { width: 90%; margin: 0 auto; }` (`css/style.css`, dòng 34 đến 37) | Giữ | Nội dung chính và chân trang đúng rộng 90% và nằm giữa | Chromium 390 px: `main` rộng 351px; Chromium 1280 px: `main` rộng 1152px |
| `<img ... width="280" height="175" alt="...">` (`index.html`, dòng 30, 38, 45) | Giữ | Ba ảnh có kích thước và văn bản thay thế, nội dung không bị mất | Script mục "Ảnh nào cũng có src đúng, alt, width, height" đạt; cả ba ảnh có trong DOM |
| `.site-header { position: sticky; top: 0; z-index: 10; }` (`css/style.css`, dòng 17 đến 21) | Sửa | Thiếu `top: 0` nên đầu trang không được neo đúng khi cuộn | Script mục "Định vị dùng đúng" chưa đạt lúc đầu; sau sửa 37/37 đạt; Chromium: `position: sticky`, `top: 0px`, `z-index: 10`, sau cuộn header vẫn ở y=0 |
| `.product-card { position: relative; width: 20rem; }` (`css/style.css`, dòng 70 đến 82) | Sửa | Thẻ phải là điểm tựa cho nhãn sale; chiều cao 22rem có thể clip câu mô tả dài của cốc | Chromium 390 px: thẻ rộng 320px; thẻ cốc cao 394.984px thay vì bị giới hạn 352px; không có phần tử tràn ngang |
| `.badge { position: absolute; top: 0.75rem; right: 0.75rem; }` (`css/style.css`, dòng 107 đến 119) | Sửa | Nhãn absolute trước đây lấy vùng danh sách làm điểm tựa, không đúng góc từng thẻ | Sau sửa, Chromium: hai nhãn nằm trong thẻ tương ứng, cách mép phải thẻ 13px và mép trên thẻ 13px |
| `footer { width: 90%; margin: 2rem auto 0; padding: 1rem 0; }` (`css/style.css`, dòng 118 đến 122) | Sửa | Bản thiết kế không quy định cỡ chữ 0.875rem cho chân trang nên đổi cỡ là sai phạm vi | Chromium: `footer` rộng 351px ở 390px và 1152px ở 1280px; `font-size: 16px`, không còn cỡ ghi thêm |

## Công cụ nào thấy vấn đề nào

| Vấn đề (tệp, dòng) | Script | Trình kiểm W3C | DevTools (Styles, Computed, hình hộp) | So với yêu cầu ở 390 px và 1280 px, có cuộn trang |
|---|---|---|---|---|
| `.site-header` thiếu `top: 0` (`css/style.css`, dòng 17 đến 21) | thấy | Không truy cập được lúc kiểm tra; dịch vụ W3C đang báo sự cố và validator offline | thấy | Chromium cuộn xuống cuối trang vẫn đo được header y=0 ở 390px và 1280px |
| Nhãn sale lấy sai điểm tựa (`css/style.css`, dòng 70 đến 119) | không | Không truy cập được lúc kiểm tra; dịch vụ W3C đang báo sự cố và validator offline | thấy | Chromium 390px/1280px cho thấy nhãn nằm trong từng thẻ giảm giá |
| Thẻ cốc bị giới hạn chiều cao (`css/style.css`, dòng cũ 75 đến 85) | không | Không truy cập được lúc kiểm tra; dịch vụ W3C đang báo sự cố và validator offline | thấy | Chromium 390px đo thẻ cốc cao 394.984px, không có text bị cắt |
| Cỡ chữ chân trang 0.875rem không có trong yêu cầu (`css/style.css`, dòng cũ 123 đến 127) | không | Không truy cập được lúc kiểm tra; dịch vụ W3C đang báo sự cố và validator offline | thấy | Chromium Computed cho chân trang `font-size: 16px` sau sửa |
| Trang cuộn ngang ở viewport 390px | không | Không truy cập được lúc kiểm tra; dịch vụ W3C đang báo sự cố và validator offline | thấy | `scrollWidth = clientWidth = 390`; không phát hiện phần tử tràn |

## Việc dùng AI (bỏ trống nếu không dùng)

- Tôi đã hỏi: Không dùng AI; bài được hoàn thiện bằng script, kiểm tra trình duyệt và đối chiếu trực tiếp yêu cầu.
- Đề xuất tôi giữ, và cách tôi kiểm chứng: Không có đề xuất AI.
- Đề xuất tôi loại, và vì sao: Không có đề xuất AI.
