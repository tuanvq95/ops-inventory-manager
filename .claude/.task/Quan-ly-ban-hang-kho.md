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

### 8.2. Ràng buộc bắt buộc

| Mục đích | Cách làm |
|---|---|
| Không xử lý trùng khi retry | Khóa chính `processed_operations.op_id` |
| Không trừ kho hai lần | Unique `(ref_type, ref_id, ref_line, stock_item_id, type)` trên `stock_movements`; `ref_line` không được null |
| Không đổi trạng thái chồng nhau | Unique `(order_id, version)` trên `order_status_history` |
| Tồn đúng với sổ kho | Ghi `stock_movements` và cập nhật `stock_balances` trong cùng `batch()` |
| Toàn vẹn dữ liệu | Foreign key; `CHECK` cho trạng thái, số tiền, số lượng |

Lưu ý khi code với D1:
- Không có transaction kiểu `BEGIN`/`COMMIT`; dùng [`batch()`](https://developers.cloudflare.com/d1/worker-api/d1-database/).
- `UPDATE` không khớp dòng nào vẫn được coi là thành công và không hủy batch. Phải chặn bằng ràng buộc unique hoặc `CHECK`.
- Tối đa 100 tham số mỗi câu lệnh.
- Cập nhật số dư bằng phép cộng trong SQL (`qty = qty + ?`), không đọc ra rồi ghi đè.

Dữ liệu nghiệp vụ dùng UUID. Danh mục ngừng dùng thì đặt `active = 0`, không xóa.

Schema quản lý bằng migration đánh số của D1, chỉ thêm tiến; không dùng `DROP TABLE` trên dữ liệu thật.

### 8.3. IndexedDB trên thiết bị

| Store | Nội dung |
|---|---|
| catalog | Sản phẩm, biến thể, tùy chọn, công thức (không có giá vốn) |
| stock_balances | Số dư lần đồng bộ cuối (không có giá vốn) |
| orders | Đơn đang mở và đơn gần đây (đề xuất 7 ngày) |
| outbox | Thao tác `PENDING` hoặc `REJECTED` |
| meta | Thiết bị, người dùng, cursor, catalog_version |

Gọi `navigator.storage.persist()` và hướng dẫn cài app lên màn hình chính để giảm nguy cơ trình duyệt tự xóa dữ liệu.

## 9. Tra cứu đơn và khách tự đặt

### 9.1. Tra cứu (`/track/:token`)
- Token ngẫu nhiên tối thiểu 128 bit, sinh trên thiết bị nên in được QR khi offline.
- Chỉ trả mã đơn, trạng thái, thời gian cập nhật, thông tin giao hàng cần thiết.
- Không trả giá vốn, chi phí, ghi chú nội bộ, dữ liệu khách khác.
- Có giới hạn tần suất.
- Đơn chưa đồng bộ thì hiển thị "Đơn đang được cập nhật".

### 9.2. Khách tự đặt (làm sau)
Đơn vào với nguồn `WEBSITE`, trạng thái `PENDING_CONFIRM`, giá do server tính. Cần mạng. Khi làm phải thiết kế thêm: giữ hàng, chống spam, thanh toán.

## 10. Bảo mật

- Mọi API trừ tra cứu và đăng nhập đều yêu cầu phiên hợp lệ và kiểm tra quyền ở server.
- Xác minh chữ ký, `aud`, hạn của Google ID token.
- Cookie `HttpOnly`, `Secure`, `SameSite=Lax`; kiểm tra `Origin` với request ghi.
- Secret lưu trong Workers Secrets, không đưa vào frontend hay git.
- Truy vấn dùng tham số, không nối chuỗi SQL.
- Audit log cho xác nhận, hủy, hoàn đơn, nhập/xuất/điều chỉnh kho, thanh toán, thay đổi quyền.
- Chỉ dùng HTTPS.
- Đặt CSP, không chèn HTML thô, để phòng XSS.
- Ảnh hóa đơn không công khai, chỉ tải qua API có kiểm tra quyền.
- Kiểm thử tự động quyền của khách, STAFF và ADMIN trên từng API.
- Môi trường dev và test không dùng dữ liệu khách hàng thật.

## 11. Sao lưu và khôi phục

- D1 khôi phục theo thời điểm trong 7 ngày (gói miễn phí).
- Export toàn bộ database hằng tuần theo lịch, có cảnh báo khi lỗi, lưu ngoài Cloudflare.
- File export chứa dữ liệu khách hàng: lưu nơi riêng tư, có mã hóa, không commit vào git.
- Tệp trên R2 không nằm trong bản export, phải sao lưu riêng.
- Thử khôi phục từ bản export trước khi phát hành.
- Thiết bị có nút xuất outbox ra file khi không đồng bộ được, và Admin nhập lại được file đó.
- Kiểm tra cấu trúc và phiên bản schema trước khi nhập file; nhập lại không tạo đơn trùng.
- Cảnh báo người dùng không xóa dữ liệu trình duyệt khi còn thao tác chờ gửi.

## 12. Tận dụng code hiện có

| Phần | Quyết định |
|---|---|
| React, layout, component, i18n | Giữ |
| Quét QR, xuất Excel | Giữ |
| Trang Sản phẩm, Kho, Đơn hàng | Giữ giao diện làm nền, đổi nguồn dữ liệu và trạng thái |
| `client/src/services` | Viết lại (đọc IndexedDB, gọi API mới) |
| Backend Go | Không dùng tiếp; tham khảo nghiệp vụ |
| Schema SQL Server | Thiết kế lại |

**Cảnh báo:** backend cũ có API `/users` không cần đăng nhập, JWT secret viết sẵn trong code và logout không vô hiệu hóa token. Nếu đang mở ra internet thì cần tắt.

## 13. Các màn hình

- Chung: `/login`
- Admin: `/admin/dashboard`, `orders`, `products`, `recipes`, `inventory`, `purchases`, `expenses`, `ads`, `reports`, `customers`, `staff`, `sync`, `settings`
- Staff: `/staff`, `/staff/orders`, `/staff/orders/:id`, `/staff/orders/scan`, `/staff/inventory` (nếu được cấp quyền)
- Khách: `/track/:token`

## 14. Kế hoạch triển khai

### Phase 0 – Khung
- [ ] Dự án Workers + D1, môi trường dev và production.
- [ ] PWA, Dexie, migration đầu tiên.
- [ ] Đăng nhập Google, phiên, đăng xuất, phân quyền, route guard.
- [ ] Quản lý tài khoản nhân viên, audit log.
- [ ] Liquid Glass Design System, routing và cấu trúc module.

### Phase 1 – Bán hàng offline (làm trước để giảm rủi ro)
- [ ] Sản phẩm và biến thể tối thiểu.
- [ ] Tạo, xác nhận, hoàn thành, hủy, hoàn trả đơn; thanh toán.
- [ ] Khách hàng và thông tin giao hàng, trạng thái vận chuyển.
- [ ] Sổ kho tối thiểu: trừ kho cho sản phẩm bán trực tiếp.
- [ ] Outbox, push, pull, mã đơn theo thiết bị.
- [ ] Màn hình trạng thái đồng bộ và thao tác lỗi.
- [ ] Kiểm thử hai thiết bị, mất mạng, gửi trùng, phiên hết hạn lúc offline.

### Phase 2 – Kho và mua hàng
- [ ] Hoàn thiện sổ kho; nhà cung cấp, phiếu nhập.
- [ ] Điều chỉnh, kiểm kê, cảnh báo.

### Phase 3 – Công thức và giá vốn
- [ ] Nguyên liệu, quy đổi đơn vị, phiên bản công thức.
- [ ] Bán thành phẩm, trừ kho theo công thức, giá vốn, hao hụt.

### Phase 4 – Tài chính và báo cáo
- [ ] Chi phí, quảng cáo, ROAS/CPA.
- [ ] Dashboard, báo cáo, xuất Excel.

### Phase 5 – Tra cứu và phát hành
- [ ] Trang tra cứu, QR, giới hạn tần suất.
- [ ] Export định kỳ, xuất/nhập outbox, thử khôi phục.
- [ ] Kiểm thử hồi quy: hủy/hoàn, phân quyền, offline, responsive.

### Giai đoạn sau
Khách tự đặt hàng, API vận chuyển, nhập kho offline.

## 15. Tiêu chí nghiệm thu

1. Mất mạng vẫn mở được app, kể cả sau khi tải lại trang, và bán được hàng.
2. Đơn tạo offline còn nguyên sau khi đóng/mở trình duyệt.
3. Có mạng lại thì đơn tự gửi lên và máy khác thấy được.
4. Gửi lại cùng `op_id` không tạo đơn trùng, không trừ kho hai lần.
5. Hai máy offline tạo đơn không trùng mã.
6. Thao tác bị từ chối hiển thị rõ lý do, không mất âm thầm.
7. Đơn offline làm thiếu tồn vẫn được ghi nhận và có cảnh báo.
8. Số dư tồn luôn bằng tổng sổ kho.
9. Hủy/hoàn tạo giao dịch tương ứng, không xóa lịch sử.
10. STAFF không gọi được API của ADMIN và không nhận được dữ liệu giá vốn.
11. Trang tra cứu không lộ dữ liệu nội bộ.
12. Khôi phục được database từ bản export.
13. Mỗi nhân viên đăng nhập bằng tài khoản riêng; email chưa được thêm thì không vào được.
14. Phiên hết hạn trong lúc offline vẫn bán được; đăng nhập lại thì outbox gửi đủ.

## 16. Câu hỏi cần làm rõ

| # | Câu hỏi | Đề xuất tạm |
|---|---|---|
| 1 | Có cần chuyển dữ liệu trong SQL Server cũ sang không? | Chỉ chuyển sản phẩm và tồn đầu kỳ |
| 2 | Có cần nhập hàng hoặc kiểm kê khi offline không? | Chưa |
| 3 | Có còn cần hiển thị USD và tỷ giá tự động như code cũ không? | Bỏ, chỉ dùng VND |
| 4 | Nhiều nhân viên có dùng chung một máy không? Đổi người lúc offline cần cách xác nhận riêng (PIN) | Mỗi máy một người |
| 5 | Khách làm mất link tra cứu thì sao? | Liên hệ shop để gửi lại |
| 6 | Trung bình và cao điểm bao nhiêu đơn/ngày? | Cần số thật để tính dung lượng |
| 7 | Khi mất mạng có cần in phiếu không, bằng máy in nào? | Cần khảo sát thiết bị |
| 8 | Bật R2 có cần khai báo phương thức thanh toán không? | Kiểm tra khi tạo tài khoản |

## 17. Phụ lục: phương án dự phòng Supabase

Kiến trúc chính là Cloudflare Workers + D1. Chỉ chuyển sang Supabase (PostgreSQL) khi đội hoặc khách yêu cầu PostgreSQL, hoặc muốn dùng đăng nhập có sẵn, **và chấp nhận các hạn chế dưới đây**. Cần quyết định trước Phase 0. Không dùng song song hai database.

### 17.1. Phần thay đổi

| Thành phần | Phương án chính | Phương án dự phòng |
|---|---|---|
| Database | D1 | Supabase PostgreSQL |
| Server | API Workers (TypeScript) | Hàm PL/pgSQL gọi qua RPC |
| Đăng nhập | Google, tự quản lý phiên | Supabase Auth (Google hoặc email/mật khẩu) |
| Tệp | R2 | Supabase Storage |
| Hosting giao diện | Workers | Workers (static assets + Cron Trigger) |

Nghiệp vụ, phạm vi offline, outbox, mã đơn và giao diện giữ nguyên.

### 17.2. Hạn chế

| Hạng mục | Gói miễn phí |
|---|---|
| Tạm dừng | [Bị tạm dừng khi ít hoạt động trong 7 ngày](https://supabase.com/docs/guides/platform/free-project-pausing), phải bật lại thủ công; cần cron gọi database hằng ngày |
| Backup | [Không tự động](https://supabase.com/docs/guides/platform/backups); phải dump hằng ngày, có thể mất tối đa khoảng 1 ngày dữ liệu |
| Dung lượng | 500 MB, tính chung các project trong organization |
| Gói trả phí | [Từ 25 USD/tháng](https://supabase.com/pricing) |

### 17.3. Yêu cầu thiết kế nếu chuyển

- Bảng đặt trong schema không mở qua Data API, bật RLS cho mọi bảng, mặc định từ chối.
- Thu hồi quyền `EXECUTE` mặc định; khách (`anon`) chỉ được gọi hàm tra cứu đơn.
- Hàm `SECURITY DEFINER` đặt `search_path = ''` và kiểm tra quyền ngay đầu hàm.
- Secret key / `service_role` không đưa vào frontend.
- Chống xử lý trùng bằng `ON CONFLICT DO NOTHING` trên `op_id`; khóa dòng đơn khi đổi trạng thái.
- Con trỏ đồng bộ cấp từ dòng bộ đếm trong transaction, không dùng sequence vì có thể bỏ sót dữ liệu.
- supabase-js lưu phiên trong `localStorage`, không phải cookie `HttpOnly`.
