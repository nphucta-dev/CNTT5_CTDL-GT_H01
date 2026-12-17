# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 09
- **Họ tên:** Tạ Ngọc Phúc
- **Lớp:** CNTT5
- **Link repository:** https://github.com/nphucta-dev/CNTT5_CTDL-GT_H01
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):** ChatGPT (Codex)
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:** <https://chatgpt.com/share/6b23522a-2188-83ec-b71c-db0195f8792d>

## 4.6. Khách tiêm rời hàng chờ

> Chấm trực tiếp trên file vaxpoint/hang_doi.py (phương thức roi_hang).

- [x] roi_hang

Duyệt từ đầu hàng và giữ hai tham chiếu `previous` và `current`. Khi gặp mã cần tìm lần đầu, cập nhật `head` nếu khách đứng đầu, hoặc nối node trước với node sau nếu khách đứng giữa hay cuối hàng. Nếu khách đứng cuối, gán `tail = previous`. Khi hàng chỉ có một khách, cả `head` và `tail` cùng trở về `None`.

Giảm `_size` đúng một lần và trả về `True` ngay sau khi gỡ node. Nhờ vậy, các khách trùng mã phía sau vẫn giữ nguyên vị trí tương đối. Nếu duyệt hết mà không tìm thấy, trả về `False` và giữ nguyên hàng.

## 4.7. Kiểm thử roi_hang với pytest

> Hai hàm test chấm trực tiếp trên file vaxpoint/test_roi_hang.py.

### Kết quả chạy python -m pytest -q test_roi_hang.py

```text
..                                                                       [100%]
2 passed in 0.03s
```

## 4.8. Kiểm chứng và phân tích

### a) Kết quả chạy python kiem_chung.py

```text
TH1. Hàng rỗng, gọi roi_hang("VX-111")
   roi_hang trả False; to_list() = []; size() = 0; head is None: True; tail is None: True
TH2. Hàng chỉ có VX-111, khách tiêm đó rời hàng
   roi_hang trả True; to_list() = []; size() = 0; head is None: True; tail is None: True
TH3. Hàng VX-111, VX-222, VX-333; khách tiêm cuối rời hàng, sau đó thêm VX-444
   roi_hang trả True; to_list() = ['VX-111', 'VX-222']; size() = 2; head is None: False; tail is None: False
   Sau khi thêm VX-444: to_list() = ['VX-111', 'VX-222', 'VX-444']; size() = 3; head is None: False; tail is None: False
TH4. Hàng VX-111, VX-222; gọi roi_hang("VX-999") (không có trong hàng)
   roi_hang trả False; to_list() = ['VX-111', 'VX-222']; size() = 2; head is None: False; tail is None: False
```

| Trường hợp | Đúng/Sai so với Mục 4.6 | Nếu Sai: chỗ sai |
|---|---|---|
| TH1. Hàng rỗng | Đúng | Trả về `False`, hàng vẫn rỗng. |
| TH2. Hàng chỉ có 1 khách tiêm, khách tiêm đó rời hàng | Đúng | Trả về `True`, hai đầu đều là `None`, kích thước bằng 0. |
| TH3. Khách tiêm cuối rời hàng, sau đó thêm 1 khách tiêm mới | Đúng | VX-333 rời hàng. VX-444 được nối ngay sau VX-222. |
| TH4. Mã tiêm chủng không có trong hàng | Đúng | Trả về `False`, giữ nguyên hai khách và thứ tự. |

### b) Độ phức tạp của roi_hang

| Bước | Độ phức tạp (xấu nhất) | Lý do (một câu) |
|---|---|---|
| Tìm node có giá trị value | O(n) | Có thể phải duyệt cả n khách nếu mã nằm cuối hoặc không tồn tại. |
| Gỡ node khỏi hàng (đã biết node đó và node đứng trước) | O(1) | Chỉ cập nhật liên kết, hai đầu hàng nếu cần và bộ đếm. |

Đổi sang danh sách liên kết đôi, độ phức tạp của cả roi_hang có giảm không? Vì sao?

Danh sách liên kết đôi vẫn cần O(n) thời gian trong trường hợp xấu nhất vì phải tìm lần xuất hiện đầu tiên theo mã. Khi đã biết node và node trước, việc gỡ node chỉ mất O(1) trên cả hai loại danh sách.

Bộ nhớ phụ của `roi_hang` là O(1) vì số tham chiếu cần lưu không tăng theo số khách.
