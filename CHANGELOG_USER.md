## Phiên bản v3.3.6 - Ngày 26/12/2026
### Bổ Sung Chức Năng Quét & Xuất Hồ Sơ Cấu Hình Máy Chi Tiết (1-Click)

1. **Xuất hồ sơ cấu hình máy ngay trên trang Tổng quan Hệ thống:**
   * Bấm nút **`Xuất hồ sơ máy (.md)`** ở góc phải để quét đầy đủ thông tin máy (Tên máy, Tài khoản, Windows & bản quyền, Model/Serial, CPU, RAM từng thanh, Ổ cứng & phân vùng, Microsoft Office, mạng LAN/Wi-Fi, Máy in) và tự động lưu gọn vào thư mục con **`HoSoMay\`** cùng cấp với ứng dụng.
   * Có sẵn nút **`HoSoMay`** mở nhanh thư mục chứa toàn bộ hồ sơ đã quét.

---

## Phiên bản v3.3.5 - Ngày 11/12/2026
### Tinh Gọn Giao Diện Mạng & Smart HOSTS

1. **Giao diện Mạng & Smart HOSTS gọn gàng, trực quan hơn:**
   * Ẩn các dòng thông báo thừa, rút gọn nhãn **Dòng lõi**, hiển thị rõ vị trí thư mục lưu trữ bản sao lưu HOSTS và mở rộng khung xem tệp HOSTS cho các đơn vị.

---

## Phiên bản v3.3.4 - Ngày 11/12/2026
### Tối Ưu File HOSTS Gọn Đẹp & Chuẩn Hóa Thông Báo Cập Nhật Theo Từng Chi Nhánh

1. **Làm gọn file HOSTS tự động:**
   * Tự động loại bỏ các dòng trống thừa trong file HOSTS, mỗi phân đoạn chỉ cách nhau đúng 1 dòng trắng gọn gàng.
2. **Chuẩn hóa thông báo cập nhật theo chi nhánh:**
   * Hiển thị gọn gàng, đúng nội dung áp dụng cho từng đơn vị trong toàn hệ thống 34 Chi nhánh VBSP.

---

## Phiên bản v3.3.3 - Ngày 11/12/2026
### Tối Ưu File HOSTS Gọn Đẹp & Nâng Cấp Tự Động Chuyển Mạng Hue Webapp

1. **Làm gọn file HOSTS tự động:**
   * Tự động loại bỏ các dòng trống thừa trong file HOSTS, mỗi phân đoạn chỉ cách nhau đúng 1 dòng trắng gọn gàng.
2. **Nâng cấp tự động chuyển mạng cho Hue Webapp (TP Huế):**
   * Chuyển sang định dạng gọn 2 dòng (`# VBSP_HUE_AUTO`), tự động bật IP nội bộ khi ở trong cơ quan (LAN/WAN) và tự động gỡ khi ra ngoài Internet (Wi-Fi nhà/4G), đồng thời tự kiểm tra dự phòng mỗi 10 phút.

---

## Phiên bản v3.3.2 - Ngày 11/12/2026
### Cài Đặt Vĩnh Viễn 1-Click Extension eOffice Cho Mozilla Firefox (Đã Ký Số Mozilla)

1. **Cài đặt vĩnh viễn cho Firefox chỉ với 1 lần bấm:**
   * Gói tiện ích lọc văn bản eOffice cho Firefox đã được ký số chính thức bởi Mozilla và tích hợp sẵn bên trong ứng dụng.
   * Người dùng chỉ cần bấm **`Cài Firefox`** trong mục **Tiện ích Mở rộng** rồi khởi động lại Firefox là sử dụng vĩnh viễn 100% Offline, không bị mất khi tắt trình duyệt.

---

## Phiên bản v3.3.1 - Ngày 11/12/2026
### Hỗ Trợ Cài Đặt Riêng Lẻ Extension eOffice Cho Từng Trình Duyệt (Edge / Chrome / Firefox)

1. **Chọn cài đặt riêng lẻ theo đúng trình duyệt đang dùng:**
   * Tự nhận diện **Microsoft Edge**, **Google Chrome** và **Mozilla Firefox** trên máy và cho phép chọn cài riêng từng trình duyệt, không tự động cài tràn lan vào tất cả trình duyệt.
2. **Mở rộng tương thích Mozilla Firefox:**
   * Bổ sung cấu hình tương thích chuẩn cho Firefox, hỗ trợ cài tự động vĩnh viễn khi có gói `.xpi` đã ký hoặc mở nhanh trang nạp thử trong 1 lần bấm.

---

## Phiên bản v3.3.0 - Ngày 11/12/2026
### Ra Mắt Phân Hệ Mới "Tiện Ích Mở Rộng" (Word QĐ 4888, Excel VBSP & Extension Lọc Văn Bản eOffice)

1. **Thêm mục "Tiện ích Mở rộng" ngay trên thanh menu bên trái (sau Hỗ trợ Offline):**
   * Cho phép quét trạng thái, cài đặt trọn bộ 1-Click, nâng cấp hoặc gỡ bỏ 3 tiện ích văn phòng thiết yếu ngay trong VBSP SmartTools.
2. **Word — Tiện ích Thể thức QĐ 4888 (`VBSP_TheThucAddIn`):**
   * Tự động cài đặt chứng chỉ tin cậy và kích hoạt thanh công cụ **"Tiện ích VBSP"** trong Word (rà soát thể thức QĐ 4888, chính tả, đọc tiền, CCCD 12 số, chèn địa danh & ngày), đồng thời tự dọn add-in cũ bị trùng lặp.
3. **Excel — Tiện ích VBSP Pro (`VBSP_ExcelAddIn.xlam`):**
   * Hợp nhất đầy đủ hàm đọc tiền (`=VND`, `=DocSo`), bù số 0 CCCD/SĐT, tách Họ tên, đọc ngày, bỏ dấu, chuyển mã TCVN3/VNI và căn trang in A4 (`Ctrl+Shift+P`).
   * **Khắc phục triệt để lỗi hiển thị dấu `?`** trong hộp thoại hướng dẫn tiếng Việt và tự động thay thế các bản cũ.
4. **Trình duyệt Chrome / Edge — Lọc Văn bản eOffice & Trợ lý (`VBSP_eOfficeExtension`):**
   * Lọc nhanh văn bản `eoffice.vbsp.vn` theo 10 Phòng/Tổ và Họ tên, chặn quảng cáo (tự miễn trừ trang nội bộ), phím tắt VBSP mới nhất và **bảo vệ két điền nhanh tài khoản bằng Mã PIN mã hóa an toàn**.

---

## Phiên bản v3.2.9 - Ngày 11/12/2026
### Hiển Thị Ghi Chú Cập Nhật Ngắn Gọn Có Dấu & Tooltip Đầy Đủ Theo Từng Ý

1. **Ghi chú cập nhật ngắn gọn, dễ hiểu bằng tiếng Việt có dấu:**
   * Chuẩn hóa nội dung thông báo bản mới ngắn gọn, thân thiện với người sử dụng (dùng **Changelog & HDSD**, không hiện tên tệp kỹ thuật).
2. **Xem đầy đủ từng ý khi di chuột vào thông báo cập nhật:**
   * Khi ghi chú dài bị rút gọn (`...`), chỉ cần đưa trỏ chuột vào sẽ hiển thị khung **Tooltip** trình bày rõ ràng từng ý xuống dòng riêng biệt.

---

## Phiên bản v3.2.8 - Ngày 11/12/2026
### Tự Động Tạo Sẵn HDSD & Nhật Ký Cập Nhật Trên Mọi Máy Trạm + Hiển Thị Phân Loại POS (Hội sở / PGD / Ngoại mạng)

1. **Tự động khởi tạo sẵn Hướng dẫn Sử dụng & Lịch sử thay đổi trên mọi máy:**
   * Chỉ cần mang duy nhất 1 tệp `VBSP_SmartTools.exe` sang bất kỳ máy tính hay chi nhánh nào, ứng dụng tự tạo thư mục `BAK` và `Log`, tự sinh sẵn `HUONG_DAN_SU_DUNG.md` và `CHANGELOG_USER.md` ngay trong `Log` (hoạt động cả khi không có Internet, và tự cập nhật bản mới từ GitHub khi có mạng).
2. **Hiển thị tự động loại điểm giao dịch `POS` ngay trên thanh thông tin bên trái:**
   * Tự nhận diện theo dải IP mạng nội bộ và hiển thị gọn 1 dòng ngay dưới dòng LAN: **`Hội sở`** (dải chi nhánh `10.<CN>.0.x`), **`PGD`** (dải phòng giao dịch `10.<CN>.20x.y`), hoặc **`Ngoại mạng`** (khi dùng Wi-Fi/4G ngoài cơ quan).

---

## Phiên bản v3.2.7 - Ngày 11/12/2026
### Bổ Sung Lại Shortcut HTQLVH (BDAInfo) & Tinh Gọn Danh Sách Shortcuts

1. **Bổ sung lại phím tắt `HTQLVH (BDAInfo)`:**
   * Thêm lại phím tắt **HTQLVH (BDAInfo)** trong nhóm *Quản lý & Vận hành* để phục vụ nghiệp vụ điều chuyển vốn.
2. **Tinh gọn tên & mô tả phím tắt:**
   * Rút gọn tên **eOffice** (*Văn phòng điện tử*), gọn mô tả **QTVHUD** (*Quản trị vận hành HUD*), và loại bỏ phím tắt **QLHC (Phòng GD)** đã ngừng hoạt động.

---

## Phiên bản v3.2.6 - Ngày 10/12/2026
### Tự Động Đóng Bản Cũ & Khởi Động Lại Bản Mới Hoàn Toàn Tự Động Khi Cập Nhật

1. **Cập nhật 1 chạm hoàn toàn tự động:**
   * Khi nhấn **"Cập nhật & Khởi động lại"**, ứng dụng sẽ tự tải phiên bản mới, kiểm tra an toàn, **tự động đóng phiên bản cũ**, thay thế tệp và tự mở lại ngay phiên bản mới nhất — người dùng không cần phải tự đóng thủ công bản cũ nữa.

---

## Phiên bản v3.2.5 - Ngày 10/12/2026
### Báo Trạng Thái Internet (Có/Không), Cập Nhật Đúng Dòng HOSTS Bảo Toàn Phần Mềm Riêng, Tăng Tốc SmartCare & Chuẩn 34 Chi Nhánh Mới

1. **Hiển thị trạng thái `Internet: Có / Không` ngay trên dòng LAN:**
   * Tự động kiểm tra nhanh kết nối Internet khi mở ứng dụng giúp nhận biết ngay máy đang có Internet hay chỉ chạy mạng nội bộ cơ quan.
2. **Cập nhật thông minh đúng dòng HOSTS theo từng Shortcut:**
   * Khi chọn tạo phím tắt nào, ứng dụng chỉ cập nhật đúng dòng địa chỉ của phần mềm đó trong file `hosts`, **tuyệt đối không làm thay đổi hay ảnh hưởng các cấu hình phần mềm riêng** của từng chi nhánh.
3. **Sửa triệt để lỗi SmartCare tải chậm khi mở:**
   * Mở tab **SmartCare** giờ đây hiển thị đầy đủ 8 nhóm tức thì trong tích tắc, không còn tình trạng chờ quay vòng.
4. **Hoàn thiện đủ 34/34 tên Chi nhánh theo 34 tỉnh/thành phố mới:**
   * Cập nhật chuẩn xác `CN Quảng Trị`, `CN Gia Lai`, `CN Đồng Nai` (cùng `CN Lào Cai`, `CN An Giang`) khớp đủ 34/34 đơn vị toàn quốc.

---

## Phiên bản v3.2.4 - Ngày 10/12/2026
### Kích Hoạt Tự Động Cập Nhật Qua GitHub, Tối Ưu Shortcuts Desktop, Chọn 34 Chi Nhánh Gọn & Cửa Sổ Giới Thiệu Mới

1. **Chính thức kích hoạt cơ chế Tự động Cập nhật thông minh qua GitHub:**
   * Từ phiên bản `v3.2.4` trở đi, khi máy có Internet, ứng dụng tự động kiểm tra bản mới nhất trên kênh phát hành chính thức (`VBSP_SmartTools.exe`), xác thực chữ ký an toàn và hỏi người dùng cập nhật 1 chạm.
2. **Tối ưu giao diện `Shortcuts Desktop` & Dọn dẹp màn hình nền:**
   * Tên phím tắt **Intellect iDC** gọn gàng (bỏ chữ `(Flags)`); tự động cảnh báo đề nghị cài thêm **Google Chrome** nếu máy chưa có Chrome để chạy Intellect iDC tương thích tối đa.
   * Rút gọn nút **Cập nhật Policy** và đưa nút **Tạo Shortcuts (x)** lên ngay đầu thanh công cụ bên trái ô tìm nhanh.
   * **Desktop Shortcut Auditor** tự động xếp các mục đề xuất xóa (*Định dạng .url cũ, Đã thay thế, Trùng lặp*) lên đầu bảng, tiếp theo là *Hợp lệ*, cuối cùng là *Cá nhân* giúp chọn xóa cực nhanh.
3. **Hiển thị đủ 34 Chi nhánh không cần cuộn & Cửa sổ Giới thiệu 3 cột gọn đẹp:**
   * Bảng chọn 34 Chi nhánh hiển thị đầy đủ trên 1 khung nhìn không có thanh cuộn dọc.
   * Cửa sổ **Giới thiệu** sắp xếp 3 khung ngang gọn gàng (*Tác giả · Hỗ trợ Kỹ thuật · Kiến trúc lõi*) và thẻ Tổng quan hiển thị đúng số phiên bản + số build thực tế.

---

## Phiên bản v3.2.3 - Ngày 10/12/2026
### Mở Rộng Tối Đa Không Gian Làm Việc, Dịu Mắt Hơn, SmartCare Siêu Gọn & Kiểm Tra Máy In LAN Thông Minh

1. **Mở rộng tối đa không gian làm việc chính:**
   * Đưa toàn bộ thông tin Chi nhánh, Mạng/IP, Hệ điều hành, Hạn mức, Đồng hồ thời gian thực và 3 nút tiện ích (*Giới thiệu / Sáng-Tối / Cập nhật*) gọn gàng vào nửa dưới thanh menu bên trái, giải phóng hoàn toàn thanh tiêu đề phía trên.
2. **Màu sắc bảng hiển thị dịu mắt hơn:**
   * Tinh chỉnh sắc độ xanh lam trong các bảng dữ liệu với hiệu ứng ánh sáng chuyển tiếp nhẹ xuyên chéo giúp nhìn lâu không bị chói mắt.
3. **Sửa triệt để lỗi quay vòng khi mở SmartCare & tối ưu giao diện bảng:**
   * Tăng tốc độ tải SmartCare tức thì trên máy có nhiều ổ đĩa/phân vùng.
   * Neo cố định hàng tiêu đề cột (*Đề mục · Hiệu lực · Tình trạng · Nội dung*) khi cuộn danh sách, thêm đường kẻ dọc mảnh ngăn cách cột, dóng thẳng hàng mũi tên đường dẫn thư mục `→ D:\...`, và gom toàn bộ thanh lọc + 3 biểu tượng chế độ xem gọn trên 1 hàng duy nhất.
4. **Kiểm tra chia sẻ máy in LAN Win 11 24H2+ thông minh:**
   * Tự động kiểm tra xem máy có bị cài bản vá máy in cũ hay chưa: chỉ bật nút **"Phục hồi mặc định HĐH"** khi phát hiện có can thiệp hoặc chưa xác minh được; tự động khóa nút này khi máy đang sạch chuẩn mặc định.

5. **Cập nhật tên Chi nhánh theo địa danh mới:**
   * Đổi tên `CN Yên Bái` thành **CN Lào Cai** và `CN Kiên Giang` thành **CN An Giang** trong danh sách 34 Chi nhánh toàn quốc.

---

## Phiên bản v3.2.2 - Ngày 10/12/2026
### Diện Mạo Xanh Cobalt Hoàng Gia VBSP, Font Google Sans, Sửa Treo SmartCare, Thu Gọn SmartLicense, Đồng Hồ Live & Giới Thiệu

1. **Diện mạo Xanh Cobalt Hoàng Gia VBSP có lưới caro tinh tế & phông chữ Google Sans:**
   * Nâng cấp toàn bộ giao diện sang tông xanh lam hoàng gia chuyển sắc sáng–tối hiện đại, nổi khối, kết hợp phông chữ **Google Sans** sắc nét (nhúng sẵn chạy 100% không cần Internet).
2. **Khắc phục triệt để lỗi SmartCare quay vòng khi quét & căn thẳng hàng tuyệt đối:**
   * Tăng tốc vượt trội tốc độ quét tình trạng BitLocker, bảo mật và dịch vụ trên máy nhiều ổ cứng; toàn bộ nút bấm và nhãn trạng thái trong **SmartCare** nay thẳng hàng dọc sắc nét.
3. **Thu gọn bảng điểm SmartLicense:**
   * Gom vùng *Sức khỏe & Tuân thủ* thành 1 thanh ngang gọn gàng, nhường tối đa không gian màn hình để đọc dễ dàng 12 nhóm kiểm định bản quyền bên dưới.
4. **Thêm Đồng hồ thời gian thực, nút Giới thiệu (About) & tinh gọn nhãn chi nhánh:**
   * Hiển thị đồng hồ ngày giờ (`dd/MM/yyyy HH:mm:ss`) chạy liên tục trên thanh tiêu đề để dễ dàng nhận biết ứng dụng đang hoạt động mượt mà; bổ sung cửa sổ **Giới thiệu** đầy đủ thông tin phiên bản và tác giả; loại bỏ chữ chi nhánh lặp lại thừa trên giao diện.

---

## Phiên bản v3.2.1 - Ngày 10/12/2026
### Phông Chữ Tiếng Việt Mượt Mà, Hoàn Thiện Giao Diện SmartLicense/SmartCare & Tự Tạo Thư Mục `BAK` / `Log`

1. **Nâng cấp phông chữ tiếng Việt hiện đại & mượt mà:**
   * Chuyển toàn bộ giao diện sang phông chữ tiếng Việt chuyên biệt sắc nét, dễ đọc hơn trên cả chế độ Sáng và Tối (hoạt động hoàn toàn ngoại tuyến không cần Internet).
2. **Sửa lỗi hiển thị SmartLicense & Căn thẳng hàng SmartCare:**
   * Khắc phục hoàn toàn lỗi chữ dài bị đè lên nhau trong bảng kiểm định bản quyền **SmartLicense**.
   * Rút gọn tên mục thành **SmartCare** và căn thẳng hàng toàn bộ các cột giữa các nhóm giúp dễ tra cứu hơn.
3. **Bổ sung thông tin bản quyền:**
   * Hiển thị gọn gàng dòng bản quyền `© 2026 Copyright by Việt Anh Nguyễn · VBSP Huế` ở thanh đáy ứng dụng.
4. **Tự động khởi tạo thư mục `BAK` và `Log` ngay cạnh ứng dụng:**
   * Khi mở ứng dụng, hệ thống tự tạo sẵn 2 thư mục con `BAK` (chứa tệp sao lưu CSDL Offline) và `Log` (chứa báo cáo, nhật ký) nằm ngay cùng thư mục với tệp chạy ứng dụng; mục **Hỗ trợ Offline** sẽ tự động tìm kiếm tệp sao lưu trong thư mục `BAK` này.

---

## Phiên bản v3.2 - Ngày 10/12/2026
### Gộp Thông Minh SmartCare & Tinh Chỉnh Windows, Tự Đồng Bộ Mạng Khi Tạo Shortcut QTVHUD & Chuẩn Hóa 1-Click

1. **Sắp xếp lại danh mục gọn gàng theo đúng tần suất sử dụng:**
   * 7 mục chính rõ ràng: **Tổng quan**, **Shortcuts Desktop**, **Hỗ trợ Offline**, **SmartCare & Tinh chỉnh**, **SmartLicense**, **Mạng & Smart HOSTS**, **Báo cáo & Nhật ký**.
2. **Tạo Shortcut QTVHUD và các phần mềm nội bộ đăng nhập được ngay:**
   * Tự động cập nhật cấu hình mạng nội bộ ngay khi tạo phím tắt trên màn hình nền, giúp mở **QTVHUD**, **iDC**, **TDCS**... và đăng nhập được ngay mà không cần thao tác thêm ở mục Mạng.
3. **Gộp toàn bộ SmartCare & Tinh chỉnh Windows vào một bảng duy nhất siêu trực quan:**
   * Xóa bỏ hoàn toàn các mục con rời rạc; gom toàn bộ 8 nhóm chăm sóc máy tính, dọn rác, kiểm tra ổ cứng, máy in và tinh chỉnh Windows vào cùng 1 danh sách dễ theo dõi, có bộ lọc nhanh theo nhóm và 3 chế độ hiển thị (*Chi tiết / Gọn / Lưới*).
4. **Bổ sung bộ công cụ tối ưu & bảo mật máy trạm ngân hàng thế hệ mới:**
   * **Nút "Chuẩn hóa VBSP (1-Click)"**: Cài đặt nhanh 14 tối ưu an toàn nhất chỉ bằng 1 cú bấm (có xác nhận trước khi chạy và cho phép khôi phục lại như ban đầu).
   * Tắt Windows Copilot & AI Recall (bảo vệ dữ liệu màn hình), hiện đuôi tệp tin chống giả mạo văn bản, tắt quảng cáo/Widgets giúp máy nhẹ hơn, dọn bộ nhớ đệm Chrome/Edge mà giữ nguyên mật khẩu và dấu trang, gỡ ứng dụng rác cài sẵn an toàn, và kiểm tra sửa lỗi tệp Windows tự động.

---

## Phiên bản v3.1 - Ngày 10/12/2026
### Đổi Tên Thành VBSP SmartTools, Bổ Sung Tinh Chỉnh Windows Toàn Diện & Nâng Độ Sáng Giao Diện Tối

1. **Đổi tên thương hiệu thành `VBSP SmartTools`:**
   * Tên gọi mới gọn gàng, chuyên nghiệp và dễ nhận diện cho bộ công cụ quản trị, kiểm tra và tối ưu máy trạm VBSP.
2. **Bổ sung phân hệ mới `Tinh chỉnh Windows` (1 bảng duy nhất gom 5 nhóm rõ nét):**
   * **Kiểm tra & Tắt BitLocker an toàn:** Hiển thị tình trạng mã hóa của từng ổ đĩa (`C:`, `D:`, `E:`...), cho phép gạt tắt và tự động theo dõi phần trăm giải mã cho đến khi hoàn thành `0%`, giúp tránh rủi ro mất dữ liệu khi máy lỗi Windows.
   * **Công tắc trượt Bảo mật & Hệ thống:** Bật/tắt nhanh Smart App Control (có cảnh báo an toàn), SmartScreen, chế độ UAC không hiện thông báo phiền nhiễu mà không ảnh hưởng ứng dụng Windows, và giải phóng 7–10 GB bộ nhớ dự trữ cập nhật.
   * **Tiện ích chuẩn hóa Windows 10/11:** Khôi phục menu chuột phải Windows 10 đầy đủ, chuẩn hóa định dạng số thập phân dấu chấm (`.`) & ngày `dd/MM/yyyy` cho Excel, khôi phục trình xem ảnh Windows Photo Viewer siêu nhẹ, chặn Windows Update tự đè driver máy in cũ.
   * **Chuẩn hóa thư mục tạm `C:\_Temp` & Chuyển 1-Click Thư mục mặc định:** Dễ dàng chuyển nhanh `Downloads` → `<Ổ>:\_Downloads`, `Documents` → `<Ổ>:\_My Documents` cùng `Desktop, Pictures, Music, Videos` sang ổ `C:`, `D:`, `E:`... tùy chọn (có tùy chọn tự động mang theo dữ liệu cũ).
   * **Tối ưu dịch vụ thừa & Khôi phục 1-Click:** Tắt các dịch vụ cực kỳ ít dùng (Xbox, Fax, Bản đồ offline, Telemetry...) giúp máy mượt hơn mà không ảnh hưởng mạng cơ quan, máy in hay Internet; luôn hỗ trợ nút **1-Click Rollback** trả về như ban đầu.
3. **Nâng độ sáng cho Giao diện Tối:**
   * Tăng độ sáng nền và đường kẻ phân tách từng nhóm giúp nhìn rõ ràng, sắc nét hơn khi sử dụng chế độ Tối.

---

## Phiên bản v3.261209.1522 - Ngày 09/12/2026
### Giao Diện Đa Màu Sắc Tươi Sáng Bóng Bẩy (Sáng/Tối), Cài Đặt Phần Mềm Offline 1-Click & Cấu Hình Máy Chi Tiết

1. **Giao diện Đa Màu Sắc Tươi Sáng, Bóng Bẩy & Nút đổi Sáng/Tối 1-Click:**
   * Chuyển sang phong cách tươi sáng, sắc nét, nút bấm 3D bóng bẩy và phân màu rõ ràng cho từng nhóm chức năng; có nút chuyển nhanh chế độ **Sáng / Tối** ngay góc trên phải.
2. **Tải & Cài đặt Phần mềm Offline VBSP trực tiếp 1-Click:**
   * Bổ sung nút **"Tải & Cài đặt Offline"** ngay tại trang *CSDL SQL Offline* và thẻ *Tổng quan* — tự động tải bộ cài mới nhất từ máy chủ nội bộ và mở trình cài đặt ngay lập tức (loại bỏ biểu tượng `Offline (Install)` thừa).
3. **Trang Tạo Shortcuts 1 màn hình duy nhất:**
   * Đổi tên thành **Tạo Shortcuts**, bỏ các tab lồng nhau, hiển thị gọn tất cả phím tắt theo từng nhóm màu sắc (mục *Đặc thù TP Huế* chỉ hiện khi dùng tại TP Huế) kèm 3 chế độ xem (*Lưới / Chi tiết / Siêu gọn*).
4. **Cấu hình máy tính chi tiết & Tooltip từng ổ đĩa tại Tổng quan:**
   * Hiển thị trực quan HĐH, CPU, Bộ nhớ RAM, số lượng ổ cứng và dung lượng trống; di chuột vào thẻ **Ổ cứng** sẽ hiện bảng chi tiết dung lượng từng phân vùng (`C:`, `D:`, `E:`...).

---

## Phiên bản v3.261209.1450 - Ngày 09/12/2026
### Giao Diện Xanh Ngọc Lục Bảo Dịu Mắt, Hiển Thị Đầy Đủ Thông Tin Phiên Giao Dịch Xã & Tối Ưu Shortcuts

1. **Giao diện Xanh Ngọc Lục Bảo mới & Tối ưu không gian:**
   * Đổi nền tối sang tông **Xanh Ngọc Lục Bảo** dịu mắt, tương phản rõ nét.
   * Tinh gọn khoảng cách giúp xem trọn toàn bộ thẻ thông tin trên một màn hình mà không bị cắt ở đáy.
2. **Shortcuts 1 vùng duy nhất & 3 chế độ xem:**
   * Mặc định hiển thị **Tất cả** các phím tắt được nhóm rõ ràng theo từng mục đích, kèm bộ lọc nhanh và **3 chế độ hiển thị**: *Lưới gọn*, *Bảng chi tiết* và *Siêu gọn*.
3. **Hiển thị đầy đủ thông tin CSDL Offline (`VbspOffline`):**
   * Tự động tải và hiển thị trực quan **Đơn vị (POS)**, **Điểm giao dịch xã**, **Ngày giao dịch**, **IP Máy chủ** cùng **Danh sách cán bộ** và thời gian đăng nhập gần nhất; hỗ trợ đặt lại mật khẩu chuẩn **`12345678`**.
4. **Hoàn thiện SmartCare Pro & SmartLicense Pro:**
   * Khắc phục hoàn toàn lỗi hiển thị khi bấm các mục kiểm tra; đồng bộ chính xác cả 8 nhóm tiện ích SmartCare và 12 nhóm kiểm định bản quyền.

---

## Phiên bản v3.0 - Ngày 09/12/2026
### Phiên Bản Thế Hệ Mới SmartToolsVBSP v3.0 — Giao Diện Hiện Đại, Tự Động Cập Nhật & Tối Ưu Toàn Diện Windows 10/11

1. **Ứng dụng độc lập 1 tệp duy nhất, giao diện hiện đại 7 phân hệ:**
   * Chạy trực tiếp siêu nhanh, không hiện cửa sổ đen, tắt là thoát sạch hoàn toàn.
   * Bố cục mới trực quan gồm 7 mục: *Tổng quan*, *Shortcuts & Trình duyệt*, *Mạng & Smart HOSTS*, *CSDL SQL Offline*, *SmartCare Pro*, *SmartLicense Pro*, *Báo cáo & Nhật ký*.

2. **Shortcuts linh hoạt theo Tab động & Trợ lý dọn dẹp Desktop:**
   * Cập nhật thay thế **HTQLVH (BDAInfo)** bằng ứng dụng **QTVHUD** mới.
   * Tạo biểu tượng chuẩn xác ngay cả khi thư mục Desktop được đặt trên ổ đĩa `D:`, `E:` hoặc `OneDrive`.
   * Tự động quét và gợi ý xóa các biểu tượng cũ, trùng lặp hoặc hỏng đường dẫn giúp màn hình Desktop luôn gọn gàng.
   * Hỗ trợ riêng ứng dụng **Hue Webapp** kèm chế độ tự động chuyển đổi mạng nội bộ / Internet cho đơn vị **TP Huế** (không ảnh hưởng tới các chi nhánh khác).

3. **Tối ưu & Kiểm tra bản quyền chuyên sâu cho Windows 10 / Windows 11:**
   * **Chia sẻ máy in LAN an toàn trên Windows 11 24H2+:** Tự cảnh báo không áp dụng bản vá cũ gây lỗi kết nối, tự lưu cấu hình gốc và có nút **Khôi phục mặc định 1 chạm**.
   * Bổ sung kiểm tra sức khỏe ổ cứng SSD NVMe, tối ưu khởi động nhanh và đường truyền mạng nội bộ.
   * Kiểm tra bản quyền Windows, Office (kể cả Office 365/2021/2024) và các tiêu chuẩn an toàn máy tính, hỗ trợ xuất in báo cáo chuẩn A4.

4. **Tự động kiểm tra cập nhật thông minh & Quản lý hạn mức linh hoạt:**
   * Khi có kết nối Internet, ứng dụng tự kiểm tra bản mới âm thầm (không báo lỗi khi chạy nội bộ không có mạng) và hỏi ý kiến người dùng trước khi tự cập nhật.
   * Nâng hạn mức hỗ trợ đặt lại mật khẩu lên **6 lượt/tháng** (tự làm mới mỗi đầu tháng) và hỗ trợ mở khóa nhanh bằng mã xác nhận ngắn khi cần hỗ trợ từ xa.

---

## Phiên bản v260922.2000 - Ngày 22/09/2026
### Ẩn Tuyệt Đối 100% Cửa Sổ Dòng Lệnh Phía Sau (Windowless Launcher) & Loại Bỏ Chữ "True"

1. **Khởi chạy 0 cửa sổ Console (Windowless Launcher):**
   * Bổ sung bộ khởi chạy VBScript thông minh `SmartToolsVBSP.vbs` giúp mở ứng dụng ngay lập tức ở chế độ ngầm hoàn toàn.
   * Cập nhật file chạy `SmartToolsVBSP_BG.bat` và phím tắt Desktop `SmartToolsVBSP 2026.lnk` trỏ trực tiếp qua bộ khởi chạy không cửa sổ.
   * Khi khởi động ứng dụng từ Desktop hoặc bất kỳ đâu, hệ thống **hoàn toàn không làm xuất hiện cửa sổ đen PowerShell / Windows Terminal phía sau** dù chỉ trong chớp mắt.

2. **Triệt tiêu hoàn toàn chữ "True" hiển thị rác:**
   * Tối ưu hóa các lệnh gọi hàm hệ thống Win32 API trả về giá trị rỗng (void), loại bỏ hoàn toàn các ký tự `True` hoặc thông tin rác từng xuất hiện trên màn hình.

3. **Cải tiến tốc độ và độ ổn định khi kiểm thử tự động:**
   * Tối ưu luồng kiểm thử E2E tự động, đảm bảo ứng dụng khởi động và phản hồi hoàn hảo trong chưa đầy 3 giây, không còn bất kỳ hiện tượng treo chờ tiến trình.

---

## Phiên bản v260922.1800 - Ngày 22/09/2026
### Nâng Cấp Kiến Trúc Đa Cửa Sổ Độc Lập (Multi-Window) & Khắc Phục Triệt Để Nút Dọn Dẹp SmartCare

1. **Kiến trúc Đa Cửa Sổ Độc Lập (Multi-Window Edge App Mode):**
   * Khi nhấp vào các chức năng con trên bảng điều khiển chính (SmartCare, SmartLicense, Báo cáo & Nhật ký TrackLog, Hướng dẫn sử dụng), ứng dụng sẽ **mở một cửa sổ độc lập chuyên biệt riêng biệt** (tương tự các Form WinForms độc lập trước đây) thay vì bị bó hẹp trong modal popup nhỏ.
   * Kích thước được tối ưu rộng rãi theo chuẩn chuyên nghiệp:
     - **SmartCare System Center:** `1200 x 760 px` (Bố cục 2 cột: Sidebar 8 module bên trái + DataGridView 4 cột rộng rãi bên phải).
     - **SmartLicense Audit:** `1340 x 760 px` (Toàn cảnh 11 nhóm 36 hạng mục phân tích, không bị ép chữ hay tràn dòng).
     - **Trình duyệt Báo cáo & TrackLog:** `1250 x 760 px` (Danh mục cây tệp tin + Khung xem Markdown/Log có màu trực quan).
     - **Hướng dẫn sử dụng:** `950 x 700 px`.
   * Các cửa sổ con có thể di chuyển, thu nhỏ, làm việc song song hoàn toàn độc lập với cửa sổ chính.

2. **Nút "Dọn dẹp các mục" trong SmartCare hoạt động hiệu quả:**
   * Sau khi quét phân tích xong Module 1 (SmartCare Toàn Diện), người dùng nhấn nút **"🧹 Dọn dẹp các mục"** sẽ thực thi dọn dẹp thực tế: xóa các tệp rác Temp, Prefetch, RecycleBin, CrashDumps, Windows Update Cache và bộ đệm trình duyệt Chrome/Edge.
   * Dữ liệu trên bảng tự động làm mới ngay lập tức để phản ánh kết quả hệ thống sạch sẽ.
   * Tự động xuất báo cáo chi tiết định dạng Markdown lưu vào thư mục `Log/BaoCao_DonDep_*.md`.

3. **Tối ưu hóa Giao diện Trình duyệt Báo cáo & TrackLog (1360 x 780 px):**
   * **Danh sách tệp tin bên trái:** Đã loại bỏ ngày tháng, giờ và dung lượng; chỉ giữ lại Icon và Tên file; chiều rộng danh mục được căn chỉnh cố định 380px, hiển thị đầy đủ các tên file dài mà không bị che khuất hay cắt ngắn dấu ba chấm `...`.
   * **Vùng hiển thị nội dung bên phải:** Được mở rộng không gian lên gần 1000px; tự động chuyển đổi bảng biểu Markdown thành bảng chuyên nghiệp với quy chuẩn **tất cả nội dung trong các cột đều hiển thị trên một dòng duy nhất, tuyệt đối không bị ngắt dòng**.
   * **Tệp tin nhật ký Log text:** Áp dụng cơ chế bảo toàn dòng nguyên bản, các cột căn lề của nhật ký hệ thống hiển thị thẳng hàng, không bị méo mó.

4. **Cải thiện tốc độ mở trang & ổn định hệ thống:**
   * Tối ưu hóa thời gian tải các cửa sổ con cực nhanh (dưới 0.1 giây).
   * Kiểm thử E2E tự động qua Playwright đạt tỷ lệ thành công 100% trên toàn bộ các tính năng.

---

## Phiên bản v260918.1600 - Ngày 18/09/2026

1. **Chuẩn hóa quyền hạn tạo Shortcut Desktop (Không xóa vượt quyền):**
   * Hệ thống chỉ quét xóa và tạo lại đối với các phím tắt **được tích chọn trong bảng**.
   * Toàn bộ các phím tắt khác đang có sẵn trên màn hình Desktop của người dùng **được giữ nguyên vẹn 100%**, không bị xóa nhầm như trước.

2. **Ẩn hoàn toàn cửa sổ đen PowerShell khi khởi động:**
   * Khi mở công cụ, cửa sổ dòng lệnh đen của PowerShell được tự động ẩn ngay lập tức, mang lại trải nghiệm chuyên nghiệp như một ứng dụng độc lập.

3. **Chuẩn hóa Bảng Giới thiệu:**
   * Tên ứng dụng: `⚡ SmartToolsVBSP 2026`.
   * Bản quyền & Tác giả: `Nguyễn Việt Anh - Phòng CNTT - VBSP Huế`.
   * Đơn vị: `Ngân hàng Chính sách xã hội Chi nhánh Thành phố Huế`.

4. **Nút "Duyệt..." thư mục hoạt động chuẩn xác:**
   * Cả 2 nút "Duyệt..." tại Tab SmartVBSP và Tab SmartOffline đều mở hộp thoại chọn thư mục chuẩn Windows, luôn nổi lên hàng đầu và cập nhật đường dẫn tức thì.

5. **Nhận diện chuẩn xác địa chỉ IP Chi nhánh:**
   * Máy trạm có địa chỉ IP mạng nội bộ VBSP (ví dụ: `10.65.0.91`) được hệ thống nhận diện chính xác thuộc Chi nhánh Thành phố Huế và trỏ đúng máy chủ TTBC `10.65.0.55`, không còn hiển thị cảnh báo nhầm.

6. **Mở rộng danh mục kiểm định bản quyền SmartLicense (36 hạng mục):**
   * Ở chế độ xem trước, danh sách hiển thị đầy đủ 11 nhóm với 36 đề mục kiểm tra chi tiết theo cấu trúc phân tầng rõ ràng ở trạng thái `⏳ CHỜ QUÉT`.
   * Quét thực tế nhanh chóng, báo cáo chi tiết các mục Hợp lệ, Cảnh báo và Vi phạm.

7. **Hoạt động ổn định, không còn lỗi ngắt kết nối:**
   * Khắc phục triệt để hiện tượng văng thông báo "Failed to fetch", chuyển đổi qua lại giữa các chức năng SmartCare và SmartLicense mượt mà 100%.

---

## Cập nhật ngày 18/09/2026: Nâng Cấp Hoàn Thiện SmartCare 8 Modules, SmartLicense 11 Nhóm & Giao Diện Cam 3D Nổi Bật

### 🌟 Các Cải Tiến & Tính Năng Mới:
1. **Khôi phục đầy đủ 8 Phân hệ Bảo trì SmartCare:**
   - Hoàn thiện đầy đủ 8 modules bảo trì chuẩn nghiệp vụ: SmartCare toàn diện, Dọn dẹp Ghost/Sao lưu, Khắc phục kẹt lệnh in, Cấu hình chia sẻ máy in mạng LAN, Tạm hoãn Windows Update, Tối ưu hiệu năng mượt mà, Đọc sức khỏe ổ đĩa cứng và Đo kiểm tra kết nối mạng VBSP.
   - Bổ sung nút **"🧹 Dọn dẹp các mục"** trực tiếp trong phân hệ SmartCare Toàn Diện, giúp dọn sạch các tệp rác hệ thống và bộ nhớ đệm trình duyệt an toàn.
2. **Khôi phục chuẩn xác 11 Nhóm Kiểm tra Bản quyền SmartLicense:**
   - Tự động rà soát toàn diện 11 nhóm hạng mục bản quyền: Cấu hình phần cứng máy trạm, Bản quyền Windows, Bản quyền Office, Rà quét công cụ bẻ khóa crack, Tác vụ ngầm, Windows Defender, Tiến trình lạ, Dịch vụ bảo vệ bản quyền, Lịch sử lệnh tải lậu, Tệp HOSTS & Tường lửa, Phần mềm thương mại khác.
   - Tự động xuất kết luận tổng hợp đánh giá chuẩn xác mức độ Hợp lệ, Cảnh báo hoặc Vi phạm.
3. **Nút "Duyệt..." chọn thư mục hoạt động mượt mà:**
   - Nút Duyệt thư mục lưu trữ ứng dụng và thư mục chứa tệp sao lưu dữ liệu nay mở trực tiếp cửa sổ chọn thư mục Windows quen thuộc, luôn hiển thị nổi trên cùng để người dùng thao tác dễ dàng.
4. **Mặc định bỏ chọn toàn bộ phím tắt Desktop:**
   - Toàn bộ 12 ô chọn phần mềm tạo phím tắt (bao gồm cả QLHC và eOffice) mặc định đều để trống khi mở ứng dụng. Nút "Chọn / Bỏ tất cả" giúp thao tác tích chọn hoặc bỏ chọn toàn bộ nhanh chóng.
5. **Đổi mới diện mạo & Tiêu đề Cam 3D rực rỡ:**
   - Tiêu đề chính ứng dụng được chuyển sang màu cam nổi bật kết hợp hiệu ứng nổi khối 3D đa tầng tạo chiều sâu sang trọng.
   - Hai thẻ chuyển đổi chức năng chính được đổi tên chuyên nghiệp thành: **⚙ SmartVBSP** và **🗄 SmartOffline**.

---

## Cập nhật ngày 17/09/2026: Tự Động Nhận Diện IP Máy Chủ TTBC IMS Toàn Quốc & Tra Cứu 34 Chi Nhánh

### 🌟 Các Cải Tiến & Tính Năng Mới:
1. **Chuẩn hóa tự động địa chỉ máy chủ TTBC IMS:**
   - Ứng dụng tự động phát hiện dải mạng của máy tính và gán chính xác địa chỉ máy chủ TTBC theo quy tắc chuẩn: `10.<CN>.0.55` (trong đó `<CN>` là mã số Chi nhánh của bạn).
   - Ví dụ: Chi nhánh Tp.Huế tự động nhận diện máy chủ `10.65.0.55`, Chi nhánh Tp.Hà Nội là `10.6.0.55`, Chi nhánh Tp.Đà Nẵng là `10.64.0.55`...
2. **Cửa sổ tra cứu & lựa chọn Chi nhánh linh hoạt:**
   - Cạnh ô chọn **TTBC IMS** nay có huy hiệu hiển thị rõ Tên Chi nhánh và IP máy chủ đang áp dụng (ví dụ: `CN Tp.Huế (10.65.0.55) ⚙`).
   - Nhấp vào huy hiệu sẽ mở ra cửa sổ tra cứu danh mục **34 Chi nhánh VBSP trên toàn quốc**, cho phép tìm kiếm nhanh theo Tên hoặc số mã Chi nhánh, giúp cán bộ dễ dàng tạo phím tắt cho đơn vị khác hoặc khi làm việc ngoài mạng nội bộ.
3. **Tự động tạo phím tắt tiện ích VBSP Huế:**
   - Đối với các máy tính thuộc Chi nhánh Tp.Huế, khi tạo phím tắt hệ thống sẽ tự động tạo thêm phím tắt truy cập nhanh `VBSPHUE WebApp` ra màn hình Desktop.

---

# NHẬT KÝ CẬP NHẬT ỨNG DỤNG SMARTTOOLSVBSP (DÀNH CHO NGƯỜI DÙNG)

---

## Phiên Bản Nâng Cấp Giao Diện & Trải Nghiệm Mới (17/09/2026)

### 🌟 Các Cải Tiến & Tính Năng Mới:
1. **Khổ giao diện gọn gàng, ôm sát hoàn hảo:**
   - Cửa sổ ứng dụng được tinh chỉnh vừa vặn với nội dung hiển thị, loại bỏ hoàn toàn các khoảng đen thừa ở viền xung quanh.
2. **Shortcuts Desktop linh hoạt:**
   - Mặc định các ô chọn phím tắt trên Desktop để trống hoàn toàn, giúp người dùng tự do tích chọn các phần mềm thực sự cần dùng.
3. **Tự động kiểm tra hệ thống ngay khi mở ứng dụng:**
   - Ứng dụng tự động kiểm tra địa chỉ IP máy tính, nhận diện Chi nhánh / Phòng giao dịch, kiểm tra dịch vụ SQL Server, các bản sao lưu dữ liệu và trạng thái CSDL VbspOffline hiển thị ngay trong khung Nhật ký hoạt động.
4. **Xem Hướng dẫn sử dụng nhanh chóng:**
   - Nút "Xem HD sử dụng" mở trực tiếp tài liệu hướng dẫn chi tiết trong Trình duyệt báo cáo với đầy đủ định dạng đẹp mắt, hỗ trợ In và Sao chép.
5. **Nhật ký và Báo cáo tệp văn bản (.txt) rực rỡ sắc màu:**
   - Các file nhật ký và báo cáo kết quả quét dạng `.txt` được tự động tô màu đa sắc sống động (kết quả thành công màu xanh lá, cảnh báo màu vàng, lỗi màu đỏ, đề mục nổi bật), giúp dễ dàng theo dõi như các báo cáo đồ họa.
6. **Xem trước danh mục 11 Nhóm bản quyền SmartLicense:**
   - Mở cửa sổ Kiểm tra bản quyền sẽ hiển thị đầy đủ danh sách 11 nhóm hạng mục chuẩn bị kiểm tra ở trạng thái chờ quét.
7. **Bổ sung đầy đủ 8 phân hệ bảo trì SmartCare:**
   - Danh mục 8 công cụ bảo trì hiển thị trực quan ở cột bên trái; khi chọn công cụ nào sẽ hiển thị chi tiết các đề mục kỹ thuật và nút thực thi tương ứng ở cột bên phải.
8. **Chuẩn hóa giao diện nhận diện thương hiệu SmartToolsVBSP:**
   - Tiêu đề chính hiển thị chữ nổi 3D ánh kim hiện đại, bổ sung dòng thông tin bản quyền tác giả ở góc dưới bên phải giao diện.

---


## Cập nhật ngày 17/09/2026: Nâng Cấp Giao Diện Web UI 3D Chuyên Nghiệp & Chuẩn Hóa SmartToolsVBSP
- **Đổi tên thương hiệu**: Chính thức đổi tên toàn bộ công cụ sang **`SmartToolsVBSP`** (thay thế tên cũ SmartToolsVBSP).
- **Trải nghiệm bấm nút 3D sống động**: Toàn bộ nút bấm nay được thiết kế nổi khối 3D bóng bẩy, tươi sáng và có hiệu ứng lún xuống cơ học khi click như bấm phím thật.
- **Ô chọn & Radio hiện đại**: Các ô tích chọn và nút tròn được thiết kế lại sắc nét, phát sáng viền neon bắt mắt.
- **Kích thước rộng rãi, thoáng đãng**: Cửa sổ được mở rộng lên 740x820px giúp mọi thông tin và nhật ký hoạt động hiển thị rõ ràng, dễ nhìn.


## Cập nhật ngày 17/09/2026: Đồng bộ 100% Giao diện WinForms sang Hybrid UI
- **Bảo toàn thói quen sử dụng**: Giao diện mới của SmartToolsVBSP Hybrid giữ nguyên 100% vị trí các nút, cấp menu/tab và cấu trúc con như bản WinForms quen thuộc.
- **Không thay đổi vị trí**:
  * Các nút `SmartCare`, `SmartLicense`, `Xem lịch sử Báo cáo` nằm ngay trong Tab `Cấu hình VBSP` ở cụm 6 nút thao tác 2x3.
  * Hai nút `Xem HD sử dụng` và `Giới thiệu` nằm ngay góc trên của khung Nhật ký hoạt động ở đáy form.
- **Trình duyệt Báo cáo & TrackLog thông minh**: Hiển thị bảng biểu, tiêu đề, trạng thái bản quyền và khuyến nghị kỹ thuật đẹp mắt, chuyên nghiệp và hoạt động hoàn toàn Offline.

﻿# Nhật Ký Thay Đổi - SmartToolsVBSP 2026 (Dành Cho Người Sử Dụng)

---

## Phiên Bản v260917.1100 — Hoàn Thiện 100% Giao Diện & Tính Năng Bản Hybrid

### ✨ Các Tính Năng & Nâng Cấp Nổi Bật:
1. **Khắc phục triệt để lỗi khởi động:** Ứng dụng khởi động mượt mà, sẵn sàng làm việc ngay lập tức.
2. **Đồng bộ đầy đủ các phím tắt theo WinForms gốc:**
   - Hỗ trợ chọn nhanh chế độ làm việc cho **QLHC** (Trụ sở Chi nhánh hoặc Phòng Giao dịch).
   - Hỗ trợ chọn môi trường cho **eOffice** (Mạng LAN nội bộ hoặc Mạng Internet — hệ thống tự động thiết lập kết nối tối ưu).
   - Bổ sung nút **"Chọn tất cả"** giúp chọn nhanh toàn bộ ứng dụng chỉ bằng 1 cú click.
   - Đầy đủ các ứng dụng nghiệp vụ VBSP: Intellect iDC, TTBC VBSP, QLTDCS (WebADMIN, BACKEND, eKYC), Quản lý Thi đua Khen thưởng, HTQLVH, HTVHUD, Cài đặt Offline, Email VBSP.
3. **Quản trị CSDL SQL Server chuyên nghiệp (Tab 2):**
   - Cho phép chọn thư mục chứa file sao lưu .BAK bất kỳ trên máy tính qua nút **"Duyệt..."**.
   - Tự động quét và liệt kê danh sách các bản sao lưu để phục hồi nhanh chóng.
   - Đặt lại mật khẩu mặc định chuẩn nghiệp vụ: `12345678`.
   - Hỗ trợ chọn từng tài khoản cụ thể để đổi mật khẩu hoặc đổi mật khẩu toàn bộ.
   - Thống kê chi tiết lịch sử thực hiện từ tệp nhật ký.
4. **Trình duyệt Báo cáo & Nhật ký thông minh (100% Không Cần Mạng Internet):**
   - Toàn bộ báo cáo kiểm tra bản quyền (SmartLicense) và chẩn đoán bảo trì (SmartCare) được trình bày dạng bảng biểu chuyên nghiệp, màu sắc trực quan, rõ ràng ngay cả khi máy trạm hoàn toàn không kết nối Internet.
   - Tích hợp công cụ sao chép nội dung báo cáo, mở thư mục lưu trữ và mở xem bằng Notepad tiện lợi.
5. **Nhật ký hoạt động thời gian thực:** Luôn hiển thị đầy đủ thông tin máy tính, địa chỉ IP, đơn vị và các bước thực hiện.

---
