# Phân tích và thiết kế: tra cứu giao dịch theo mã

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `find_transaction` | `codes` (`list[str]`), `target` (`str`), `index` (`int`, mặc định `0`) | Vị trí đầu tiên từ `0` (kiểu `int`) khớp sau khi chuẩn hóa, hoặc `-1` nếu không có | Mã viết thường/dư khoảng trắng vẫn khớp đúng; mã trùng trả vị trí đầu tiên; `codes` rỗng trả `-1`; 600 phần tử vẫn tìm tới `599` không lỗi |
| `count_matches` | `codes` (`list[str]`), `target` (`str`), `index` (`int`, mặc định `0`) | Số lần xuất hiện (`int >= 0`) từ `index` trở đi sau khi chuẩn hóa | Mã viết thường/dư khoảng trắng đếm đủ; mã trùng trả `>= 2`; `codes` rỗng trả `0`; 600 phần tử đếm đúng không tràn ngăn xếp |
| `search_message` | `codes` (`list[str]`), `target` (`str`) | `"Tìm thấy <MÃ> ở dòng <k>."` (đếm từ `1`) hoặc `"Không tìm thấy giao dịch <MÃ>."` | Mã thường/dư khoảng trắng in dạng chuẩn hóa; mã trùng thêm `"(mã xuất hiện <m> lần, cần kiểm tra trùng)"`; `codes` rỗng báo không tìm thấy; `target` chỉ có khoảng trắng trả `"Mã giao dịch trống, vui lòng nhập lại."` |

## 2. Ba câu hỏi kiểm tra

| Câu hỏi | `find_transaction` | `count_matches` |
|---|---|---|
| Cơ sở | `index >= len(codes)` trả `-1`; hoặc `normalize(codes[index]) == normalize(target)` trả `index` | `index >= len(codes)` trả `0` |
| Phần ghép | Trả thẳng kết quả của lời gọi con `find_transaction(codes, target, index + 1)` | `matched + count_matches(codes, target, index + 1)` với `matched` là `1` nếu khớp, `0` nếu không |
| Tiến về cơ sở | Mỗi bước `index` tăng thêm `1` (`index + 1`) tiến dần tới `len(codes)` | Mỗi bước `index` tăng thêm `1` (`index + 1`) tiến dần tới `len(codes)` |

## 3. Cắt list và truyền vị trí

| Cách | Số phần tử bị sao chép với n giao dịch |
|---|---|
| `codes[1:]` | $(n - 1) + (n - 2) + \dots + 1 = \frac{n(n - 1)}{2}$ phần tử ($O(n^2)$ thời gian và bộ nhớ sao chép) |
| `index` | `0` phần tử (chỉ truyền tham chiếu list gốc và một số nguyên `index`) |

## 4. Chạy tay find_transaction(["A", "B", "C"], "C")

- Gọi xuống:
  1. `find_transaction(codes, "C", index=0)`: `0 < 3`, `"A" != "C"` $\rightarrow$ gọi `index=1`.
  2. `find_transaction(codes, "C", index=1)`: `1 < 3`, `"B" != "C"` $\rightarrow$ gọi `index=2`.
  3. `find_transaction(codes, "C", index=2)`: `2 < 3`, `"C" == "C"` $\rightarrow$ khớp cơ sở, trả về `2`.
- Quay lên:
  - Khung `index=2` trả `2` $\rightarrow$ khung `index=1` trả `2` $\rightarrow$ khung `index=0` trả `2`.

## 5. Call stack khi tìm ở dòng 600; trường hợp 5.000 giao dịch

Call stack tại thời điểm sâu nhất (tìm thấy phần tử ở chỉ số `index = 599` trên danh sách 600 phần tử):

```text
[Đỉnh stack] find_transaction(codes, target, index=599)  -> gặp khớp, trả 599
             find_transaction(codes, target, index=598)
             ...
             find_transaction(codes, target, index=1)
[Đáy stack]  find_transaction(codes, target, index=0)    <- tổng 600 khung gọi
```

- **Nếu khách có 5.000 giao dịch:** Khi mã nằm cuối danh sách (hoặc khi chạy `count_matches` duyệt hết cả 5.000 phần tử), độ sâu ngăn xếp cần tới 5.001 khung, vượt quá giới hạn đệ quy mặc định của Python (`1000`), nên chương trình văng lỗi **`RecursionError: maximum recursion depth exceeded`**.
- **Đề xuất xử lý:** Với dữ liệu lớn hơn vài trăm dòng, không nên tăng bừa `sys.setrecursionlimit()` vì dễ tràn bộ nhớ stack; giải pháp an toàn là **chuyển sang vòng lặp `for` kết hợp `enumerate`** để giữ thời gian $O(n)$ mà bộ nhớ phụ giảm xuống $O(1)$.

## 6. Độ phức tạp

| Hàm | Thời gian | Bộ nhớ phụ |
|---|---|---|
| `find_transaction` | $O(n)$ | $O(n)$ (do call stack tối đa $n + 1$ khung) |
| `count_matches` | $O(n)$ | $O(n)$ (do call stack luôn sâu $n + 1$ khung) |
| `search_message` | $O(n)$ | $O(n)$ |

Tổng số lời gọi hàm đệ quy của `search_message`:
- Nếu `target` trống: **0** lời gọi.
- Nếu không tìm thấy (`pos == -1`): chỉ gọi `find_transaction` từ `0` đến `n`, tổng **$n + 1$** lời gọi.
- Nếu tìm thấy ở chỉ số `pos`: `find_transaction` tốn $pos + 1$ lời gọi, `count_matches` tốn $n + 1$ lời gọi $\Rightarrow$ tổng **$pos + n + 2$** lời gọi (tối đa **$2n + 1$** khi `pos = n - 1`).

## 7. Bộ dữ liệu thử

Danh sách mẫu: `codes = ["MM2401", " mm2402", "MM2403 ", "MM2402", "MM2405"]`.

| Đầu vào | Bẫy kiểm tra | Kết quả mong đợi (tính tay) | Kết quả chạy thật |
|---|---|---|---|
| `search_message(codes, "MM2403")` | Dư khoảng trắng ở phần tử trong list | `Tìm thấy MM2403 ở dòng 3.` | `Tìm thấy MM2403 ở dòng 3.` |
| `search_message(codes, "mm2405 ")` | Bẫy 1: chữ thường + dư khoảng trắng | `Tìm thấy MM2405 ở dòng 5.` | `Tìm thấy MM2405 ở dòng 5.` |
| `search_message(codes, "MM2402")` | Bẫy 2: mã trùng lặp | `Tìm thấy MM2402 ở dòng 2 (mã xuất hiện 2 lần, cần kiểm tra trùng).` | `Tìm thấy MM2402 ở dòng 2 (mã xuất hiện 2 lần, cần kiểm tra trùng).` |
| `search_message([], "MM2401")` | Bẫy 3: danh sách rỗng | `Không tìm thấy giao dịch MM2401.` | `Không tìm thấy giao dịch MM2401.` |
| `search_message(codes, "   ")` | Bẫy 4: mã cần tìm trống | `Mã giao dịch trống, vui lòng nhập lại.` | `Mã giao dịch trống, vui lòng nhập lại.` |
| `find_transaction([f"MM{k:05d}" for k in range(600)], "MM00599")` | Bẫy 5: danh sách dài 600 dòng | `599` | `599` |
