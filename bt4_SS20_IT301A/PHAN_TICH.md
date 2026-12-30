
# PHÂN TÍCH VÀ THIẾT KẾ: BẢNG KÊ BƯU PHẨM VIETTEL POST

## 1. Input / Output

| Chức năng | Input | Output | Trường hợp lỗi |
|---|---|---|---|
| Xem các bưu cục | Không có | Danh sách tên bưu cục và số bưu phẩm | Không có |
| Nhận bưu phẩm | Số bưu cục, mã bưu phẩm, giờ nhận | Thông báo đã nhận bưu phẩm | Sai số bưu cục, sai mã, mã trùng, giờ không hợp lệ, giờ nhận sớm hơn bưu phẩm cuối |
| Xem bảng kê chung | Không có | Danh sách bưu phẩm theo giờ tăng dần và tổng số phép so sánh | Danh sách rỗng |
| Xem bưu phẩm trong khung giờ | Giờ bắt đầu, giờ kết thúc | Danh sách bưu phẩm trong khoảng thời gian | Giờ bắt đầu muộn hơn giờ kết thúc, không có bưu phẩm |
| Thoát | Chọn 5 | In "Tạm biệt!" | Không có |

## 2. Luồng chương trình

BẮT ĐẦU
    Tạo danh sách các bưu cục bằng make_offices()

    LẶP:
        Hiển thị menu chính
        Nhập lựa chọn

        NẾU chọn 1:
            Duyệt danh sách bưu cục
            In tên bưu cục và số bưu phẩm

        NẾU chọn 2:
            Nhập số bưu cục
            Nhập mã bưu phẩm
            Nhập giờ nhận
            Kiểm tra số bưu cục
            Kiểm tra định dạng và mã trùng
            Kiểm tra giờ nhận
            Kiểm tra giờ không sớm hơn bưu phẩm cuối
            Thêm bưu phẩm vào bưu cục
            In thông báo kết quả

        NẾU chọn 3:
            Gọi merge_all()
            Trộn lần lượt các bưu cục
            In danh sách bưu phẩm chung
            In tổng số bưu phẩm và phép so sánh

        NẾU chọn 4:
            Nhập giờ bắt đầu và giờ kết thúc
            Kiểm tra khoảng thời gian
            Gọi in_window()
            In danh sách bưu phẩm phù hợp

        NẾU chọn 5:
            In "Tạm biệt!"
            KẾT THÚC

        NẾU nhập sai:
            In thông báo lỗi

KẾT THÚC

## 3. Trộn lần lượt: giải thuật, lưu đồ, chạy tay

### 3.1. Giải thuật merge_all()
Hàm merge_all() trộn lần lượt các bưu cục vào một danh sách kết quả chung.

Các bước:
1. Khởi tạo result = [] và count = 0
2. Duyệt lần lượt từng bưu cục
3. Lấy danh sách bưu phẩm của bưu cục hiện tại
4. Gọi merge_two(result, parcels)
5. Cập nhật result và cộng số phép so sánh
6. Sau khi duyệt hết bưu cục, trả về result và count

### 3.2. Lưu đồ
BẮT ĐẦU
    |
    v
result = [], count = 0
    |
    v
Duyệt từng bưu cục
    |
    v
Gọi merge_two(result, parcels)
    |
    v
Cập nhật result và count
    |
    v
Còn bưu cục tiếp theo?
    |
    +---- Có ----> Tiếp tục trộn
    |
    +---- Không
    |
    v
Trả về result, count
    |
    v
KẾT THÚC

### 3.3. Chạy tay trên dữ liệu mẫu

Danh sách ban đầu:
**Bưu cục Cầu Giấy:**

| Giờ nhận | Mã |
|---|---|
| 07:10 | VP1001 |
| 08:40 | VP1004 |
| 10:05 | VP1007 |

**Bưu cục Hà Đông:**
| Giờ nhận | Mã |
|---|---|
| 07:10 | VP1002 |
| 09:00 | VP1005 |

**Bưu cục Long Biên:**
| Giờ nhận | Mã |
|---|---|
| 06:55 | VP1003 |
| 08:40 | VP1006 |
| 11:30 | VP1008 |

**Bước 1: Trộn Cầu Giấy**
Bắt đầu với result rỗng, trộn danh sách Cầu Giấy

Kết quả:
VP1001, VP1004, VP1007

Số phép so sánh: 0

**Bước 2: Trộn Hà Đông vào kết quả**

So sánh lần lượt:
| Lần | Cầu Giấy | Hà Đông | Phần tử được chọn |
|---|---|---|---|
| 1 | 07:10 | 07:10 | VP1001 |
| 2 | 08:40 | 07:10 | VP1002 |
| 3 | 08:40 | 09:00 | VP1004 |
| 4 | 10:05 | 09:00 | VP1005 |

Sau đó thêm VP1007 còn lại

Kết quả:
VP1001, VP1002, VP1004, VP1005, VP1007

Số phép so sánh: 4

**Bước 3: Trộn Long Biên vào kết quả**
| Lần | Kết quả hiện tại | Long Biên | Phần tử được chọn |
|---|---|---|---|
| 1 | 07:10 | 06:55 | VP1003 |
| 2 | 07:10 | 08:40 | VP1001 |
| 3 | 07:10 | 08:40 | VP1002 |
| 4 | 08:40 | 08:40 | VP1004 |
| 5 | 09:00 | 08:40 | VP1006 |
| 6 | 09:00 | 11:30 | VP1005 |
| 7 | 10:05 | 11:30 | VP1007 |

Sau đó thêm VP1008 còn lại

Kết quả cuối cùng:
| Thứ tự | Giờ nhận | Mã bưu phẩm |
|---|---|---|
| 1 | 06:55 | VP1003 |
| 2 | 07:10 | VP1001 |
| 3 | 07:10 | VP1002 |
| 4 | 08:40 | VP1004 |
| 5 | 08:40 | VP1006 |
| 6 | 09:00 | VP1005 |
| 7 | 10:05 | VP1007 |
| 8 | 11:30 | VP1008 |

Tổng số phép so sánh:

4 + 7 = 11

Kết quả:
VP1003, VP1001, VP1002, VP1004, VP1006, VP1005, VP1007, VP1008

## 4. Quy định cùng giờ

### 4.1. Vì sao phải sử dụng <=?

Trong hàm merge_two(), khi hai bưu phẩm có cùng giờ nhận, điều kiện <= sẽ chọn phần tử bên trái trước

Ví dụ:
- Cầu Giấy có VP1001 lúc 07:10
- Hà Đông có VP1002 lúc 07:10

Khi trộn hai danh sách, VP1001 được chọn trước VP1002 vì Cầu Giấy đứng trước Hà Đông

### 4.2. Vì sao thứ tự trộn bảo đảm đúng quy định?
Hàm merge_all() trộn các bưu cục theo thứ tự ban đầu:
1. Cầu Giấy
2. Hà Đông
3. Long Biên

Mỗi lần trộn, danh sách bên trái là kết quả của các bưu cục trước đó. Khi giờ nhận bằng nhau, phần tử bên trái luôn được chọn trước
Vì vậy, bưu phẩm của bưu cục đứng trước sẽ được ưu tiên khi cùng giờ nhận

Ví dụ:
- VP1001 thuộc Cầu Giấy, giờ 07:10
- VP1002 thuộc Hà Đông, giờ 07:10

Kết quả đúng:
VP1001 đứng trước VP1002

Nếu dùng điều kiện < thay vì <=, phần tử bên phải có thể được chọn trước khi hai giờ bằng nhau, làm sai quy định

## 5. Chi phí khi có k bưu cục

### 5.1. Số phần tử được chép qua các lần trộn
Giả sử có:
- k bưu cục
- Mỗi bưu cục có m bưu phẩm

Khi trộn lần lượt:
| Lần trộn | Số phần tử tối đa được chép |
|---|---|
| Bưu cục 1 | m |
| Bưu cục 2 | 2m |
| Bưu cục 3 | 3m |
| ... | ... |
| Bưu cục k | km |

Tổng số phần tử được chép xấp xỉ:
m + 2m + 3m + ... + km

= m × k(k + 1) / 2

Khi k lớn, chi phí xấp xỉ:
O(k² × m)

### 5.2. Cách trộn khác tốn ít chi phí hơn

Có thể sử dụng phương pháp trộn theo cặp:
- Trộn bưu cục 1 với bưu cục 2
- Trộn bưu cục 3 với bưu cục 4
- Tiếp tục trộn các cặp kết quả
- Lặp lại cho đến khi chỉ còn một danh sách chung

Cách này giúp giảm số lần phải duyệt và chép lại các phần tử so với trộn lần lượt từng bưu cục

Với k bưu cục, mỗi bưu cục có m bưu phẩm, phương pháp trộn theo cặp có chi phí xấp xỉ O(k × m × log k), thấp hơn cách trộn lần lượt khi số bưu cục lớn