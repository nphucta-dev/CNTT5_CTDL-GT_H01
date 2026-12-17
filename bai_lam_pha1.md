# BÀI LÀM PHA 1 – HACKATHON 01

- **Mã đề:** 01
- **Họ tên:** Tạ Ngọc Phúc
- **Lớp:** CNTT5
- **Link repository:** https://github.com/nphucta-dev/CNTT5_CTDL-GT_H01
- **Hệ điều hành (Windows/macOS):** windows
- **Phiên bản Python (gõ `python --version`):**

## 4.1. Phân tích độ phức tạp

| Hàm | Độ phức tạp thời gian (xấu nhất) | Lý do (một câu) |
|---|---|---|
| tim_khach_tiem |độ phức tạp O(n)|Hàm sử dụng vòng lặp for duyệt từng phần tử nên độ phức tạp là O(n), trong đó n là số khách tiêm trong danh sách ds_khach_tiem.|
| loc_trung |độ phức tạp O(n^2)|Lý do nó là độ phức tạp (O(n^2)) là vì mỗi lần kiểm tra xem mã tiêm chủng đã có trong ket_qua chưa, phải duyệt qua ket_qua (độ dài tối đa n).|
| goi_het |độ phức tạp O(n)| |

## 4.2. Hàng khách tiêm chờ tiêm

> Chấm trực tiếp trên file vaxpoint/hang_doi.py. Đánh dấu `[x]` vào các mục đã làm để tự kiểm tra.

- [x ] enqueue
- [ x] dequeue (gồm trường hợp hàng rỗng và lấy phần tử cuối cùng)
- [ x] size

## 4.3. Lịch tiêm có nút Hoàn tác

> Chấm trực tiếp trên file vaxpoint/lich_tiem.py.

- [x ] huy_tiem
- [x] hoan_tac

## 4.4. Nút Làm lại

> Chấm trực tiếp trên file vaxpoint/lich_tiem.py.

- [x] hoan_tac đẩy thao tác vào _lam_lai
- [x] lam_lai
- [x] dat_tiem, huy_tiem xoá hết các thao tác chờ làm lại

## 4.5. Đệ quy

> Mục a và phần sửa hàm ở mục b chấm trực tiếp trên file vaxpoint/de_quy.py.

### b) Mã làm hàm la_doi_xung lỗi

```text
(Ghi mã đã thử vào đây – xoá dòng này)

```

### b) Tên lỗi Python báo

```text
(Dán dòng lỗi cuối cùng vào đây – xoá dòng này)

```

### b) Nguyên nhân

(Viết 1-2 câu – xoá dòng này)
