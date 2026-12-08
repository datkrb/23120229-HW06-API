# Mẫu prompt 5 bước (tổng quát hóa từ prompt thật HW06, P04)

Nguồn: prompt nguyên văn ở `ai-draft/api2-cancel/step1…step5-*.md` và `ai-draft/api3-admin-status/`. Thay `<…>` bằng giá trị của API đang làm.
Bước 5 ở đây là **bản đã sửa** sau lỗi ở API 1 (xem cuối tệp).

## Bước 1 — tạo subagent (Agent tool), kèm quy tắc cô lập

```text
Bạn là kỹ sư kiểm thử API. Nhiệm vụ: thiết kế test case cho MỘT API `<METHOD> <path>` (<mô tả>; SRS <FR/SEC liên quan>) của hệ thống <tên>, theo từng bước; đây là BƯỚC 1/5. Trả lời bằng <ngôn ngữ>, định dạng Markdown.

QUY TẮC CÔ LẬP (bắt buộc, áp dụng cho cả 5 bước):
- Chỉ được ĐỌC đúng các tệp sau (dùng công cụ Read; không dùng Bash/Grep/Glob, không liệt kê thư mục, không ghi/sửa tệp nào):
  1. <đường dẫn spec API>
  2. <đường dẫn SRS> (cả tệp; đặc biệt <FR/SEC>)
  3. <đường dẫn openapi.yaml đã audit> — oracle schema/contract.
  4. <bản trích giả định A# đã được duyệt, KHÔNG có cột kết quả probe>
  5. <ghi chú kỹ thuật kiểm thử>
- CẤM đọc: mã nguồn SUT, thư mục bằng chứng/probe, kết quả Newman, collection Postman, bản audit gốc, tệp của API khác, và mọi tệp khác ngoài 5 tệp trên.
- Không gọi SUT, không chạy lệnh mạng. Expected result chỉ lấy từ SRS/spec/OpenAPI/giả định A#; không đoán theo "hành vi thường gặp" của implementation. Chỗ không có oracle thì ghi rõ "chưa có oracle".
- Cuối câu trả lời của MỖI bước, thêm mục "Tệp đã đọc ở bước này" liệt kê đường dẫn tuyệt đối mọi tệp bạn đã đọc (ghi "không đọc thêm" nếu không đọc).

BƯỚC 1 — Mô hình tham số + domain partition (equivalence partitioning + boundary value analysis):
- Tham số cần mô hình: <(a) path…, (b) header Authorization…, (c) body…, (d) header bắt buộc của bài>.
- Với mỗi tham số: bảng lớp tương đương HỢP LỆ và KHÔNG HỢP LỆ (đặt ID lớp), mô tả, giá trị đại diện cụ thể, giá trị biên, expected status/kết quả theo oracle và nguồn oracle. Lớp không có oracle ghi "chưa có oracle".
- Ghi rõ precondition cần cho từng lớp.
- Cuối bước: danh sách các lớp sẽ cần test case ở bước 5 và các lớp đề xuất gộp vào cùng case.
```

## Bước 2 — state (SendMessage tiếp cùng subagent)

```text
BƯỚC 2/5 — Mô hình trạng thái <đối tượng> theo <FR> (state transition testing) cho hành động <hành động> qua API này. Giữ nguyên QUY TẮC CÔ LẬP của bước 1. Input: kết quả bước 1 của bạn.
1. Mô hình các trạng thái <…>; xác định trạng thái kết thúc.
2. Bảng trạng thái nguồn × sự kiện → trạng thái đích + expected status/body + nguồn oracle. Thêm sự kiện liên quan (lặp lại, người khác, không token). Cặp không quy định ghi "chưa có oracle".
3. Read-back: endpoint nào kiểm trạng thái thật sau mỗi lời gọi (thành công hay bị từ chối) và expected sau đó.
4. Đường cần phủ: mọi trạng thái nguồn, mọi chuyển hợp lệ/không hợp lệ (0-switch), chuỗi 1-switch quan trọng.
5. Precondition/fixture: cách đưa một đối tượng MỚI tới từng trạng thái nguồn chỉ bằng endpoint trong spec, mỗi case một đối tượng riêng; quy tắc **BLOCKED** (không tính pass/fail) khi fixture không đạt trạng thái mong muốn (kiểm bằng read-back trước bước chính).
Cuối: "Tệp đã đọc ở bước này".
```

(API login: thay bằng mô hình bộ đếm/khóa tài khoản — số lần sai, thời lượng khóa, reset bộ đếm, mỗi case một tài khoản riêng.)

## Bước 3 — security

```text
BƯỚC 3/5 — Ma trận security cho API này. Giữ nguyên QUY TẮC CÔ LẬP của bước 1. Input: kết quả bước 1 và bước 2.
1. Ma trận <SEC-01…SEC-0n> × API này: Áp dụng / Gián tiếp / N/A + lý do, cách quan sát, expected, nguồn oracle.
2. Ma trận OWASP API Security Top 10 (2023: API1 BOLA … API10) cho API này: Áp dụng / N/A + lý do.
3. Kịch bản cụ thể, tối thiểu: BOLA/IDOR, thiếu/sai/rác token và token sai chữ ký, sai vai trò, injection trong path/body, mass assignment, lộ thông tin trong lỗi, lặp lại/race. Mỗi kịch bản: request cụ thể, expected, nguồn oracle; không có oracle ghi rõ và đề xuất kiểm tra dạng quan sát.
4. Liệt kê kịch bản sẽ thành case ở bước 5 (ưu tiên) và kịch bản chỉ ghi chú.
Cuối: "Tệp đã đọc ở bước này".
```

## Bước 4 — schema/contract

```text
BƯỚC 4/5 — Schema/contract response cho API này. Giữ nguyên QUY TẮC CÔ LẬP của bước 1. Input: kết quả bước 1–3 và openapi.yaml (operation này, các components nó tham chiếu, schema endpoint read-back).
1. Với từng response OpenAPI khai báo: Content-Type; schema (bắt buộc, kiểu, enum, ràng buộc); ví dụ body; trường không chấm.
2. Bảng kiểm tra contract: mỗi dòng = một assertion tự động hóa được, response áp dụng, nguồn oracle, case ở bước 1–3 sẽ gắn assertion này. Gồm assertion read-back.
3. Điểm OpenAPI/SRS chưa rõ hoặc mâu thuẫn ảnh hưởng tới assertion (chỉ ghi nhận, không tự quyết).
4. Đề xuất case schema riêng ở bước 5 và assertion schema chung cho mọi case.
Cuối: "Tệp đã đọc ở bước này".
```

## Bước 5 — gộp case (bản đã sửa)

```text
BƯỚC 5/5 — Gộp thành bộ test case cho API này. Giữ nguyên QUY TẮC CÔ LẬP của bước 1. Input: kết quả bước 1–4 của bạn.
1. Một bảng Markdown DUY NHẤT gồm **ít nhất <N>** test case, đúng 10 cột theo thứ tự:
   `ID | Kỹ thuật | FR/SEC | Precondition | Request (header + body) | Bước | Expected status | Expected body/schema | Nguồn oracle | Priority`
   - ID: `<PREFIX>-001`, `<PREFIX>-002`… liên tục.
   - Kỹ thuật: một trong `EP`, `BVA`, `State`, `Security`, `Schema` (có thể thêm kỹ thuật phụ sau dấu `+`).
   - Precondition: cách tạo fixture riêng cho case và quy tắc BLOCKED nếu fixture không đạt.
   - Request: header (luôn có <header bắt buộc>; Authorization, Content-Type nếu có), path và body cụ thể (biến rõ ràng `{{…}}`).
   - Bước: case nhiều request đánh số từng request, gồm bước read-back.
   - Expected status: mã cụ thể; nếu A# cho phương án thay thế thì ghi cả.
   - Expected body/schema: schema OpenAPI và assertion chính (kể cả read-back).
   - Nguồn oracle: FR / SEC / spec § / OpenAPI / A#.
   - Priority: High / Medium / Low.
   - **Ý tưởng chưa có oracle:** được phép đưa vào bảng dưới dạng **case quan sát** — `[Quan sát]` ở đầu cột Expected status và "chưa có oracle" ở cột Nguồn oracle (không tính pass/fail, chỉ kèm assertion tối thiểu như không 5xx/không lộ stack trace); hoặc liệt kê ở mục 3 kèm lý do.
   Bảng phải phủ các lớp ở bước 1, các chuyển/đường ở bước 2, kịch bản ưu tiên ở bước 3 và assertion contract ở bước 4.
2. Sau bảng: thống kê số case theo kỹ thuật, priority, FR/SEC, số case quan sát.
3. Mục "Không đưa vào bảng": các ý tưởng từ bước 1–4 không đưa vào bảng, kèm lý do.
Không viết code. Cuối: "Tệp đã đọc ở bước này".
```

### Lỗi đã sửa ở bước 5

Bản dùng cho API 1 ghi: "Case không có oracle thì không đưa vào bảng (để ở mục 3)". Kết quả: ý tưởng chưa có oracle bị loại, hoặc bị gán expected suy diễn rồi audit phải đánh INVALID/INCOMPLETE và chuyển thành quan sát. Bản trên cho phép case quan sát có đánh dấu, đồng thời yêu cầu fixture riêng và quy tắc BLOCKED ngay từ bảng.
