# Giai đoạn 1 — Phân tích & thiết kế website bán hàng

**Thời gian:** 03/12/2026–09/12/2026 · **Review:** 09/12/2026  
**Nguồn đối chiếu:** lộ trình Nhóm 1, `image-1.png` (sơ đồ khối) và `SoDoTrang.drawio.png` (sơ đồ trang hiện có).

## 1. Mục tiêu và phạm vi cần chốt

Giai đoạn 1 cần tạo đủ căn cứ để giai đoạn 2 code ngay, không phải hoàn thiện toàn bộ website. Ưu tiên một luồng bán hàng khép kín:

> Khách chọn sản phẩm → giỏ hàng → đặt hàng COD → quản trị viên tiếp nhận → xử lý và cập nhật trạng thái đơn.

### Phạm vi tối thiểu (MVP)

- Trang chủ, danh sách sản phẩm, tìm kiếm, lọc theo danh mục, phân trang.
- Chi tiết sản phẩm; kiểm tra và hiển thị tình trạng còn hàng.
- Giỏ hàng: thêm, tăng/giảm số lượng, xóa, tự tính tiền.
- Thanh toán COD: họ tên, SĐT, địa chỉ, ghi chú; validate SĐT đủ 10 số.
- Trang đặt hàng thành công, có mã đơn.
- Đăng nhập quản trị; chặn truy cập `/admin/*` khi chưa đăng nhập.
- Quản lý sản phẩm: thêm, sửa, ẩn; tên không rỗng, giá lớn hơn 0.
- Quản lý đơn: danh sách, lọc trạng thái, chi tiết, đổi trạng thái.
- Cơ sở dữ liệu tối thiểu: `categories`, `products`, `orders`, `order_details`, `admin_users`.

### Để sau, không đưa vào cam kết giai đoạn 1

Thanh toán online/QR/ví điện tử, hoàn tiền, khuyến mãi, tin tức, voucher, chatbot, thống kê doanh thu và tra cứu đơn bằng SĐT. Các mục này vẫn có thể xuất hiện trên sơ đồ với nét đứt để thể hiện định hướng, nhưng không làm trước khi MVP chạy tốt.

### Chín wireframe cần có

1. Trang chủ.
2. Danh sách sản phẩm — gồm trạng thái tìm kiếm/lọc.
3. Chi tiết sản phẩm.
4. Giỏ hàng.
5. Thanh toán COD.
6. Đặt hàng thành công.
7. Đăng nhập quản trị.
8. Quản lý sản phẩm — gồm form thêm/sửa.
9. Quản lý đơn hàng — gồm chi tiết/cập nhật trạng thái.

Bổ sung bản mobile cho **trang chủ** và **chi tiết sản phẩm**. Ba danh mục `Trẻ em`, `Người lớn`, `Hộp quà` là ba trạng thái lọc của trang danh sách, không cần thiết kế thành ba trang độc lập.

## 2. Rà soát hai sơ đồ hiện có

### Sơ đồ khối

Sơ đồ khối đã thể hiện đúng ba vai trò **Khách hàng – Hệ thống – Quản trị/Giao hàng**, đồng thời có các nhánh quan trọng: kiểm tra/khóa kho, hết hàng, COD, thanh toán online, giao thành công/thất bại, hủy đơn và hoàn kho/hoàn tiền.

Cách đưa vào phạm vi:

- Luồng chính của MVP là **COD**.
- Khóa/trừ kho phải đi cùng transaction tạo đơn; hủy đơn phải nhả/hoàn kho.
- Nhánh online, hết thời gian thanh toán, hoàn tiền và đối soát doanh thu đánh dấu **mở rộng**.
- Trạng thái thanh toán nên tách khỏi trạng thái xử lý đơn: `Unpaid/Paid/Refunded` không trộn với `Mới/Đã xác nhận/Đã giao/Hủy`.

### Sơ đồ trang hiện có

Đã có các trang khách hàng chính, nhưng cần sửa:

- Bổ sung **Thanh toán → Đặt hàng thành công**, **đăng nhập quản trị**, **quản lý sản phẩm**, **quản lý đơn hàng** và **chi tiết đơn**.
- Sửa thành luồng chính `Chi tiết sản phẩm → Giỏ hàng → Thanh toán → Đặt hàng thành công`; không nối trực tiếp chi tiết sản phẩm sang thanh toán nếu không làm chức năng “Mua ngay”.
- Không nối giỏ hàng sang theo dõi đơn hàng; trang thành công mới là điểm dẫn sang theo dõi.
- Đưa `Theo dõi đơn hàng`, `Khuyến mãi`, `Tin tức` về nhóm mở rộng.
- Bổ sung liên kết/guard từ các trang quản trị về trang đăng nhập khi chưa có session.

## 3. Kế hoạch hoàn thành 03/12–09/12

| Ngày | Việc cần làm | Kết quả kiểm tra được |
|---|---|---|
| 03/12 | Chốt phạm vi MVP; nhập dữ liệu sản phẩm; gom câu hỏi cho mentor | Sheet sản phẩm, danh sách câu hỏi, phạm vi đã thống nhất |
| 04/12 | Khảo sát 3 website; viết user story cho khách hàng và quản trị | Bảng so sánh, bản yêu cầu nháp |
| 05/12 | Chốt yêu cầu; sửa sơ đồ trang và sơ đồ luồng đặt hàng | Hai sơ đồ được review nội bộ; danh sách MVP/mở rộng |
| 05–07/12 | Wireframe 9 trang; mobile trang chủ và chi tiết; chọn màu/font | Link Figma hoặc bộ ảnh wireframe đủ trạng thái |
| 06–08/12 | Thiết kế CSDL, khóa chính/ngoại, kiểu dữ liệu và quan hệ | ERD; `order_details` có `unit_price` để lưu giá lúc đặt |
| 07–08/12 | Chọn công nghệ; tạo repo, `.gitignore`, README; dựng khung và kết nối CSDL | Clone theo README và chạy được trang đầu trên máy thành viên khác |
| 08/12 | Chia task giai đoạn 2; đưa lên GitHub Projects/Trello; làm slide review | Task có người phụ trách, thời hạn và tiêu chí hoàn thành |
| 09/12 | Đóng băng tài liệu, diễn tập demo, sửa các điểm còn thiếu | Checklist cuối tài liệu này được đánh dấu đầy đủ |

**Vai trò gợi ý:** một người giữ yêu cầu/tiến độ, một người UI/UX, một người CSDL/backend, một người frontend/repo/kiểm thử. Có thể kiêm nhiệm nhưng mỗi đầu việc phải có một người chịu trách nhiệm cuối cùng.

## 4. Sơ đồ luồng đặt hàng COD

Nguồn chỉnh sửa: [`so-do-luong-dat-hang.mmd`](./so-do-luong-dat-hang.mmd) và [`SoDoLuongDatHang.drawio`](./SoDoLuongDatHang.drawio). Xem nhanh: [PNG sơ đồ luồng](./SoDoLuongDatHang.png).

```mermaid
flowchart TD
    A([Bắt đầu]) --> B["Khách xem, tìm kiếm hoặc lọc sản phẩm"]
    B --> C["Xem chi tiết sản phẩm"]
    C --> D{"Còn hàng?"}
    D -- "Không" --> E["Hiển thị Hết hàng<br/>khóa nút Thêm vào giỏ"]
    E --> B
    D -- "Có" --> F["Thêm vào giỏ"]
    F --> G["Xem giỏ: đổi số lượng hoặc xóa sản phẩm"]
    G --> H{"Giỏ có sản phẩm?"}
    H -- "Không" --> I["Không cho thanh toán<br/>hiển thị giỏ trống"]
    I --> B
    H -- "Có" --> J["Nhập họ tên, SĐT, địa chỉ, ghi chú"]
    J --> K{"Dữ liệu hợp lệ?<br/>SĐT đủ 10 số"}
    K -- "Không" --> J
    K -- "Có, gửi đơn COD" --> L["Hệ thống kiểm tra lại giá và tồn kho"]
    L --> M{"Đủ hàng?"}
    M -- "Không" --> N["Báo sản phẩm hết hoặc không đủ số lượng"]
    N --> G
    M -- "Có" --> O["Tạo đơn và chi tiết đơn trong một transaction<br/>Lưu giá tại thời điểm đặt<br/>Trạng thái: Mới / Unpaid; trừ hoặc khóa kho"]
    O --> P["Xóa giỏ, hiển thị đặt hàng thành công và mã đơn"]
    P --> Q["Quản trị viên xem đơn mới"]
    Q --> R{"Xác nhận đơn?"}
    R -- "Hủy" --> S["Hủy đơn; nhả hoặc hoàn kho"]
    S --> Z([Kết thúc])
    R -- "Xác nhận" --> T["Chuẩn bị hàng, giao shipper<br/>Có thể tách trạng thái Đang giao"]
    T --> U{"Giao thành công?"}
    U -- "Không" --> V{"Giao lại?"}
    V -- "Có" --> T
    V -- "Không" --> S
    U -- "Có" --> W["Cập nhật Đã giao<br/>Thu COD, đối soát; Payment = Paid<br/>Ghi nhận doanh thu"]
    W --> X([Hoàn tất])
```

### Quy tắc bắt buộc khi hiện thực

1. Không cho tạo đơn khi giỏ trống; validate cả client và server.
2. Server phải kiểm tra lại giá, trạng thái kinh doanh và tồn kho, không tin dữ liệu giá từ trình duyệt.
3. Tạo `orders` và `order_details` trong cùng transaction; lưu `product_name` và `unit_price` tại thời điểm đặt để thay đổi giá sau này không làm sai đơn cũ.
4. Chỉ xóa giỏ sau khi tạo đơn thành công.
5. Hủy đơn phải ghi nhận lý do và hoàn/nhả số lượng đã giữ; không cho chuyển ngược từ `Đã giao` hoặc `Hủy`.
6. MVP dùng tối thiểu `Mới → Đã xác nhận → Đã giao`, với nhánh `Mới/Đã xác nhận → Hủy`. Chỉ thêm `Đang giao` nếu nhóm thực sự cần bám quy trình shipper.

## 5. Sơ đồ trang hoàn thiện

Nguồn chỉnh sửa: [`so-do-trang.mmd`](./so-do-trang.mmd) và [`SoDoTrangHoanThien.drawio`](./SoDoTrangHoanThien.drawio). Xem nhanh: [PNG sơ đồ trang](./SoDoTrangHoanThien.png).

```mermaid
flowchart TD
    Home["Trang chủ<br/>/"]

    subgraph Customer["Khu vực khách hàng"]
        Products["Danh sách sản phẩm<br/>/san-pham"]
        Kids["Sản phẩm cho trẻ<br/>/san-pham?danh_muc=tre-em"]
        Adults["Sản phẩm cho người lớn<br/>/san-pham?danh_muc=nguoi-lon"]
        Gifts["Hộp quà<br/>/san-pham?danh_muc=hop-qua"]
        Detail["Chi tiết sản phẩm<br/>/san-pham/:id"]
        Cart["Giỏ hàng<br/>/gio-hang"]
        Checkout["Thanh toán COD<br/>/thanh-toan"]
        Success["Đặt hàng thành công<br/>/dat-hang-thanh-cong/:maDon"]
        Tracking["Theo dõi đơn hàng<br/>/theo-doi-don-hang"]
        Promotion["Khuyến mãi<br/>/khuyen-mai"]
        News["Tin tức<br/>/tin-tuc"]
    end

    subgraph Admin["Khu vực quản trị"]
        Login["Đăng nhập quản trị<br/>/admin/dang-nhap"]
        AdminProducts["Quản lý sản phẩm<br/>/admin/san-pham"]
        ProductForm["Thêm / sửa / ẩn sản phẩm<br/>form hoặc trang con"]
        AdminOrders["Quản lý đơn hàng<br/>/admin/don-hang"]
        OrderDetail["Chi tiết và cập nhật trạng thái<br/>/admin/don-hang/:id"]
    end

    Home --> Products
    Home --> Cart
    Products --> Kids
    Products --> Adults
    Products --> Gifts
    Products --> Detail
    Kids --> Detail
    Adults --> Detail
    Gifts --> Detail
    Detail -->|Thêm vào giỏ| Cart
    Cart -->|Thanh toán| Checkout
    Checkout -->|Tạo đơn COD thành công| Success
    Success -.->|Mở rộng| Tracking
    Home -.->|Mở rộng| Promotion
    Home -.->|Mở rộng| News

    Login -->|Đăng nhập hợp lệ| AdminProducts
    Login --> AdminOrders
    AdminProducts --> ProductForm
    AdminOrders --> OrderDetail
    AdminProducts -.->|Chưa đăng nhập| Login
    AdminOrders -.->|Chưa đăng nhập| Login
```

**Quy ước:** xanh là trang MVP; cam là trang quản trị; xám/nét đứt là mở rộng.

## 6. Khung CSDL cần chốt trong giai đoạn 1

- `categories(id, name, slug, is_active)`.
- `products(id, category_id, name, slug, description, price, stock, image_url, is_active, created_at, updated_at)`.
- `orders(id, order_code, customer_name, phone, address, note, status, payment_method, payment_status, total_amount, created_at, updated_at)`.
- `order_details(id, order_id, product_id, product_name, unit_price, quantity, line_total)`.
- `admin_users(id, username, password_hash, display_name, is_active, created_at)`.

Quan hệ chính: một danh mục có nhiều sản phẩm; một đơn có nhiều dòng chi tiết; một sản phẩm có thể xuất hiện trong nhiều dòng chi tiết. Mật khẩu quản trị chỉ lưu hash, không lưu chữ thường và không commit `.env`.

## 7. Checklist trước review 09/12

- [ ] Tài liệu yêu cầu đã chia MVP/mở rộng và có điều kiện đúng/sai rõ ràng.
- [ ] Sơ đồ trang đã có đủ khu vực khách hàng, quản trị và các liên kết đúng.
- [ ] Sơ đồ luồng đã có nhánh giỏ trống, hết hàng, dữ liệu sai, hủy đơn và giao thất bại.
- [ ] Đủ 9 wireframe chính và 2 bản mobile; có trạng thái rỗng/lỗi/hết hàng.
- [ ] ERD có khóa, quan hệ và giá snapshot trong chi tiết đơn.
- [ ] Repo có `.gitignore`, README cài đặt/chạy, kết nối CSDL và chạy được trang đầu.
- [ ] Mentor đã được mời vào repo; một thành viên khác đã clone và chạy thử theo README.
- [ ] Task giai đoạn 2 đã có người phụ trách và thời hạn.
- [ ] Slide review 5–7 trang đã sẵn sàng; thống nhất không thêm tính năng trước review nếu chưa xong MVP.

## 8. Cách sử dụng các tệp sơ đồ

- Mở trực tiếp các khối Mermaid trong tài liệu này trên GitHub để xem nhanh.
- Mở tệp `.drawio` bằng diagrams.net/draw.io để chỉnh bố cục, màu sắc và xuất PNG/SVG.
- Tệp `.mmd` là nguồn Mermaid độc lập, thuận tiện khi cần cập nhật nội dung bằng văn bản.