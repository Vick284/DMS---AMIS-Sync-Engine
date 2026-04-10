# DMS → AMIS Converter

**Công cụ chuyển đổi dữ liệu bán hàng / nhập hàng từ DMS sang định dạng nhập AMIS Kế toán**

*Phiên bản tham chiếu: v12.0 · Dự án phát triển cá nhân / nội bộ doanh nghiệp*

---

## Mục đích & thông điệp quảng bá

Ứng dụng web giúp **giảm thời gian nhập liệu thủ công** khi các nhà phân phối xuất đơn từ hệ thống DMS (Excel/CSV) nhưng kế toán cần **file chuẩn AMIS** để hạch toán. Dự án thể hiện khả năng **full-stack**: giao diện thân thiện, xử lý file lớn phía trình duyệt và server, cấu hình linh hoạt theo từng nhãn hàng, và **bảo mật cơ bản** (đăng nhập, phân quyền, log, backup).

Phù hợp trưng bày trong portfolio như một sản phẩm **thực tế**, giải quyết bài toán vận hành — không chỉ demo CRUD.

---

## Vấn đề & cách giải quyết

| Vấn đề | Cách tiếp cận |
|--------|----------------|
| Mỗi nhãn / DMS có cột khác nhau | Map cột theo **nhãn hàng**, lưu cấu hình; gợi ý map, công thức, giá trị cố định |
| Cần khớp mã KH, mã hàng với AMIS | Đối chiếu với danh mục KH / hàng hóa đã import |
| Giao hàng theo tuyến & TK công nợ | Phân tuyến gắn với đơn; cấu hình TK Tiền/Chi phí/Nợ linh hoạt |
| Thuế HKD, xuất Excel đúng template | Luồng bước rõ ràng; template AMIS / nhập hàng cấu hình được |
| Dữ liệu nhạy cảm | Session, vai trò user, log hoạt động, backup |

---

## Tính năng nổi bật (tóm tắt)

- **Bán hàng:** upload file → chọn dòng header → map cột → đối chiếu KH → phân tuyến → thuế HKD (tuỳ chọn) → xem trước → xuất Excel/CSV.
- **Nhập hàng:** luồng tương tự, template **Mua hàng trong nước**, đối chiếu mã hàng.
- **Quản lý:** Khách hàng, Nhân viên, Hàng hóa, Tài khoản kế toán, Tuyến giao hàng, Nhà cung cấp, **Nhãn hàng / DMS** (cấu hình & mẫu cột).
- **Hệ thống:** Template AMIS + template nhập hàng, log, cài đặt & backup (admin).

---

## Giao diện phần mềm


### Đăng nhập

![Màn hình đăng nhập — mockup minh họa](./screenshots/01-dang-nhap-mock.png)

### Bán hàng (luồng chính)

![Giao diện Bán hàng DMS → AMIS — mockup minh họa](./screenshots/02-ban-hang-mock.png)


---

## Kiến trúc & công nghệ (rút gọn)

| Lớp | Công nghệ |
|-----|-----------|
| Frontend | HTML/CSS/JS thuần, SheetJS (xlsx), giao diện responsive |
| Backend | Python **FastAPI**, OpenPyXL xuất Excel theo template |
| Dữ liệu | JSON / file cấu hình, API lưu trữ có kiểm soát quyền |
| Triển khai | Chạy local / mạng nội bộ, có hướng dẫn bảo trì |

---

## Vai trò cá nhân

- Phân tích nghiệp vụ: luồng DMS → AMIS, mapping đa nhãn.
- Thiết kế & lập trình giao diện, xử lý file, API, xuất báo cáo.
- Cấu hình bảo mật, backup và tài liệu vận hành.


---

## Hướng phát triển

- Đồng bộ API trực tiếp với AMIS.
- Dashboard thống kê theo nhãn / kỳ.
- Kiểm thử tự động thêm cho luồng convert.

---

## Liên hệ & portfolio

- **Đan Trần / liên hệ:** *(điền email, LinkedIn, GitHub…)*  
- **Repository / demo:** *(nếu public)*  

---

*Tài liệu này phục vụ mục đích giới thiệu dự án cá nhân — vui lòng không phát tán thông tin nội bộ doanh nghiệp (tài khoản, dữ liệu thật) khi chia sẻ công khai.*
