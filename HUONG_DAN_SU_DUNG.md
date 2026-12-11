# HƯỚNG DẪN SỬ DỤNG - VBSP SmartTools v3.2

**Trung Tâm Quản Trị, Chuẩn Hóa & Tối Ưu Máy Trạm Dành Cho Cán Bộ VBSP**

> **Tác giả:** Nguyễn Việt Anh — Phòng CNTT, VBSP TP Huế  
> **Phiên bản:** v3.3.1 | **Ngày cập nhật:** 11/12/2026  
> **Liên hệ hỗ trợ:** 0905.103.637

---

## MỤC LỤC

1. Yêu cầu hệ thống & Khởi chạy
2. Làm quen với Giao diện VBSP SmartTools v3.2 (7 Phân hệ & Chế độ Sáng/Tối)
3. Tổng quan, Cấu hình máy & Thiết lập 1-Click
4. Shortcuts Desktop & Dọn dẹp màn hình nền (Tự đồng bộ mạng cho QTVHUD)
5. Hỗ trợ Offline (Cài đặt 1-Click, Sao lưu, Phục hồi & Đặt lại mật khẩu)
6. SmartCare (1 Bảng phẳng 8 Nhóm + Chuẩn hóa VBSP 1-Click)
7. SmartLicense — Kiểm tra Bản quyền & In Báo cáo A4
8. Mạng & Smart HOSTS (Tự động chuyển mạng cho TP Huế)
9. Báo cáo & Nhật ký hoạt động
10. Cơ chế Tự động Cập nhật thông minh
11. Câu hỏi thường gặp (FAQ)

---

## 1. Yêu cầu hệ thống & Khởi chạy

### Yêu cầu tối thiểu

| Thành phần | Yêu cầu |
|:-----------|:--------|
| Hệ điều hành | Windows 10 / Windows 11 (64-bit) |
| Quyền sử dụng | **Quyền Administrator** (ứng dụng tự động xin quyền khi mở) |
| Đóng gói | 1 tệp duy nhất `VBSP_SmartTools_v3.*.exe` — chạy trực tiếp, không cần cài đặt |
| CSDL Offline | Chỉ cần SQL Server khi sử dụng phân hệ *CSDL SQL Offline* |

### Cách khởi chạy

```
Bước 1: Nhấp đúp trực tiếp vào tệp VBSP_SmartTools_v3.*.exe
   ↓
Bước 2: Khi cửa sổ xác nhận quyền quản trị (UAC) hiện ra → nhấn "Yes"
   ↓
Kết quả: Cửa sổ VBSP SmartTools v3.2 mở lên tức thì (không hiện cửa sổ đen)
```

> 💡 **Lưu ý:** Khi mở ứng dụng lần đầu, chương trình tự động tạo sẵn 2 thư mục con **`BAK`** (chứa tệp sao lưu CSDL Offline `.bak`) và **`Log`** (chứa báo cáo, nhật ký) ngay trong cùng thư mục chứa tệp `.exe`. Khi bấm dấu `X` đóng cửa sổ ứng dụng, toàn bộ tiến trình sẽ thoát sạch hoàn toàn.

---

## 2. Làm quen với Giao diện VBSP SmartTools v3.2 (7 Phân hệ & Chế độ Sáng/Tối)

```
┌──────────────────────────┬──────────────────────────────────────────────────┐
│ VBSP SmartTools v3.2     │                                                  │
├──────────────────────────┤                                                  │
│ 1. Tổng quan             │              VÙNG LÀM VIỆC CHÍNH                 │
│ 2. Shortcuts Desktop     │      (Mở rộng tối đa 100% chiều cao,             │
│ 3. Hỗ trợ Offline        │       không còn thanh Header chiếm chỗ)          │
│ 4. SmartCare             │                                                  │
│ 5. SmartLicense          │                                                  │
│ 6. Mạng & Smart HOSTS    │                                                  │
│ 7. Báo cáo & Nhật ký     │                                                  │
├──────────────────────────┤                                                  │
│ [Chi nhánh] · IP · HĐH   │                                                  │
│ Đồng hồ · [Info|Sáng|Mới]│ > Nhật ký trực tiếp   © 2026 Việt Anh Nguyễn...  │
└──────────────────────────┴──────────────────────────────────────────────────┘
```

* **Giao diện Xanh Cobalt Hoàng Gia VBSP & Đổi Sáng/Tối 1-Click:** Mặc định tông xanh lam hoàng gia có lưới caro tinh tế kết hợp phông chữ **Google Sans** sắc nét; nhấn nút **Sáng / Tối** ở góc trên phải để đổi nhanh theo ý thích.
* **Đồng hồ thời gian thực & Giới thiệu (About):** Thanh tiêu đề hiển thị đồng hồ ngày giờ chạy từng giây (`dd/MM/yyyy HH:mm:ss`) giúp nhận biết ứng dụng luôn hoạt động ổn định, cùng nút **Giới thiệu** xem nhanh thông tin phiên bản và liên hệ hỗ trợ.

* **Chọn Chi nhánh (góc trên bên trái):** Ứng dụng tự nhận diện Chi nhánh theo địa chỉ mạng nội bộ của máy. Nếu đang dùng mạng ngoài cơ quan, bạn có thể nhấn vào tên Chi nhánh để chọn đúng đơn vị trong danh sách 34 Chi nhánh toàn quốc.
* **Nhật ký trực tiếp (thanh đáy):** Ghi lại rõ ràng từng bước thực hiện theo thời gian thực để dễ theo dõi khi cần hỗ trợ.

---

## 3. Tổng quan & Thiết lập 1-Click

* **Chức năng:** Hiển thị nhanh tình trạng máy tính (Hệ điều hành, tình trạng cấu hình mạng nội bộ, trạng thái CSDL Offline, số lượt đặt lại mật khẩu còn lại trong tháng) và cảnh báo sớm (ví dụ: cảnh báo cấu hình máy in trên Windows 11 24H2+).
* **Cách dùng:** Nhấn các thẻ **Thiết lập 1-Click** như *Chuẩn hóa máy trạm*, *Mở SmartCare Pro*, *Kiểm tra bản quyền* để đi nhanh tới công việc cần làm.
* **Kết quả:** Tiết kiệm thời gian thao tác, nắm ngay trạng thái tổng thể của máy trạm ngay khi mở ứng dụng.

---

## 4. Shortcuts & Trình duyệt (Tab Động & Dọn dẹp Desktop)

#### 4.1 Tạo Shortcuts theo Tab động
* **Chức năng:** Tạo biểu tượng truy cập nhanh các hệ thống nghiệp vụ VBSP lên màn hình Desktop (hỗ trợ chính xác ngay cả khi thư mục Desktop của máy được chuyển sang ổ `D:`, `E:` hoặc `OneDrive`).
* **Điểm mới v3.0:**
  * Các ứng dụng được chia theo **Tab danh mục linh hoạt** (*Nghiệp vụ lõi*, *Quản lý & Vận hành*, *Tiện ích & Cài đặt*).
  * Ứng dụng **QTVHUD** mới đã chính thức thay thế cho **HTQLVH (BDAInfo)** cũ.
  * Riêng máy thuộc **CN TP Huế** sẽ tự động hiển thị thêm Tab **Đặc thù TP Huế** chứa biểu tượng **Hue Webapp** (33 Chi nhánh khác sẽ không bị rối bởi mục này).
* **Cách dùng:**
  1. Chọn Tab tương ứng hoặc nhập tên ứng dụng vào ô tìm kiếm nhanh.
  2. Tích chọn các biểu tượng cần tạo (hoặc nhấn **"Chọn tất cả trong tab"**).
  3. Nhấn **"Tạo Shortcuts đã chọn"**.
* **Kết quả:** Biểu tượng mới được tạo gọn đẹp đúng trên Desktop, mở trực tiếp bằng trình duyệt chuẩn (Chrome/Edge).

#### 4.2 Rà soát & Gợi ý dọn dẹp Desktop (Desktop Shortcut Auditor)
* **Chức năng:** Quét toàn bộ biểu tượng trên Desktop (bao gồm cả Desktop dùng chung của máy) để phát hiện các biểu tượng đã cũ/đã thay thế (như `HTQLVH`, `BDAInfo`, `VBSPHUE WebApp`), biểu tượng trùng lặp hoặc hỏng đường dẫn.
* **Cách dùng:**
  1. Nhấn **"Quét Desktop"**.
  2. Xem danh sách các mục được gợi ý xóa (biểu tượng cá nhân của bạn luôn được giữ nguyên, không chọn xóa).
  3. Nhấn **"Dọn dẹp mục đã chọn"**.
* **Kết quả:** Màn hình Desktop sạch gọn, không còn biểu tượng cũ gây nhầm lẫn.

#### 4.3 Cập nhật Chrome & Edge Policy
* **Chức năng:** Cấu hình cho phép cửa sổ bật lên (Pop-up) và hiển thị nội dung ổn định cho các trang nghiệp vụ VBSP (bao gồm QTVHUD và các trang của TP Huế) trên cả Google Chrome và Microsoft Edge.
* **Cách dùng:** Nhấn **"Cập nhật Chrome & Edge Policy"**.
* **Kết quả:** Tránh lỗi bị chặn cửa sổ in ấn, báo cáo hoặc không đăng nhập được trên trình duyệt.

---

## 5. Mạng & Smart HOSTS (Tự động chuyển mạng cho TP Huế)

#### 5.1 Cấu hình danh sách địa chỉ nội bộ (Core Intranet HOSTS)
* **Chức năng:** Cập nhật chuẩn danh sách địa chỉ máy chủ nội bộ VBSP (đã bổ sung **QTVHUD**), tự động sao lưu bản cũ an toàn và không làm mất cấu hình riêng có sẵn trên máy.
* **Cách dùng:** Nhấn **"Áp dụng Core HOSTS"**. Nếu máy còn sót cấu hình eOffice cũ (hiện nay eOffice đã có ứng dụng riêng tự chạy cả trong lẫn ngoài cơ quan), nhấn **"Dọn dòng eOffice cũ"** để tránh lỗi khi dùng ngoài Internet.
* **Kết quả:** Truy cập ổn định tất cả ứng dụng nội bộ ngành.

#### 5.2 Chế độ Tự động chuyển mạng cho Hue Webapp (Riêng TP Huế)
* **Chức năng:** Tự động nhận diện khi máy tính đang ở trong mạng cơ quan (LAN/Wi-Fi nội bộ) hay đang ở ngoài Internet (ở nhà/4G) để tự điều chỉnh kết nối vào **Hue Webapp** luôn thông suốt mà người dùng không cần chỉnh tay.
* **Cách dùng:** Khi ứng dụng nhận diện máy thuộc **TP Huế**, mục điều khiển sẽ tự hiển thị — nhấn **"Cài đặt / Cập nhật chế độ tự động"** một lần duy nhất.
* **Kết quả:** Laptop mang đi làm hay mang về nhà đều mở `Hue Webapp` mượt mà tức thì.

---

## 6. CSDL SQL Offline (Sao lưu, Phục hồi & Đặt lại mật khẩu)

#### 6.1 Quản trị dịch vụ & Sao lưu / Phục hồi dữ liệu
* **Chức năng:** Bật/Tắt nhanh dịch vụ SQL Server, quét danh sách tệp sao lưu `.bak`, thực hiện **Sao lưu**, **Phục hồi** hoặc **Xóa CSDL** khi cần xử lý dữ liệu Điểm giao dịch Xã.
* **Cách dùng:** Chọn thư mục chứa tệp `.bak`, chọn bản sao lưu cần dùng và nhấn nút chức năng tương ứng.

> 🚨 **Nguy hiểm:** Trước khi **Phục hồi** hoặc **Xóa CSDL**, hãy chắc chắn đã sao lưu dữ liệu giao dịch mới nhất.

#### 6.2 Đặt lại mật khẩu người dùng & Mở khóa từ xa bằng Mã xác nhận
* **Chức năng:** Xem danh sách tài khoản, tìm kiếm nhanh và đặt lại mật khẩu cho 1 tài khoản hoặc toàn bộ tài khoản.
* **Hạn mức tháng:** Mặc định mỗi máy có **6 lượt đặt lại mật khẩu đơn / tháng** (tự làm mới vào đầu tháng sau; quản trị viên có thể điều chỉnh linh hoạt khi cần).
* **Khi hết lượt hoặc cần Đặt lại Tất cả:**
  1. Màn hình tự hiển thị **Mã Yêu Cầu ngắn (6 ký tự)**.
  2. Gửi mã này qua Zalo/điện thoại cho cán bộ hỗ trợ CNTT.
  3. Nhập **Mã Cấp Quyền (6 ký tự)** nhận được vào ô xác nhận (hoạt động ngay cả khi máy không có Internet).
* **Kết quả:** Mở khóa bổ sung lượt ngay lập tức mà không cần gửi phần mềm phụ hay điều khiển máy từ xa.

---

## 6. SmartCare (1 Bảng phẳng 8 Nhóm + Chuẩn hóa VBSP 1-Click)

Toàn bộ công cụ chăm sóc máy tính, dọn rác, kiểm tra phần cứng và tinh chỉnh Windows được gom gọn vào **1 bảng phẳng duy nhất gồm 8 nhóm** tách biệt rõ nét bằng thanh màu ngang, hỗ trợ **Chip lọc nhanh theo nhóm**, ô tìm kiếm và **3 chế độ hiển thị (*Chi tiết / Gọn / Lưới*)**:

* **Nút "Chuẩn hóa VBSP (1-Click)"** *(góc trên phải)*: Áp nhanh 14 tinh chỉnh an toàn nhất cho máy trạm ngân hàng chỉ bằng 1 cú bấm (có hộp xác nhận danh sách trước khi chạy, tự lưu bản khôi phục và không tự đụng tới BitLocker, Smart App Control hay di chuyển thư mục).
* **Nhóm 1 — Dọn rác, Bảo trì nhanh & Sửa lỗi Hệ thống:** Dọn Temp + Windows Update + WinSxS, xóa bộ nhớ đệm Chrome/Edge *(giữ nguyên mật khẩu & dấu trang)*, đặt lại Windows Update, và tự động kiểm tra/sửa lỗi tệp Windows.
* **Nhóm 2 — Mã hóa ổ đĩa BitLocker:** Tự đọc tình trạng mã hóa trên từng phân vùng (`C:`, `D:`, `E:`...); khi gạt **Tắt** sẽ tự giải mã nền và theo dõi thanh phần trăm về **`0%`**. *(Không tắt nguồn đột ngột khi đang giải mã).*
* **Nhóm 3 — Thư mục Hệ thống (`C:\_Temp` & Chuyển Thư mục mặc định 1-Click):** Chọn ổ đĩa đích (`C:`, `D:`, `E:`...) để chuyển gọn `Downloads` → `<Ổ>:\_Downloads`, `Documents` → `<Ổ>:\_My Documents` cùng `Desktop, Pictures, Music, Videos` vào bên trong `_My Documents` (mặc định mang theo file cũ an toàn).
* **Nhóm 4 — Bảo mật & Chống gián điệp Win 10/11:** Smart App Control *(có cảnh báo đỏ)*, SmartScreen, UAC Never Notify an toàn, tắt Reserved Storage *(thu hồi 7–10 GB ổ C)*, **tắt Windows Copilot & AI Recall**, và **hiện đuôi tệp tin** chống giả mạo mã độc.
* **Nhóm 5 — Debloat & Tinh gọn Windows:** Tắt Bing Search, quảng cáo Start Menu, Widgets Taskbar *(tiết kiệm RAM)*, tối ưu hiệu ứng giao diện mượt chữ và **gỡ ứng dụng rác cài sẵn an toàn** *(giữ nguyên Máy tính, Xem ảnh, Cắt ảnh, Cửa hàng và Trình duyệt)*.
* **Nhóm 6 — Chuẩn hóa giao diện & Hiệu năng:** Menu chuột phải Windows 10 cổ điển, định dạng số dấu chấm (`.`) & ngày `dd/MM/yyyy` cho Excel, Windows Photo Viewer siêu nhẹ, chặn Windows Update tự đè driver máy in, tắt Fast Startup / P2P và tối ưu nguồn *(bảo vệ CSDL giao dịch xã)*.
* **Nhóm 7 — Tối ưu dịch vụ thừa:** Tắt các dịch vụ cực ít dùng (*Telemetry, nhóm Xbox, Fax, Bản đồ offline, SysMain trên SSD*) — an toàn tuyệt đối cho mạng LAN/WAN, SQL, máy in và chữ ký số; có nút **Rollback** khôi phục 1 chạm.
* **Nhóm 8 — Máy in LAN (Win 10/11 24H2+), Ổ cứng S.M.A.R.T & Đo Mạng:** Xóa lệnh in kẹt, kiểm tra & khôi phục cấu hình chia sẻ máy in mặc định trên Win 11 24H2+, đọc nhiệt độ/hao mòn SSD NVMe và đo độ trễ mạng nội bộ.

---

## 7. SmartLicense — Kiểm tra Bản quyền & In Báo cáo A4

* **Chức năng:** Kiểm định toàn diện 12 hạng mục về bản quyền Windows 10/11, Microsoft Office (kể cả Office 2019/2021/2024/365), phát hiện phần mềm bẻ khóa không hợp lệ và kiểm tra tiêu chuẩn an toàn máy tính (TPM, Secure Boot, bảo mật Windows).
* **Cách dùng:** Nhấn **"Chạy kiểm định"** và chờ vài giây để xem **Điểm Tuân thủ (0–100)** cùng bảng chi tiết từng hạng mục.
* **Kết quả:** Có thể lọc nhanh mục *Vi phạm / Cảnh báo* và nhấn **"Xuất & In Báo cáo A4"** để mở bản in đẹp lưu hồ sơ kiểm tra.

---

## 10. Báo cáo & Nhật ký hoạt động

* **Chức năng:** Xem lại toàn bộ lịch sử báo cáo SmartCare, SmartLicense, CSDL và nhật ký hoạt động đã lưu.
* **Cách dùng:** Chọn tệp ở danh sách bên trái để đọc nội dung được trình bày rõ ràng theo bảng biểu; dùng các nút **In A4**, **Sao chép** hoặc **Mở thư mục Log** khi cần gửi báo cáo cho phòng CNTT.

---

## 11. Cơ chế Tự động Cập nhật thông minh

* **Hoàn toàn yên tĩnh khi chạy nội bộ:** Khi máy tính ở mạng nội bộ không có Internet, ứng dụng bỏ qua bước kiểm tra trong tích tắc và **không hiện bất kỳ thông báo lỗi nào**.
* **Đồng bộ chính sách âm thầm:** Khi quản trị viên điều chỉnh hạn mức lượt đặt lại mật khẩu hoặc thông tin cấu hình mới, ứng dụng tự cập nhật ngầm trong nền mà không làm gián đoạn công việc.
* **Thông báo khi có phiên bản mới:** Khi có bản nâng cấp ứng dụng mới, một dải thông báo màu xanh xuất hiện ở đầu màn hình kèm nội dung cải tiến:
  * Nhấn **"Cập nhật & Khởi động lại"**: Ứng dụng tự tải bản mới, kiểm tra an toàn và tự mở lại phiên bản mới nhất.
  * Nhấn **"Để sau"**: Tiếp tục sử dụng bình thường.

---

## 12. Câu hỏi thường gặp (FAQ)

* **Máy tôi đặt Desktop ở ổ `D:` hoặc `OneDrive`, tạo shortcut có bị lỗi không?**  
  Không. Ứng dụng tự động xác định chính xác vị trí Desktop thực tế của máy tính trên mọi phân vùng ổ đĩa.
* **Tôi ở Chi nhánh ngoài TP Huế thì có bị cài nhầm Hue Webapp không?**  
  Không. Các tùy chọn và tác vụ của `Hue Webapp` chỉ tự động xuất hiện trên máy thuộc đơn vị TP Huế.
* **Sau khi sửa chia sẻ máy in trên Windows 11 mà máy khác không in được thì làm sao?**  
  Vào **SmartCare & Tinh chỉnh → Nhóm 8 Máy in LAN**, nhấn **"Kiểm tra LAN"** rồi nhấn nút **"Rollback Máy in HĐH"** để trả cấu hình máy in về đúng nguyên bản của Windows.
* **Tạo shortcut QTVHUD xong mở lên có cần tự sửa mạng không?**  
  Không. Ở mục **Shortcuts Desktop**, ô *"Tự đồng bộ Core HOSTS & Flush DNS"* đã bật sẵn mặc định nên chỉ cần tạo shortcut là mở QTVHUD đăng nhập được ngay.
* **Chuyển thư mục `Downloads` và `My Documents` sang ổ `D:` có làm mất dữ liệu cũ không?**  
  Không. Mặc định ô *"Di chuyển file cũ"* đã được tích sẵn để tự động dời dữ liệu cũ sang ổ mới an toàn (bỏ qua các tệp đang mở khóa).

---
*VBSP SmartTools v3.2.8 — Cập nhật ngày 11/12/2026 — © 2026 Copyright by Việt Anh Nguyễn · VBSP Huế.*
