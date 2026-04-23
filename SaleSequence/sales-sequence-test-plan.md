# Sales Sequence — Kế hoạch test toàn diện

## Changelog

| Ngày | Người chỉnh sửa | Nội dung |
|---|---|---|
| 23/04/2026 | Phan Hoài Nam | Tạo tài liệu |

---

> **Phạm vi:** toàn bộ tính năng Sales Sequence trên FE — từ cấu hình sequence, gán sequence cho chủ thể (Deal / Tiềm năng / Khách hàng), cho tới theo dõi tiến trình và xử lý tự động của BE (queue + cron + snapshot).
> **Môi trường:** dev/staging đã bật BullMQ queue + exit-scan cron.

---

## 0. Tổng quan tính năng

Sales Sequence là chuỗi công việc (tasks) tự động gán cho khách hàng / tiềm năng / deal theo điều kiện.

**Có 2 loại sequence:**

| Loại | Mô tả |
|---|---|
| **Sequence cơ bản** | Zenify thực hiện **tất cả các bước** cùng một lúc vào `run_time` (vd 09:00 mỗi ngày). Các bước độc lập, không rẽ nhánh. |
| **Outbound Sequence** | Các bước chạy **tuần tự**. Từ bước 2 có thể rẽ nhánh theo kết quả bước trước (`if_completed`, `if_not_completed`, `if_result=...`). |

**Vòng đời enrollment (chủ thể tham gia sequence):**

1. Chủ thể được thêm vào sequence → trạng thái `running`.
2. Zenify tự tạo task cho các bước theo thứ tự (mỗi bước có delay riêng).
3. Khi chạy hết bước cuối → `completed`.
4. Nếu user chủ động kick → `exited_manual`.
5. Nếu chủ thể không còn thoả entry criteria → `exited_no_match` (cron tự kiểm tra).

**Các module FE liên quan:**

- `Cấu hình → Bán hàng → Sales sequence` (admin — CRUD sequence).
- Trang chi tiết Deal — icon **Workflow** 🔀 cạnh nút gọi / Zalo.
- Trang chi tiết Tiềm năng / Khách hàng — menu 3-chấm → **"Xem sales sequence áp dụng"**.

---

## 1. Chuẩn bị trước khi test

Hãy có sẵn những thứ này trước khi bắt đầu:

- [ ] **Tài khoản admin** đã đăng nhập vào tenant test.
- [ ] Ít nhất **1 pipeline** + **1 deal** có `pipeline_id` và `customer_id`.
- [ ] Ít nhất **1 tiềm năng (lead)** và **1 khách hàng (contact)**.
- [ ] Ít nhất **2 user** trong hệ thống (để test assignee + shared).
- [ ] Ở menu **Cấu hình → Quy tắc đối tượng → Công việc**: nắm rõ trường nào đang bật "Bắt buộc" (sẽ ảnh hưởng validate ở step form).
- [ ] BE đang chạy với:
  - Queue worker bật (để test tự động tạo task bước kế theo delay).
  - `SALE_SEQUENCE_EXIT_SCAN_INTERVAL_MIN=5` (hoặc nhỏ hơn 30 phút — để test tự động huỷ nhanh).

**Mẹo:** dùng tên sequence có prefix `QA_` để dễ xoá dọn dẹp sau test.

---

## 2. Cách báo cáo bug

Khi phát hiện lỗi, chụp ảnh + ghi lại:

1. **Step đang làm** (ví dụ: "Case B.3.4 — Tạo step 2 outbound với branching if_result").
2. **Kỳ vọng** (viết lại từ case).
3. **Thực tế** xảy ra (kèm ảnh).
4. **Môi trường** (url / tenant / browser / giờ).

---

## A. Quản lý sequence (Settings)

**Vào trang:** `Cấu hình → Bán hàng → Sales sequence` (URL: `/settings/sales-sequence`).

### A.1. Danh sách sequence

| # | Thao tác | Kỳ vọng |
|---|---|---|
| A.1.1 | Mở trang lần đầu | Tiêu đề "Sales sequence", bảng load danh sách, phân trang 10/trang. |
| A.1.2 | Nhập từ khoá vào ô "Tìm kiếm theo tên" | Gõ chậm — debounce 500ms — rồi tự gọi API, reset về trang 1, kết quả khớp tên. |
| A.1.3 | Xoá từ khoá | Trở lại toàn bộ danh sách. |
| A.1.4 | Click vào một dòng | Điều hướng sang màn chỉnh sửa sequence đó. |
| A.1.5 | Click icon ✏️ (cột Hành động) | Cũng điều hướng sang màn chỉnh sửa. |
| A.1.6 | Click icon 🗑️ | Hiện popup xác nhận "Bạn có chắc chắn muốn xoá?". |
| A.1.7 | Xác nhận xoá sequence **không có enrollment** | Toast xanh "Đã xoá thành công", sequence biến mất khỏi danh sách. |
| A.1.8 | Xác nhận xoá sequence **đang có enrollment chạy** | Toast đỏ "Đang có N chủ thể chạy sequence…". Sequence KHÔNG bị xoá. |
| A.1.9 | Đổi Trạng thái từ "Hoạt động" → "Ngừng hoạt động" bằng dropdown pill | Pill đổi màu xanh → xám, toast xác nhận. Reload trang → giá trị giữ nguyên. |
| A.1.10 | Phân trang: click Next / Prev | Giữ từ khoá tìm kiếm, lấy trang mới. |
| A.1.11 | Cột "Người tạo" | Hiển thị đúng tên user (không hiện ID hay rỗng). |
| A.1.12 | Các cột thời gian | Format `DD/MM/YYYY HH:mm`, ô null hiển thị `-`. |

### A.2. Tạo sequence mới

Click nút **"Thêm sequence"** (góc phải trên).

#### A.2.1. Header + button

- Breadcrumb: `Danh sách Sales Sequence > Sequence mới` (phần name tự đổi khi user gõ tên).
- Bên phải: nút **Huỷ** + **Thêm mới**.
- Header + button nằm NGOÀI Card (không bị cuốn khi scroll body).

#### A.2.2. Panel Meta (cột trái)

| # | Trường | Case | Kỳ vọng |
|---|---|---|---|
| A.2.2.1 | Tên sequence * | Để trống → Thêm mới | Toast đỏ "Vui lòng kiểm tra lại các trường bắt buộc", field báo đỏ. |
| A.2.2.2 | Tên sequence | Gõ 51 ký tự | Bị chặn ở 50 (maxLength). |
| A.2.2.3 | Tên sequence | Gõ trùng tên sequence đã có | BE trả 400, toast đỏ với mô tả lỗi BE. |
| A.2.2.4 | Trạng thái * | Mặc định "Đang hoạt động" | Có 2 option: "Đang hoạt động" / "Ngừng hoạt động". |
| A.2.2.5 | Áp dụng đối với * | Click dropdown | Có 3 option: Deal, Tiềm năng, Khách hàng. |
| A.2.2.6 | Áp dụng đối với | Đổi từ Deal → Khách hàng | **Entry criteria bị xoá sạch** về mảng rỗng (vì các field khác nhau giữa các loại chủ thể). |
| A.2.2.7 | Loại sequence * | Mặc định | "Sequence cơ bản" được chọn sẵn (radio xanh). |
| A.2.2.8 | Loại sequence | Tick "Outbound Sequence" | Radio chuyển sang outbound, input run_time bên cơ bản bị disable, bên outbound enable. |
| A.2.2.9 | `run_time` | Để trống hoặc sai format | BE 400. |
| A.2.2.10 | Điều kiện sequence | Click "Thêm điều kiện" | Thêm 1 row mới (Thuộc tính / Điều kiện / Giá trị). |
| A.2.2.11 | Điều kiện sequence | Chọn field, operator, value | Value render đúng theo control type (Select/Text/Date/AsyncSelect). |
| A.2.2.12 | Điều kiện sequence | Thêm ≥ 2 điều kiện | Hiện dropdown "Tất cả / Bất kỳ" cho both relation (between & inner). |
| A.2.2.13 | Điều kiện sequence | Click X để xoá row | Row biến mất. Nếu còn 1 row, dropdown relation ẩn đi. |
| A.2.2.14 | Exit rules | 2 checkbox đầu | Luôn được tick sẵn, không click được (disabled). |
| A.2.2.15 | Exit rules | Tick "Không cho hệ thống tự động thêm lại…" | Payload gửi `prevent_reentry=true`. |

#### A.2.3. Panel Steps (cột phải)

| # | Thao tác | Kỳ vọng |
|---|---|---|
| A.2.3.1 | List rỗng → nhấn Thêm mới | Toast đỏ "Vui lòng thêm ít nhất 1 bước trước khi lưu". |
| A.2.3.2 | Click "Thêm công việc" | Mở modal **"Tạo mới công việc trong sequence"**. |
| A.2.3.3 | Tạo xong 1 bước | Row "Bước 1" + "Thêm [tên task]" (tên task màu primary). Có icon 🗑️ bên phải. |
| A.2.3.4 | Bước không có delay | Không hiển thị icon ⏱️ bên cạnh. |
| A.2.3.5 | Bước có delay 2 ngày | Hiển thị "⏱️ Thêm độ trễ: 2 ngày". |
| A.2.3.6 | Click vào card Bước đã tạo | Mở modal chỉnh sửa với data hiện tại. |
| A.2.3.7 | Xoá bước giữa (vd bước 2 trong 3 bước) | Bước 3 tự renumber thành bước 2. |

#### A.2.4. Modal "Tạo mới / Chỉnh sửa công việc trong sequence"

Thứ tự các field từ trên xuống:

1. **(Outbound, từ bước 2 trở đi)** Section "Điều kiện" — xem mục B.1.
2. **Thêm độ trễ trước khi tạo công việc này** — section, trong đó có checkbox "Thêm độ trễ" + value + unit (inline 1 hàng).
3. **Tên công việc \*** — input text, max 50.
4. **Mô tả** — textarea, max 255. Có dấu `*` đỏ khi Quy tắc đối tượng bật required.
5. **Người phụ trách \*** + **Chọn chuyên viên** (khi chọn "Chọn người dùng").
6. **Chia sẻ công việc** + **Người được chia sẻ** (khi "Chọn người dùng").
7. **Loại công việc \*** + **Độ ưu tiên \***.
8. **Hạn kết thúc \*** + **Chọn thời gian kết thúc** (specific) / **Đơn vị thời gian** (after_duration) + input value.
9. **Nhắc công việc hết hạn trước** — value + unit. Có `*` khi Quy tắc đối tượng bật required.
10. **Kết quả** — dropdown outcome (Khách quan tâm, Không phản hồi, …).
11. **Thuộc tính mở rộng** (bên phải modal) — dynamic fields tenant cấu hình.

##### A.2.4.1. Section "Thêm độ trễ"

| # | Case | Kỳ vọng |
|---|---|---|
| A.2.4.1.1 | Không tick checkbox | Input value + unit **disabled**. |
| A.2.4.1.2 | Tick checkbox | Inputs enable. Default: 1 + "Phút". |
| A.2.4.1.3 | Đổi unit | Option: Phút / Giờ / Ngày. |
| A.2.4.1.4 | Nhập giá trị < 0 | BE validate báo lỗi. |
| A.2.4.1.5 | Bỏ tick sau khi nhập | Input disable nhưng giữ giá trị cũ. Lưu payload KHÔNG có `delay`. |

##### A.2.4.2. Tên + Mô tả

| # | Case | Kỳ vọng |
|---|---|---|
| A.2.4.2.1 | Tên để trống → Xác nhận | Báo đỏ "Tên công việc không được để trống". |
| A.2.4.2.2 | Tên > 50 ký tự | Bị chặn ở 50. |
| A.2.4.2.3 | Mô tả > 255 ký tự | Bị chặn ở 255. |
| A.2.4.2.4 | Mô tả required (Quy tắc đối tượng bật) | Label có `*`. Để trống → báo đỏ "Mô tả không được để trống". |

##### A.2.4.3. Người phụ trách

| # | Case | Kỳ vọng |
|---|---|---|
| A.2.4.3.1 | Default | "Chủ sở hữu". Field "Chọn chuyên viên" bên phải KHÔNG hiển thị. |
| A.2.4.3.2 | Chọn "Chọn người dùng" | Field "Chọn chuyên viên" hiện combobox có search. |
| A.2.4.3.3 | Gõ tên user vào search | Dropdown filter real-time. |
| A.2.4.3.4 | Không chọn user → Xác nhận | Báo đỏ "Vui lòng chọn người phụ trách". |

##### A.2.4.4. Chia sẻ công việc

| # | Case | Kỳ vọng |
|---|---|---|
| A.2.4.4.1 | Default | "Không chia sẻ". |
| A.2.4.4.2 | Apply_for = Deal | Dropdown có option **"Thành viên Deal"** ở giữa. |
| A.2.4.4.3 | Apply_for = Contact/Lead | Dropdown **KHÔNG có** "Thành viên Deal". |
| A.2.4.4.4 | Chọn "Chọn người dùng" | Hiện multi-select. |
| A.2.4.4.5 | Chọn "Chọn người dùng" nhưng không chọn user nào | Báo đỏ "Vui lòng chọn người được chia sẻ". |
| A.2.4.4.6 | Required (Quy tắc đối tượng) + để "Không chia sẻ" | Báo đỏ "Vui lòng chọn chế độ chia sẻ". |

##### A.2.4.5. Loại công việc + Độ ưu tiên

| # | Case | Kỳ vọng |
|---|---|---|
| A.2.4.5.1 | Loại | Mặc định "Cuộc gọi". Có options: Cuộc gọi, Email, Tin nhắn. |
| A.2.4.5.2 | Độ ưu tiên | Mặc định "Thấp". Options: Thấp, Trung bình, Cao, Khẩn cấp. |

##### A.2.4.6. Hạn kết thúc

| # | Case | Kỳ vọng |
|---|---|---|
| A.2.4.6.1 | Chọn "Chọn Thời Gian Cụ Thể" | Cột phải: label **"Chọn thời gian kết thúc"** + input datetime-local với icon lịch bên phải. |
| A.2.4.6.2 | Chọn "Sau Khoảng Thời Gian" | Cột phải: label **"Đơn vị thời gian"** + dropdown (Phút/Giờ/Ngày). Xuất hiện input "value" bên dưới grid. |
| A.2.4.6.3 | Không chọn thời gian cụ thể → Xác nhận (mode=specific) | Báo đỏ "Vui lòng chọn thời gian cụ thể". |
| A.2.4.6.4 | Không nhập value (mode=after_duration) | Báo đỏ "Vui lòng nhập khoảng thời gian". |
| A.2.4.6.5 | Đổi mode từ specific → after_duration | Unit tự có default ("Phút"), không bị rỗng. |
| A.2.4.6.6 | Chỉnh sửa 1 step đã có unit | Unit hiển thị đúng giá trị đã lưu (không rỗng). |

##### A.2.4.7. Nhắc công việc hết hạn trước

| # | Case | Kỳ vọng |
|---|---|---|
| A.2.4.7.1 | Default value | Trống. Unit default "Ngày". |
| A.2.4.7.2 | Nhập value < 1 | Báo đỏ "Giá trị không hợp lệ". |
| A.2.4.7.3 | Để trống + required (Quy tắc đối tượng) | Báo đỏ "Vui lòng nhập giá trị nhắc hẹn". |
| A.2.4.7.4 | Để trống + KHÔNG required | Payload không gửi `reminder_setting` (tức BE không set reminder cho task). |
| A.2.4.7.5 | Unit | Options: Phút, Giờ, Ngày, Tuần. |

##### A.2.4.8. Kết quả

| # | Case | Kỳ vọng |
|---|---|---|
| A.2.4.8.1 | Default | "--Chọn--". |
| A.2.4.8.2 | Dropdown | Options: Khách quan tâm, Đã để lại lời nhắn, Không phản hồi, Không quan tâm, Không liên lạc được, Khác. |
| A.2.4.8.3 | Để trống + không required | OK, payload không gửi `completion_result_outcome`. |

##### A.2.4.9. Thuộc tính mở rộng

| # | Case | Kỳ vọng |
|---|---|---|
| A.2.4.9.1 | Tenant có ≥ 1 dynamic field với `is_initialize=true` | Render các field ở bên phải modal. |
| A.2.4.9.2 | Dynamic required để trống → Xác nhận | Báo đỏ tại field đó. Modal KHÔNG đóng. |
| A.2.4.9.3 | Điền đúng + Xác nhận | Step được lưu vào form state. |

#### A.2.5. Lưu sequence

| # | Case | Kỳ vọng |
|---|---|---|
| A.2.5.1 | Điền đủ + ≥ 1 step → Thêm mới | Toast xanh "Tạo sales sequence thành công", redirect về list. Sequence mới xuất hiện đầu danh sách. |
| A.2.5.2 | BE trả validation errors | Toast đỏ. `description` là danh sách ≤ 5 message. |
| A.2.5.3 | Đang submit → đóng tab | Browser hiện confirm "Rời khỏi trang?". |
| A.2.5.4 | Form dirty → click Huỷ / back | Confirm "Bạn có thay đổi chưa lưu. Rời khỏi trang này?" — **chỉ 1 lần**. |

### A.3. Chỉnh sửa sequence

Click vào 1 sequence hoặc icon ✏️.

| # | Case | Kỳ vọng |
|---|---|---|
| A.3.1 | Mở detail lần đầu | Form prefill đúng TẤT CẢ các field: tên, trạng thái, loại, run_time, **điều kiện sequence (chip hiển thị đầy đủ)**, exit_rules, steps. |
| A.3.2 | Field "Áp dụng đối với" | **Disabled** + dòng nhắc "Không thể thay đổi đối tượng áp dụng sau khi đã tạo". |
| A.3.3 | Nút "Cập nhật" | Hiển thị thay cho "Thêm mới" (button có label khác khi edit). |
| A.3.4 | Breadcrumb | `Danh sách Sales Sequence > [tên sequence]`. |
| A.3.5 | Sửa name → Cập nhật | Payload chỉ gửi meta, KHÔNG gửi `steps` (vì steps chưa dirty). |
| A.3.6 | Thêm 1 step mới → Cập nhật | Payload có `steps` array đủ. |
| A.3.7 | Xoá hết tất cả step → Cập nhật | Payload `steps: []` gửi đi. BE xoá sạch steps cũ. |
| A.3.8 | Bật `prevent_reentry` từ OFF → ON lần đầu | Toast info "Sau khi lưu, các chủ thể đã hoàn tất sequence này sẽ không được tự động thêm lại…". |
| A.3.9 | Reload trang giữa chừng sau khi user đã sửa (vd do filter options load chậm) | Form KHÔNG bị overwrite lại về detail cũ — giữ user input. |
| A.3.10 | Mở chỉnh sửa sequence có điều kiện (`entry_criteria`) | Các row điều kiện hiển thị đầy đủ, KHÔNG bị mất như form tạo. Lưu lại → payload giữ nguyên. |

---

## B. Sequence Outbound + Branch Conditions

### B.1. Section "Điều kiện" trong step modal

Chỉ hiện khi:
- Sequence type = **outbound**, VÀ
- Đang tạo/sửa step có `order ≥ 2`.

| # | Case | Kỳ vọng |
|---|---|---|
| B.1.1 | Mở modal tạo step 1 outbound | **KHÔNG hiện** section Điều kiện. |
| B.1.2 | Mở modal tạo step 2 outbound, chưa thêm điều kiện | Empty state: card "+ Thêm điều kiện" + helper "(Nếu không có điều kiện nào khác, bước này sẽ được thực hiện cho tất cả…)". |
| B.1.3 | Click "+ Thêm điều kiện" | Hiện row: Tiêu chí + (tuỳ) Kết quả bước trước. Mặc định "Nếu hoàn thành". |
| B.1.4 | Chọn tiêu chí = "Nếu hoàn thành" | Grid 2-col: Tiêu chí + readonly "Bước N-1". Không có cột Kết quả. |
| B.1.5 | Chọn tiêu chí = "Nếu kết quả là" | Grid 3-col: Tiêu chí + Kết quả dropdown + readonly "Bước N-1". |
| B.1.6 | Thêm 2 điều kiện | Hiện dropdown "Điều kiện giữa các thuộc tính đáp ứng" = Tất cả/Bất kỳ. |
| B.1.7 | Xoá còn 1 điều kiện | Dropdown relation ẩn. |
| B.1.8 | Xoá hết điều kiện | Quay về empty state. |
| B.1.9 | Chọn "Nếu kết quả" nhưng không chọn kết quả nào → Xác nhận | Báo đỏ "Vui lòng chọn kết quả". |
| B.1.10 | Nộp step 2 ở basic với `branch_conditions != []` | BE 400 (basic không cho branching). |

### B.2. StepsPanel description

Khi bước có branch_conditions, row step hiển thị mô tả ngắn:

| # | Case | Kỳ vọng hiển thị |
|---|---|---|
| B.2.1 | 1 điều kiện `if_completed` | "Nếu hoàn thành Bước N" |
| B.2.2 | 1 điều kiện `if_result + INTERESTED` | "Nếu Kết quả Bước N là Khách quan tâm" |
| B.2.3 | 2 điều kiện `AND` | "Nếu hoàn thành Bước N (VÀ) 1 điều kiện" |
| B.2.4 | 3 điều kiện `OR` | "Nếu hoàn thành Bước N (HOẶC) 2 điều kiện" |

---

## C. Gán sequence cho chủ thể (Enrollment)

### C.1. Điểm vào (Entry points)

| Chủ thể | Vị trí | Click → |
|---|---|---|
| Deal | Trang detail → hàng nút đầu trang, icon **Workflow** 🔀 cạnh nút gọi | Mở Sheet Danh sách enrollment |
| Tiềm năng | Trang detail → menu 3-chấm bên phải tên | Click "Xem sales sequence áp dụng" |
| Khách hàng | Trang detail → menu 3-chấm | "Xem sales sequence áp dụng" |

| # | Case | Kỳ vọng |
|---|---|---|
| C.1.1 | Deal detail — hover nút Workflow | Không có tooltip (đã bỏ). |
| C.1.2 | Contact detail — mở menu 3-chấm | Có dòng "Xem sales sequence áp dụng" (cạnh các hành động khác như "Hợp nhất khách hàng"). |
| C.1.3 | Lead detail — tương tự | Giống contact. |

### C.2. Sheet "Danh sách sales sequence áp dụng"

Sheet trượt từ phải sang, `max-w-xl`, full-height.

| # | Case | Kỳ vọng |
|---|---|---|
| C.2.1 | Mở lần đầu, chủ thể chưa có enrollment | Header "Danh sách sales sequence áp dụng". Section "Đang áp dụng (0)" (chấm xanh dương) — text "Chưa có sequence nào áp dụng". Section "Đã hoàn thành (0)" (chấm xanh lá). Nút **+ Thêm sequence** giữa 2 section. |
| C.2.2 | Click dấu X góc phải | Đóng Sheet. |
| C.2.3 | Đợi 30s không thao tác | Sheet tự gọi API refresh (kiểm tra Network tab). |
| C.2.4 | Chuyển tab browser ra rồi quay lại | Refetch on focus chạy. |

### C.3. Popup "Thêm [Deal / Tiềm năng / Khách hàng] vào sequence"

Click nút **+ Thêm sequence**.

| # | Case | Kỳ vọng |
|---|---|---|
| C.3.1 | Title | Đúng loại chủ thể. Vd ở Deal → "Thêm Deal vào sequence". |
| C.3.2 | Dropdown "Chọn sales sequence" | List **chỉ** sequence đang Active, matching entry criteria, chưa có enrollment running của chính chủ thể đó. Nếu `prevent_reentry=true` + chủ thể đã từng tham gia ở trạng thái terminal → **KHÔNG có** trong list. |
| C.3.3 | Không có sequence phù hợp | Thông báo "Không có sequence nào phù hợp". Nút Xác nhận disabled. |
| C.3.4 | Chọn 1 sequence | Card preview bên dưới: ✅ "Tên Sales Sequence: [name]" + ⌄ "Số bước: N" + các dòng "Bước X — Thêm [task name]" (tên task màu primary). |
| C.3.5 | Nhấn Xác nhận — chủ thể khớp entry + bước 1 tạo OK | Toast xanh "Đã thêm, công việc bước 1 đã được tạo". Popup đóng. Dòng mới xuất hiện ở "Đang áp dụng". |
| C.3.6 | Nhấn Xác nhận — chủ thể không còn khớp (do race) | Toast vàng "Chủ thể không còn thoả entry criteria, sequence đã dừng". Row vào "Đã hoàn thành". |
| C.3.7 | Nhấn Xác nhận — BE trả 409 (đã có enrollment running) | Toast đỏ, description có mô tả BE. Popup vẫn mở. |
| C.3.8 | Nhấn Huỷ | Popup đóng, không tạo gì. |

### C.4. Row enrollment card (Sheet)

Mỗi enrollment là 1 card trong section "Đang áp dụng" hoặc "Đã hoàn thành".

| # | Phần tử | Hiển thị |
|---|---|---|
| C.4.1 | Tên sequence | Text bold. |
| C.4.2 | Pill trạng thái | `running` = xanh "Đang chạy"; `completed` = xanh lá "Đã hoàn thành"; `exited_manual` = đỏ nhạt "Đã huỷ bởi agent"; `exited_no_match` = xám "Không còn điều kiện". |
| C.4.3 | Progress bar | Fill theo `progress.done / progress.total * 100%`. Màu fill đổi theo trạng thái. |
| C.4.4 | Dòng "Tiến Độ" | Text + phần trăm. |
| C.4.5 | "Bắt đầu" | `started_at` format ngày-giờ. |
| C.4.6 | "Nguồn" | `auto` → "Hệ thống"; `manual` → không hiện. |
| C.4.7 | "Người thao tác" | Tên user (khi `source=manual`). Chỉ load user map khi có ít nhất 1 manual enrollment. |
| C.4.8 | Menu 3-chấm | Option tuỳ trạng thái: `running` → "Xem chi tiết" + "Xoá khỏi sequence"; terminal (completed/exited_*) → "Xem chi tiết" + "Thêm lại". |

**Actions:**

| # | Case | Kỳ vọng |
|---|---|---|
| C.4.9 | Click "Xem chi tiết" | Mở modal Dialog trung tâm "Chi tiết sequence áp dụng". |
| C.4.10 | Click "Xoá khỏi sequence" | PopupConfirm → Xác nhận → toast "Đã xoá khỏi sequence". Row chuyển từ "Đang áp dụng" sang "Đã hoàn thành" với pill "Đã huỷ bởi agent". |
| C.4.11 | Click "Thêm lại" | Toast "Đã thêm lại chủ thể vào sequence". Một enrollment mới `running` xuất hiện. Row cũ terminal giữ nguyên. |

### C.5. Modal "Chi tiết sequence áp dụng" (Timeline)

| # | Phần tử | Hiển thị |
|---|---|---|
| C.5.1 | Title | "Chi tiết sequence áp dụng". |
| C.5.2 | Timeline | Các bước xếp dọc, mỗi bước có circle số bước + đường nối dọc tới bước kế. |
| C.5.3 | Card mỗi bước | Tên task (lấy từ `step.task?.name` → fallback `task_template_name` → fallback "Công việc N"). |
| C.5.4 | Pill trạng thái mỗi step | Map: `link.state='created'` → **"Đã hoàn thành"** (xanh lá); `link.state='pending'` hoặc `link=null` → "Chưa thực hiện" (xám); `link.state='cancelled'` → "Đã huỷ" (đỏ); `link.state='skipped'` → "Đã bỏ qua" (xám). |
| C.5.5 | Mô tả bước | Lấy từ `step.task?.description` nếu có. Không hiển thị khi null. |
| C.5.6 | "Bắt đầu" | `link.created_at` hoặc `task.created_at` (format ngày-giờ). |
| C.5.7 | Loading | Spin + "Đang tải…" khi đang fetch detail. |
| C.5.8 | Auto-refresh | Mỗi 30s tự fetch lại + refetch on focus. |

> **Lưu ý semantic:** "Đã hoàn thành" ở timeline nghĩa là **BE đã tạo xong task** cho bước đó, KHÔNG phải user đã complete task. Nếu có discrepancy giữa timeline (vd 2/2 "Đã hoàn thành") và progress bar (vd 50%), đó là BE counting khác semantic — báo BE fix.

---

## D. Tự động tạo task bước kế theo độ trễ

Sau khi bước trước hoàn thành, hệ thống **tự** tạo task cho bước kế khi hết thời gian delay đã cấu hình. Không cần user thao tác thủ công.

### Chuẩn bị

1. Tạo 1 sequence basic apply Deal với 2 step:
   - Bước 1: delay = 0 (hoặc không delay).
   - Bước 2: delay = **1 phút**.
2. Active sequence.
3. Thêm deal matching vào sequence.

| # | Case | Kỳ vọng |
|---|---|---|
| D.1 | Sau khi thêm deal, mở chi tiết sequence | Bước 1 pill "Đã hoàn thành". Bước 2 pill "Chưa thực hiện". |
| D.2 | Đợi ~60–90s, **không đóng modal** | Modal tự refetch, bước 2 chuyển thành "Đã hoàn thành". Task mới xuất hiện trong trang `/tasks`. |
| D.3 | Đóng modal + mở lại sau 2 phút | Bước 2 đã "Đã hoàn thành" (queue đã xử lý). |
| D.4 | Step 2 delay = 0 | Task bước 2 tạo ngay sau bước 1. Reload nhanh → thấy cả 2 đều "Đã hoàn thành". |

---

## E. Tự động huỷ khi chủ thể không còn khớp điều kiện

Hệ thống định kỳ kiểm tra (mặc định 30 phút, test env nên set `SALE_SEQUENCE_EXIT_SCAN_INTERVAL_MIN=5`). Nếu chủ thể không còn khớp điều kiện sequence → enrollment tự chuyển sang "Không còn điều kiện", task bước kế (chưa tạo) bị huỷ.

### Chuẩn bị

1. Tạo sequence với entry criteria rõ ràng (vd `pipeline_id = pipeline_X`).
2. Active.
3. Thêm 1 deal có `pipeline_id = pipeline_X` vào sequence (thành công, `running`).

| # | Case | Kỳ vọng |
|---|---|---|
| E.1 | Sửa deal sang pipeline khác | Deal không còn khớp entry. Đợi ≤ 5 phút (hoặc interval đang set). |
| E.2 | Sau khi cron chạy | Enrollment tự chuyển `exited_no_match`. Row di chuyển từ "Đang áp dụng" → "Đã hoàn thành" với pill xám "Không còn điều kiện". |
| E.3 | Trong lúc chờ, mở Sheet | Refetch 30s → Sheet tự update khi cron flip, không cần đóng/mở. |
| E.4 | Sequence `status=inactive` | Enrollment running của sequence inactive vẫn chạy đến hết, KHÔNG bị cron exit. |

---

## F. Tên task snapshot + Chặn thêm lại

### F.1. Tên task giữ nguyên khi admin đổi tên sequence sau đó

| # | Case | Kỳ vọng |
|---|---|---|
| F.1.1 | Có 1 enrollment `running` với step 1 đã tạo task (tên task = "Gọi lần 1") | Timeline hiển thị "Gọi lần 1". |
| F.1.2 | Admin edit sequence, đổi tên task step 1 sang "Gọi chăm sóc" → Lưu | Cập nhật thành công. |
| F.1.3 | Reload modal detail enrollment cũ | Timeline **vẫn hiển thị "Gọi lần 1"** (snapshot khi tạo). KHÔNG theo tên mới. |
| F.1.4 | Thêm chủ thể MỚI vào sequence (sau khi đổi tên) | Timeline của enrollment mới hiển thị **"Gọi chăm sóc"** (tên mới). |

### F.2. Chặn thêm lại tự động khi chủ thể đã từng tham gia

Sequence có tick "Không cho hệ thống tự động thêm lại…" — chủ thể đã từng tham gia (ở trạng thái kết thúc) sẽ bị loại khỏi dropdown chọn sequence.

| # | Case | Kỳ vọng |
|---|---|---|
| F.2.1 | Sequence có tick "Không cho hệ thống tự động thêm lại…". Chủ thể X đã từng tham gia (ở trạng thái Đã hoàn thành / Không còn điều kiện / Đã huỷ bởi agent). | Mở "+ Thêm sequence" trên X → sequence đó **KHÔNG xuất hiện** trong dropdown. |
| F.2.2 | Click "Thêm lại" trên row terminal của chính sequence đó (từ menu 3-chấm) | Vẫn cho thêm lại — nút "Thêm lại" không bị chặn. |
| F.2.3 | Sequence KHÔNG tick "Không cho hệ thống tự động thêm lại…", chủ thể đã từng tham gia và kết thúc | Sequence vẫn hiện trong dropdown. |

---

## G. Integration & Regression

| # | Case | Kỳ vọng |
|---|---|---|
| G.1 | Mở Sheet enrollment trên nhiều chủ thể khác nhau trong cùng 1 session | Data độc lập — không lẫn giữa subject. |
| G.2 | Sau khi kick/add → quay lại list chủ thể | Data list không thay đổi (chỉ ảnh hưởng enrollment). |
| G.3 | Mở `/settings/sales-sequence` sau khi đã mở Sheet | User map (`/all-user`) **KHÔNG** bị gọi trùng (cache 5 phút). |
| G.4 | Navigate qua lại các tab Deal/Contact/Lead | Không crash, state độc lập. |
| G.5 | Browser back/forward | Route không lỗi. |
| G.6 | Mở tenant khác (đăng xuất + login tenant B) | Data hoàn toàn tách biệt. |

---

## H. Error handling

| # | Case | Kỳ vọng |
|---|---|---|
| H.1 | BE trả 500 | Toast đỏ với message BE. Không crash UI. |
| H.2 | BE trả `{message, data.errors[]}` | Toast đỏ có **description** = danh sách errors (không chỉ plain message). Dùng chung util `showBeError`. |
| H.3 | Token hết hạn giữa chừng | Redirect login (middleware xử lý). |
| H.4 | Network offline | Toast đỏ, không crash. |
| H.5 | API 404 (vd sequence đã bị admin khác xoá) | Toast đỏ, navigate về list. |

---

## I. Smoke test cuối cùng (happy path)

Chạy tuần tự cho cả 2 loại sequence.

### I.1. Basic sequence — Deal

1. **Tạo** `Sequence QA Deal` basic, apply Deal, entry `pipeline_id = <X>`, 2 step:
   - Bước 1: gọi "Chào khách", delay=0.
   - Bước 2: email "Follow-up", delay=1 phút.
2. Active.
3. Mở 1 deal khớp pipeline X → click icon Workflow → "+ Thêm sequence" → chọn sequence → Xác nhận.
4. Kiểm tra:
   - Row "Sequence QA Deal" ở section "Đang áp dụng".
   - Mở "Xem chi tiết" → bước 1 "Đã hoàn thành", bước 2 "Chưa thực hiện".
5. Đợi ~60s, không đóng modal.
6. Modal tự refetch — bước 2 chuyển "Đã hoàn thành". Vào `/tasks` — thấy task mới.
7. Menu 3-chấm → "Xoá khỏi sequence" → confirm → row chuyển section + pill "Đã huỷ bởi agent".
8. Menu 3-chấm của row terminal → "Thêm lại" → toast xanh → enrollment mới ở "Đang áp dụng".
9. Xoá sequence khi đang có enrollment running → BE 409 → toast đỏ.
10. Vào list sequence, đổi sang "Ngừng hoạt động" → Xác nhận.
11. Kick enrollment còn lại → xoá sequence → OK.

### I.2. Outbound sequence — Tiềm năng

1. **Tạo** `Sequence QA Lead` outbound, apply Tiềm năng, 2 step:
   - Bước 1: gọi điện.
   - Bước 2: có `branch_conditions = [if_result = INTERESTED]`, gọi lại.
2. Active.
3. Mở 1 lead → menu 3-chấm → "Xem sales sequence áp dụng" → "+ Thêm sequence".
4. Kiểm tra detail: bước 1 "Đã hoàn thành" (task đã tạo), bước 2 "Chưa thực hiện".
5. User complete task bước 1 với outcome = `interested` trong `/tasks`.
6. Quay lại modal detail — bước 2 sẽ chuyển "Đã hoàn thành" sau queue chạy.
7. Nếu user complete bước 1 với outcome khác (`no_response`) — bước 2 sẽ bị "Đã bỏ qua" thay vì "Đã hoàn thành".

### I.3. Tự động huỷ khi không còn khớp điều kiện

1. Tạo sequence có điều kiện `Pipeline = X`, thêm deal X vào.
2. Sửa deal sang pipeline Y.
3. Đợi ≤ 5 phút. Enrollment tự chuyển sang "Không còn điều kiện".
4. Sheet tự update khi mở.

### I.4. Chặn thêm lại tự động

1. Tạo sequence có tick "Không cho hệ thống tự động thêm lại…".
2. Thêm 1 deal, sau đó kick deal khỏi sequence → deal có enrollment ở trạng thái kết thúc.
3. Click "+ Thêm sequence" trên deal đó — sequence **không xuất hiện** trong dropdown.
4. Trên row kết thúc, menu "Thêm lại" **vẫn** cho thêm lại.

---

## J. Checklist dọn dẹp sau test

- [ ] Xoá các sequence có prefix `QA_` (nếu không có enrollment running).
- [ ] Restore deal test về pipeline ban đầu (nếu đã sửa để test huỷ tự động).
- [ ] Log bug đầy đủ (step + kỳ vọng + thực tế + ảnh).
- [ ] Ghi lại env / commit hash đang test.