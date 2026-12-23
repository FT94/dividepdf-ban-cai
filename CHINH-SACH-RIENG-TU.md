# Chính sách quyền riêng tư của DividePDF

*Cập nhật: 23/12/2026. Áp dụng cho ứng dụng DividePDF trên Windows (bản Microsoft Store, bản cài đặt và bản không cần cài).*

*English version below.*

## Tóm tắt

- DividePDF xử lý tài liệu **ngay trên máy tính của bạn**. Tài liệu không được tải lên máy chủ nào của chúng tôi; chúng tôi **không có máy chủ** nhận dữ liệu người dùng.
- Không có tài khoản, không quảng cáo, không theo dõi hay thống kê cách dùng.
- Ứng dụng chỉ kết nối mạng khi **bạn chủ động** dùng một trong các tính năng ở mục 3.

## 1. Dữ liệu được lưu trên máy của bạn

Các dữ liệu sau chỉ nằm trong thư mục dữ liệu của ứng dụng trên máy bạn. Chúng tôi không đọc hay thu thập được:

- Cài đặt của ứng dụng (lựa chọn chuyển đổi, ngôn ngữ nhận dạng chữ…).
- Danh sách **tệp mở gần đây**, kèm một bản sao các tệp đó để mở lại nhanh. Xóa được bằng nút "Xóa danh sách" ở màn hình bắt đầu.
- **Chữ ký tay** bạn đã vẽ hoặc tải lên để dùng lại.
- **Bản cũ** của tệp khi bạn dùng "Lưu đè tệp gốc" (thư mục `ban-cu`), để khôi phục khi cần.
- **Nhật ký hoạt động** (`nhat-ky.txt`) ghi lỗi kỹ thuật, dùng khi bạn tự tạo gói báo lỗi.
- **Khóa AI** (nếu bạn nhập), được mã hóa bằng cơ chế bảo vệ dữ liệu của Windows.
- **Mô hình đọc chữ tiếng Việt** (nếu bạn tải về, khoảng 150 MB).

Gỡ ứng dụng hoặc xóa thư mục dữ liệu của ứng dụng sẽ xóa các dữ liệu trên.

## 2. Báo lỗi

Nút "Báo lỗi, góp ý" chỉ **lưu một tệp gói báo lỗi trên máy bạn**, không tự gửi đi đâu. Bạn tự xem nội dung (có nút "Xem") và tự quyết định có gửi cho chúng tôi hay không. Tệp PDF đang mở chỉ được đính kèm khi bạn đánh dấu chọn.

## 3. Khi nào ứng dụng kết nối mạng

| Tính năng | Khi nào | Gửi gì, tới đâu |
|---|---|---|
| **AI tóm tắt, dịch** | Chỉ khi bạn tự nhập khóa API Anthropic của mình và bấm dùng tính năng | Nội dung chữ của các trang bạn chọn được gửi tới Anthropic (api.anthropic.com) để xử lý, theo [chính sách quyền riêng tư của Anthropic](https://www.anthropic.com/legal/privacy). Chúng tôi không nhận được nội dung này. |
| **Tải mô hình đọc chữ tiếng Việt** | Chỉ khi bạn bấm "Tải mô hình" | Ứng dụng tải tệp mô hình từ huggingface.co. Không gửi tài liệu hay thông tin cá nhân nào. |
| **Kiểm tra bản mới** | Chỉ ở bản tải từ GitHub (bản Microsoft Store do Store tự cập nhật) | Ứng dụng đọc thông tin phiên bản mới từ github.com. Không gửi tài liệu hay thông tin cá nhân nào. |

Như mọi kết nối Internet, các máy chủ trên có thể thấy địa chỉ IP của máy bạn.

Các tính năng chuyển Word/Excel/PowerPoint sang PDF và quét từ máy scan dùng phần mềm có sẵn trên máy bạn (Microsoft Office, LibreOffice, máy scan), không qua mạng.

## 4. Trẻ em

DividePDF không thu thập thông tin của bất kỳ ai, kể cả trẻ em.

## 5. Thay đổi chính sách

Khi chính sách thay đổi, chúng tôi cập nhật trang này và ngày ở đầu trang.

## 6. Liên hệ

Câu hỏi về quyền riêng tư: mở một mục ở [Issues của trang này](https://github.com/FT94/dividepdf-ban-cai/issues).

---

# DividePDF Privacy Policy

*Updated: 23 December 2026. Applies to the DividePDF app for Windows (Microsoft Store, installer and portable versions).*

- DividePDF processes documents **on your computer**. Documents are not uploaded to any server of ours; we **operate no server** that receives user data.
- No account, no ads, no tracking or usage analytics.
- **Stored only on your computer:** app settings; the recent-files list with copies of those files (can be cleared in the app); saved hand-drawn signatures; previous versions of files you overwrite (`ban-cu` folder); a technical log (`nhat-ky.txt`); your AI key, if entered, encrypted with Windows data protection; the Vietnamese text-recognition model, if downloaded. Uninstalling the app or deleting its data folder removes them.
- **Error reports** are saved as a file on your computer and never sent automatically; you review it and decide whether to send it to us. The open PDF is included only if you tick that option.
- **Network use, only when you choose to:**
  - *AI summarize/translate*: only if you enter your own Anthropic API key and use the feature. The text of the pages you select is sent to Anthropic (api.anthropic.com) under [Anthropic's privacy policy](https://www.anthropic.com/legal/privacy). We do not receive it.
  - *Vietnamese OCR model download*: only when you click "Download model". Files are downloaded from huggingface.co; no documents or personal information are sent.
  - *Update check*: only in the version downloaded from GitHub (the Microsoft Store version is updated by the Store). The app reads release information from github.com; no documents or personal information are sent.

  As with any Internet connection, these servers can see your IP address.
- Converting Office files and scanning use software already on your computer (Microsoft Office, LibreOffice, your scanner), not the Internet.
- We do not knowingly collect information from anyone, including children.
- Changes to this policy are posted on this page with a new date.
- Contact: open an item in this repository's [Issues](https://github.com/FT94/dividepdf-ban-cai/issues).
