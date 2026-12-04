# Chính sách quyền riêng tư: App theo dõi cá nhân

*Cập nhật: 04/12/2026*

App theo dõi cá nhân ("ứng dụng") là ứng dụng desktop Windows do một cá nhân viết để tự dùng. Trang này mô tả ứng dụng truy cập dữ liệu Google nào và xử lý dữ liệu đó ra sao.

## Dữ liệu được truy cập

Ứng dụng chỉ xin hai quyền **chỉ đọc**:

| Quyền (scope) | Dùng để |
|---|---|
| `https://www.googleapis.com/auth/calendar.readonly` | Đọc thời gian và tiêu đề các sự kiện trong 24 giờ tới trên lịch chính |
| `https://www.googleapis.com/auth/gmail.readonly` | Đếm số hội thoại chưa đọc ở tab Chính của hộp thư đến |

Ứng dụng **không** đọc nội dung, người gửi hay tiêu đề email; với Gmail chỉ lấy mã định danh hội thoại để đếm. Ứng dụng **không** gửi, sửa hay xóa email hoặc sự kiện.

## Lưu trữ và chia sẻ

- Dữ liệu chỉ được hiển thị trên máy tính của người dùng và **không được gửi tới bất kỳ máy chủ nào**. Ứng dụng không có máy chủ.
- Ứng dụng không lưu email hay sự kiện xuống đĩa. Dữ liệu chỉ nằm trong bộ nhớ khi ứng dụng đang chạy.
- Refresh token OAuth được lưu trong **Windows Credential Manager** của người dùng, không ghi ra file.
- Dữ liệu không được bán, chia sẻ, chuyển giao cho bên thứ ba, không dùng cho quảng cáo, không dùng để huấn luyện mô hình AI/ML.

Việc ứng dụng sử dụng và chuyển giao thông tin nhận được từ Google API tuân thủ [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), bao gồm các yêu cầu Limited Use.

## Thu hồi quyền

Người dùng có thể thu hồi quyền truy cập bất cứ lúc nào tại [myaccount.google.com/permissions](https://myaccount.google.com/permissions). Lệnh `app-theo-doi logout` xóa refresh token khỏi máy.

## Liên hệ

Mở một issue trong repository này.

---

# Privacy Policy: Personal Tracker (English)

*Last updated: 4 December 2026*

Personal Tracker is a Windows desktop app written by an individual for personal use.

**Data accessed.** Two read-only scopes: `calendar.readonly` (time and title of events in the next 24 hours on the primary calendar) and `gmail.readonly` (counting unread conversations in the Primary inbox tab, using conversation IDs only). The app does not read message bodies, senders or subjects, and never sends, modifies or deletes email or events.

**Storage and sharing.** Data is shown only on the user's own computer and is never sent to any server; the app has no server. Email and event data are not written to disk. The OAuth refresh token is stored in Windows Credential Manager. Data is not sold, shared or transferred to third parties, not used for advertising, and not used to train AI/ML models.

The app's use and transfer of information received from Google APIs adheres to the [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including the Limited Use requirements.

**Revoking access.** At any time at [myaccount.google.com/permissions](https://myaccount.google.com/permissions).

**Contact.** Open an issue in this repository.
