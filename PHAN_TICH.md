# Bài 2 · Sơ đồ ghế CGV

Bản tham khảo có hỗ trợ AI để ôn tập. Đề yêu cầu bản nộp ở mức AI-0.

## Đầu vào và đầu ra

| Chức năng | Đầu vào | Kết quả và trường hợp biên |
|---|---|---|
| Tạo phòng | Số hàng nguyên 1–26, số ghế nguyên 1–30 | Ma trận toàn dấu chấm. Ngoài giới hạn hoặc sai kiểu báo lỗi kích thước. |
| Xem sơ đồ | Phòng đang sử dụng | In sơ đồ và số ghế trống trên tổng số ghế. |
| Đặt ghế | Tên ghế, chấp nhận chữ thường và khoảng trắng ngoài | Đổi ô trống thành X. Báo riêng lỗi sai dạng, ngoài phòng, hoặc đặt trùng. |
| Hủy ghế | Tên ghế | Đổi X thành dấu chấm. Ghế trống báo chưa được đặt. |
| Tìm chỗ liền nhau | Số người nguyên từ 1 đến 10 | In khoảng ghế đầu tiên theo thứ tự hàng, rồi từ trái sang phải. Báo nếu không đủ chỗ hoặc nhập sai. |
| Thoát | Lựa chọn 5 | In lời chào và kết thúc. Mục sai in hướng dẫn rồi mở lại menu. |

## Tham chiếu của list hai chiều

```text
[[ "."] * 3] * 2     hall[0] ─┐
                    hall[1] ─┴─> [., ., .]

make_hall(2, 3)     hall[0] ───> [., ., .]
                    hall[1] ───> [., ., .]
```

Phép nhân sau khi tạo hàng chỉ nhân tham chiếu tới cùng một hàng. Cách tạo phòng dùng vòng lặp cấp một list mới ở mỗi lượt. Chạy thử cho `hall[0] is hall[1]` là `True` với mã cũ và `False` với bản sửa. Đặt A2 cho kết quả `[['.', 'X', '.'], ['.', '.', '.']]`.

## Luồng và độ phức tạp

Khởi tạo phòng mẫu một lần, sau đó lặp menu. Các hàm nghiệp vụ trả dữ liệu hoặc báo `ValueError`. Menu in kết quả hoặc lỗi và cho nhập tiếp. Khi chuẩn hóa C5, chỉ số hàng là `ord('C') - ord('A') = 2`, chỉ số ghế là `5 - 1 = 4`. Sau khi đọc tên ghế, đặt hoặc hủy cần một lần truy cập hai chỉ số, O(1). Nếu tính cả phân tích chuỗi dài L thì chi phí là O(L).

Với R hàng và C ghế mỗi hàng, đếm ghế hoặc tìm khối tốn tối đa O(R × C). Khi tìm khối, biến đếm tăng ở ghế trống và về 0 ở ghế đã đặt. Trả ngay khi đạt k. Hai thao tác dùng O(1) bộ nhớ tạm, ngoài kết quả hiển thị.

## Kết quả kiểm thử

| Dữ liệu hoặc thao tác | Mong đợi | Chạy thực tế |
|---|---|---|
| Xem phòng mẫu | 44/50 ghế trống | 44/50 |
| Đọc ` c5 ` | (2, 4) | (2, 4) |
| Tìm 3 hoặc 10 ghế ở phòng mẫu | A5–A7 và B1–B10 | A5–A7 và B1–B10 |
| Gọi hàm nghiệp vụ tìm 11 ghế | `None` | `None` |
| Đặt A7–A10 là khối còn trống ở cuối hàng A, tìm 4 ghế | A7–A10 | A7–A10 |
| CLI nhận `5B`, `F1`, số người ngoài giới hạn và lựa chọn sai | Báo đúng từng lỗi, tiếp tục đến khi thoát | Đạt theo kịch bản của giảng viên |

Chạy `python -B kiem_tra.py` trong thư mục bài, đạt **6/6 mục**. Mục cuối tự mở `main.py` và nhập toàn bộ kịch bản.
