# ĐẶC TẢ HỆ THỐNG QUẢN LÝ BÁN HÀNG & KHO – MỘC NHIÊN

- Phiên bản: 2.0
- Ngày cập nhật: 24/12/2026
- Trạng thái: Đã chốt kiến trúc, chưa triển khai code

## 0. Tóm tắt

**Kết luận:** xây mới trên nền giao diện React đã có. Dữ liệu gốc nằm trên Cloudflare D1. Thiết bị vẫn bán được khi mất mạng và tự đồng bộ khi có mạng lại.

| Nội dung | Quyết định |
|---|---|
| Dữ liệu gốc | Cloudflare D1 |
| Backend và hosting | Cloudflare Workers |
| Đồng bộ | Tự động khi có mạng, có nút bấm tay |
| Offline | Bán hàng |
| Đăng nhập | Google, chỉ email được Admin thêm |
| Tra cứu đơn | Link/QR chứa mã ngẫu nhiên |
| Khách tự đặt hàng | Chừa sẵn thiết kế, làm sau |

**Rủi ro cần theo dõi**
- Dung lượng database của gói miễn phí là 500 MB (mục 2.3).
- Đơn bán offline có thể làm tồn kho âm, cần kiểm kê để xử lý (mục 7.4).
- Đơn chưa đồng bộ chỉ nằm trên máy đã tạo; mất máy hoặc xóa dữ liệu trình duyệt là mất đơn.

## 1. Mục tiêu và ràng buộc

Website quản lý bán hàng và kho cho mô hình kinh doanh đồ uống, bán cả online và offline.

Phạm vi quản lý:
- Đơn hàng, khách hàng, nguồn doanh thu.
- Menu, sản phẩm bán trực tiếp, nguyên liệu, công thức pha chế.
- Tồn kho, nhập, xuất, điều chỉnh, kiểm kê.
- Chi phí, quảng cáo, doanh thu, giá vốn, báo cáo.
- Tra cứu trạng thái đơn cho khách.
- Tài khoản riêng cho từng nhân viên.

Ràng buộc đã xác nhận:

| Ràng buộc | Nội dung |
|---|---|
| Vận hành | Đơn giản, tiện nhất có thể; không tự quản lý máy chủ |
| Chi phí | Thấp; không dùng SQL Server |
| Người dùng đồng thời | 1–3 người |
| Mất mạng | Vẫn bán được, đồng bộ sau |
| Nguồn đơn | Nhân viên lên đơn; khách tự đặt là tính năng mở rộng |
| Code cũ | Tận dụng khi hợp lý, được phép làm lại |

## 2. Kiến trúc

### 2.1. Sơ đồ

```
Thiết bị (PWA)
  React + IndexedDB
    ├─ Bản đệm: menu, công thức, tồn kho, đơn gần đây
    └─ Outbox: thao tác chờ gửi
          │  HTTPS, tự đồng bộ khi có mạng
          ▼
Cloudflare Workers (một domain: giao diện + API)
    ├─ D1: dữ liệu gốc
    └─ R2: ảnh sản phẩm, hóa đơn
```

### 2.2. Công nghệ

| Thành phần | Công nghệ |
|---|---|
| Frontend | React + TypeScript + Vite (đã có) |
| PWA | vite-plugin-pwa (Service Worker) |
| Lưu trữ trên thiết bị | IndexedDB qua Dexie.js |
| API | Cloudflare Workers + Hono (TypeScript) |
| Kiểm tra dữ liệu vào | Zod, dùng chung schema giữa client và server |
| Database | Cloudflare D1 (SQLite) |
| Tệp | Cloudflare R2 |
| Đăng nhập | Google Sign-In |
| UI | Liquid Glass Design System |
| Biểu đồ, icon | Recharts, Lucide (đã có) |
| Kiểm thử | Vitest, Playwright |

Animation dùng CSS; chỉ thêm Framer Motion khi CSS không đáp ứng được.

### 2.3. Chi phí và giới hạn gói miễn phí

Số liệu tra ngày 24/12/2026, cần kiểm tra lại trước khi phát hành.

| Hạng mục | Giới hạn miễn phí |
|---|---|
| Request Workers | 100.000/ngày |
| CPU mỗi request | 10 ms |
| D1 dòng đọc / ghi | 5 triệu / 100.000 mỗi ngày |
| D1 dung lượng | 500 MB mỗi database (tổng 5 GB mỗi tài khoản) |
| D1 khôi phục theo thời điểm | 7 ngày |
| R2 dung lượng | 10 GB |

Nguồn: [Workers limits](https://developers.cloudflare.com/workers/platform/limits/), [D1 limits](https://developers.cloudflare.com/d1/platform/limits/), [D1 pricing](https://developers.cloudflare.com/d1/platform/pricing/), [R2 pricing](https://developers.cloudflare.com/r2/pricing/).

- Khi vượt hạn mức ngày, D1 trả lỗi đến khi reset lúc 00:00 UTC (07:00 giờ Việt Nam). Đơn nằm trong outbox và được gửi lại sau.
- **Ước tính dung lượng (giả định khoảng 5 KB mỗi đơn, gồm cả sổ kho và log; chưa đo):** 50 đơn/ngày tốn khoảng 90 MB/năm; 200 đơn/ngày tốn khoảng 365 MB/năm.
- Theo dõi dung lượng hằng tháng. Đạt 70% thì dọn log đồng bộ cũ hoặc nâng lên gói Workers Paid (khoảng 5 USD/tháng, 10 GB mỗi database).
- Tên miền riêng là tùy chọn, có phí theo năm.

### 2.4. Nguyên tắc

1. D1 là nguồn dữ liệu gốc. IndexedDB chỉ là bản đệm và hàng đợi.
2. Server kiểm tra quyền và dữ liệu ở mọi API.
3. Thiết bị gửi **thao tác** (bán, hủy, thu tiền), không gửi số tồn hay bản ghi đã sửa để ghi đè.
4. Sổ kho và lịch sử thanh toán chỉ được thêm, không sửa, không xóa.
5. Tiền lưu bằng số nguyên VND; số lượng lưu bằng số nguyên theo đơn vị cơ sở (g, ml, cái).

## 3. Phạm vi offline

| Chức năng | Offline |
|---|---|
| Tạo, sửa đơn nháp | Được |
| Xác nhận, hoàn thành, hủy đơn | Được |
| Ghi nhận thanh toán, in phiếu có QR tra cứu | Được |
| Xem menu, giá, công thức, tồn kho ước tính | Được (dữ liệu lần đồng bộ cuối) |
| Sửa sản phẩm, giá, công thức | Cần mạng |
| Nhập hàng, điều chỉnh kho, kiểm kê | Cần mạng |
| Chi phí, quảng cáo, báo cáo, tài khoản | Cần mạng |

Giới hạn offline vào bán hàng giúp tránh xung đột dữ liệu danh mục, giá và phiếu nhập.

Điều kiện: thiết bị đã mở app, đăng nhập và đồng bộ ít nhất một lần khi có mạng.

## 4. Người dùng và phân quyền

| Vai trò | Đăng nhập | Quyền chính |
|---|---|---|
| ADMIN | Google | Toàn quyền, quản lý tài khoản và cấu hình, xử lý thao tác lỗi |
| STAFF | Google | Bán hàng và các quyền được cấp thêm (ví dụ: kho) |
| CUSTOMER | Không cần | Tra cứu đơn |

- Admin thêm email Google của nhân viên. Email chưa được thêm thì không vào được. Không tự đăng ký.
- Phiên đăng nhập lưu trên server, gửi bằng cookie `HttpOnly`, hạn 30 ngày (đề xuất).
- Admin khóa tài khoản hoặc thu hồi phiên được. Máy đang offline chỉ bị chặn khi kết nối lại.
- Khi phiên hết hạn, outbox vẫn được giữ và gửi sau khi đăng nhập lại.
- Đơn do tài khoản đã bị khóa tạo offline vẫn được ghi nhận: người còn quyền đăng nhập trên máy đó gửi lên, server gắn cờ chờ Admin duyệt.
- Mọi thao tác nghiệp vụ ghi nhận người thực hiện.
- Đăng xuất khi outbox còn thao tác phải cảnh báo và không xóa dữ liệu chờ gửi.
- Thiết bị của STAFF không tải giá vốn, chi phí và báo cáo lợi nhuận.

## 5. Giao diện

Liquid Glass Design System, có Light/Dark mode, hỗ trợ desktop, tablet, mobile. Giữ đa ngôn ngữ (vi, en) đã có.

- Nền gradient nhẹ, có chiều sâu; panel kính mờ (backdrop blur), viền sáng tinh tế.
- Bo góc mềm, shadow nhẹ, animation vừa phải.

- Bảng đơn, bảng kho và báo cáo phải có độ tương phản cao, số liệu dễ quét.
- Form bán hàng ưu tiên thao tác nhanh, không dùng animation gây chậm.
- Luôn hiển thị: trạng thái mạng, số thao tác chờ gửi, số thao tác lỗi, lần đồng bộ gần nhất.

## 6. Phân hệ chức năng

### 6.1. Dashboard
Doanh thu ngày/tuần/tháng, đơn theo trạng thái, sản phẩm bán chạy, cảnh báo tồn thấp và tồn âm, chi phí và hiệu quả quảng cáo.

### 6.2. Sản phẩm và menu
Danh mục; sản phẩm bán trực tiếp và pha chế; biến thể (size) và tùy chọn (topping); giá bán; đang bán/ngừng bán; ảnh và mô tả.

### 6.3. Nguyên liệu và công thức
- Nguyên liệu, đơn vị cơ sở, **quy đổi đơn vị mua** (ví dụ 1 kg = 1.000 g), định mức tồn tối thiểu.
- **Bán thành phẩm** (trà ủ, trân châu): có công thức riêng; ghi phiếu chế biến để trừ nguyên liệu và nhập bán thành phẩm.
- Công thức theo biến thể và tùy chọn. Mỗi lần sửa tạo **phiên bản mới**; phiên bản cũ không đổi.

### 6.4. Kho
- Hai nhóm: sản phẩm bán trực tiếp và nguyên liệu/bán thành phẩm.
- Nhập mua, xuất theo đơn, chế biến, điều chỉnh có lý do, hao hụt/hết hạn, kiểm kê, lịch sử, cảnh báo.

### 6.5. Đơn hàng

Nguồn: Facebook, TikTok, mua trực tiếp, website, khác.

| Trạng thái | Ý nghĩa | Chuyển sang |
|---|---|---|
| DRAFT | Nháp | CONFIRMED, CANCELLED |
| PENDING_CONFIRM | Khách tự đặt, chờ shop nhận (làm sau) | CONFIRMED, CANCELLED |
| CONFIRMED | Đã xác nhận, đã trừ kho | PACKING, SHIPPING, COMPLETED, CANCELLED |
| PACKING | Đang pha chế/đóng gói | SHIPPING, COMPLETED, CANCELLED |
| SHIPPING | Đang giao | COMPLETED, CANCELLED, RETURNED |
| COMPLETED | Hoàn thành | RETURNED |
| CANCELLED | Đã hủy | — |
| RETURNED | Đã hoàn/đổi trả | — |

Quy tắc:
- Đơn nháp không trừ kho. Xác nhận đơn thì trừ kho đúng một lần.
- Bán tại quầy có thao tác nhanh: xác nhận, thu tiền, hoàn thành trong một bước.
- Đơn giữ snapshot tên, giá và phiên bản công thức tại thời điểm xác nhận.
- Doanh thu chỉ tính khi COMPLETED. Giá vốn của đơn tính cùng kỳ với doanh thu.
- Hủy/hoàn: người thao tác chọn **nhập lại kho** (chưa pha, hàng còn bán được) hoặc **tính hao hụt** (đã pha, hư hỏng). Không xóa giao dịch cũ.
- Lưu lịch sử trạng thái và người thao tác.
- Đơn chưa đồng bộ được đánh dấu rõ trên danh sách, vì khách chưa tra cứu được.

### 6.6. Thanh toán
Tiền mặt, chuyển khoản, COD. Cho phép trả một phần. Hoàn tiền là một giao dịch riêng.

### 6.7. Mua hàng
Nhà cung cấp, phiếu nhập, chi tiết số lượng và đơn giá. Xác nhận phiếu thì cập nhật tồn và giá vốn. Phiếu đã xác nhận không sửa; sai thì tạo phiếu điều chỉnh.

**Giá vốn:** bình quân gia quyền.
- Tồn > 0: giá mới = (tồn × giá cũ + số nhập × giá nhập) / (tồn + số nhập).
- Tồn ≤ 0: giá mới = giá nhập.
- Đơn offline lấy giá vốn tại thời điểm server ghi nhận, có thể lệch so với lúc bán.

### 6.8. Chi phí và quảng cáo
- Nhóm: hàng hóa/nguyên liệu, quảng cáo, vận hành, phát sinh.
- Chiến dịch: nền tảng, tên, chi phí, thời gian. Đơn có thể gắn chiến dịch.
- ROAS = doanh thu quy thuộc / chi phí quảng cáo. CPA = chi phí quảng cáo / số đơn quy thuộc.
- Không mặc định đơn từ Facebook/TikTok là do quảng cáo.

### 6.9. Báo cáo
Doanh thu theo kỳ và nguồn; số đơn và giá trị trung bình; giá vốn; chi phí; lợi nhuận ước tính; nhập/xuất/tồn; hao hụt; sản phẩm bán chạy; nguyên liệu tiêu hao. Xuất Excel.

Không tính trùng tiền mua nguyên liệu với giá vốn đã tiêu thụ. Kỳ báo cáo theo giờ Việt Nam và thời điểm phát sinh trên thiết bị.

### 6.10. Giao hàng
Người nhận, địa chỉ, đơn vị vận chuyển, mã vận đơn, trạng thái, phí. Tích hợp API vận chuyển để giai đoạn sau.

## 7. Đồng bộ

### 7.1. Khi nào đồng bộ
Khi mở app, sau mỗi thao tác nếu có mạng, khi có mạng trở lại, định kỳ 60 giây khi app đang mở, và khi bấm **Đồng bộ ngay**. Không dựa vào Background Sync vì iOS không hỗ trợ. Mỗi trình duyệt chỉ một tab gửi tại một thời điểm (Web Locks API).

### 7.2. Gửi thao tác (push)

Mỗi thao tác trong outbox gồm: `op_id` (UUID), `seq` (thứ tự trên máy), `type`, `occurred_at`, `user_id`, `payload`.

- `POST /api/sync/push`, tối đa 20 thao tác mỗi lần.
- Server xử lý lần lượt theo `seq`. Mỗi thao tác là một `db.batch()`, thành công hoặc hủy toàn bộ.
- Câu lệnh đầu tiên ghi `op_id` vào `processed_operations`. Gửi lại cùng `op_id` thì trả kết quả cũ, không ghi lần hai.
- Lỗi mạng hoặc server: giữ trạng thái `PENDING`, thử lại với thời gian chờ tăng dần.
- Lỗi nghiệp vụ: chuyển `REJECTED` kèm lý do, hiển thị cho người dùng xử lý. Thao tác phụ thuộc (cùng đơn) cũng dừng.
- `user_id` do thiết bị khai; server lưu thêm người gửi thực tế theo phiên đăng nhập.

### 7.3. Nhận dữ liệu (pull)
- `GET /api/sync/pull?cursor=...&catalog_version=...`
- Danh mục (sản phẩm, giá, công thức): tải lại toàn bộ khi `catalog_version` thay đổi.
- Đơn: chỉ tải đơn thay đổi sau `cursor` (số thứ tự do server cấp, không dùng giờ thiết bị).
- Tồn kho: tải số dư hiện tại. Tồn hiển thị = số dư server trừ tiêu hao của đơn chờ gửi, ghi rõ là ước tính.

### 7.4. Xung đột

| Tình huống | Xử lý |
|---|---|
| Hai máy cùng đổi trạng thái một đơn | Server kiểm tra `version`; thao tác đến sau được xét lại, không hợp lệ thì `REJECTED` |
| Hai máy offline cùng bán món cuối | Ghi nhận cả hai, cho tồn âm, cảnh báo kiểm kê |
| Giá đã đổi trong lúc máy offline | Giữ giá lúc bán, gắn cờ lệch giá |
| Sản phẩm đã ngừng bán | Vẫn ghi nhận đơn đã bán, gắn cờ |
| Giờ thiết bị sai quá 5 phút về tương lai | Gắn cờ để Admin kiểm tra |

Đơn đã giao cho khách ngoài thực tế thì server không từ chối vì thiếu tồn. Đơn khách tự đặt online (làm sau) thì chặn khi hết hàng.

### 7.5. Mã đơn
Dạng `A-241224-007`: tiền tố thiết bị, ngày, số thứ tự trong ngày. Server cấp tiền tố khi đăng ký thiết bị. Xóa dữ liệu trình duyệt thì đăng ký lại và nhận tiền tố mới, tránh trùng mã.

## 8. Thiết kế dữ liệu

### 8.1. Bảng trên D1

| Bảng | Cột chính |
|---|---|
| users | id, email (unique), name, role, permissions, active |
| sessions | token_hash, user_id, device_id, expires_at, revoked_at |
| devices | id, code (unique), name, last_sync_at |
| categories | id, name, sort_order, active |
| products | id, category_id, name, description, image_key, active |
| product_variants | id, product_id, name, price, stock_item_id (nếu bán trực tiếp), active |
| product_options | id, product_id, name, extra_price, active |
| stock_items | id, type (PRODUCT/INGREDIENT/SEMI), name, base_unit, min_qty, active |
| unit_conversions | stock_item_id, unit_name, factor |
| recipes | id, owner_type (VARIANT/OPTION/STOCK_ITEM), owner_id |
| recipe_versions | id, recipe_id, version_no, yield_qty, created_at |
| recipe_lines | recipe_version_id, stock_item_id, qty |
| stock_movements | id, stock_item_id, qty_delta, type, unit_cost_milli, ref_type, ref_id, ref_line, reason, created_by, occurred_at, received_at |
| stock_balances | stock_item_id, qty, avg_cost_milli |
| customers | id, name, phone, address, note |
| orders | id, code (unique), source, status, version, customer_id, người nhận, địa chỉ, subtotal, discount, shipping_fee, total, ad_campaign_id, tracking_token (unique), device_id, created_by, synced_by, occurred_at, completed_at, flags, change_seq |
| order_items | id, order_id, variant_id, name_snapshot, unit_price, qty, recipe_version_id, cogs |
| order_item_options | order_item_id, option_id, name_snapshot, extra_price, recipe_version_id |
| order_status_history | order_id, version, from_status, to_status, user_id, occurred_at |
| payments | id, order_id, type (PAYMENT/REFUND), method, amount, user_id, occurred_at |
| shipments | id, order_id, carrier, tracking_no, status, fee |
| suppliers | id, name, phone, note |
| purchase_receipts | id, code, supplier_id, status, total, note, confirmed_at |
| purchase_lines | receipt_id, stock_item_id, qty, unit_name, unit_price |
| stock_documents | id, type (ADJUST/COUNT/PRODUCTION/WASTE), note, created_by, confirmed_at |
| stock_document_lines | document_id, stock_item_id, qty |
| expenses | id, group, amount, date, note, attachment_key, ad_campaign_id |
| ad_campaigns | id, platform, name, budget, start_date, end_date |
| processed_operations | op_id (khóa chính), device_id, type, status, error, received_at |
| audit_logs | id, user_id, action, ref_type, ref_id, detail, created_at |
| settings | key, value |
| counters | name, value (cấp change_seq, catalog_version) |

`unit_cost_milli` và `avg_cost_milli` là đồng × 1.000 trên một đơn vị cơ sở, để tính giá vốn bằng số nguyên.
