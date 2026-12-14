# FIT4112 – Lab 1: Báo cáo ngắn

**Họ tên:** Vũ Thị Ngọc Hân  
**Lớp:** CNTT 18-11  
**Mã sinh viên:** 1871020216  
**Dữ liệu:** transactions_demo.csv  
**Link mã nguồn (nếu có):** ...

## 1. Làm sạch và tạo giỏ hàng
- Số dòng trước/sau làm sạch: 152 / 149.
- Loại bỏ 3 dòng: gồm giao dịch hủy, số lượng hoặc đơn giá không dương, thiếu dữ liệu sản phẩm, hoặc ngoài thị trường United Kingdom.
- Vì sao phải loại bỏ hóa đơn hủy và số lượng/đơn giá không dương? Hóa đơn hủy không đại diện cho lượt mua thành công; giá trị âm hoặc bằng 0 có thể làm sai số lượng mua và tổng doanh thu.
- Kích thước ma trận basket (hóa đơn × sản phẩm): 40 × 9.
- Ý nghĩa của giá trị 0 và 1: 1 nghĩa là hóa đơn có mua sản phẩm đó; 0 nghĩa là không có mặt hàng đó trong hóa đơn.

## 2. Năm luật kết hợp đáng chú ý

| STT | Nếu mua | Thì thường mua | Support | Confidence | Lift |
|---|---|---|---:|---:|---:|
| 1 | Eggs | Rice | 0.200 | 1.000 | 4.000 |
| 2 | Rice | Eggs | 0.200 | 0.800 | 4.000 |
| 3 | Cookies, Rice | Eggs | 0.175 | 1.000 | 5.000 |
| 4 | Rice, Tea | Eggs | 0.200 | 1.000 | 5.000 |
| 5 | Bread, Eggs | Rice | 0.200 | 1.000 | 4.000 |

## 3. Thử thay đổi min_support

| min_support | Số tập mục phổ biến | Số luật |
|---:|---:|---:|
| 0.10 | 70 | 211 |
| 0.20 | 35 | 84 |

**Nhận xét:** Khi `min_support` tăng từ 0.10 lên 0.20, số tập mục phổ biến giảm từ 70 còn 35; số luật giảm từ 211 còn 84. Đây là kết quả hợp lý vì ngưỡng cao loại bỏ các tập mục xuất hiện ở ít hóa đơn hơn. Dữ liệu chỉ còn các mối quan hệ xuất hiện thường xuyên hơn, còn tính chất của các tập mục hỗ trợ thấp không còn được khảo sát.

## 4. Diễn giải 2 luật
- Luật 1: `Rice -> Eggs` có support 0.200, confidence 0.800 và lift 4.000. Trong 40 hóa đơn, 20% hóa đơn chứa đồng thời Rice và Eggs; trong các hóa đơn có Rice, 80% cũng có Eggs. Lift bằng 4 cho thấy Eggs xuất hiện cùng Rice mạnh hơn khoảng 4 lần so với trường hợp độc lập. Luật mô tả tương quan, không chứng minh Rice làm tăng khả năng mua Eggs.
- Luật 2: `Rice, Tea -> Eggs` có support 0.200, confidence 1.000 và lift 5.000. Tất cả hóa đơn có đồng thời Rice và Tea trong mẫu cũng có Eggs. Tuy nhiên đây là kết quả trên dữ liệu giả lập nhỏ, nên không nên khái quát mạnh sang cửa hàng thực tế.

## 5. Đề xuất và giới hạn
- **Đề xuất một hành động bán lẻ:** Bố trí Eggs gần khu Rice hoặc tạo combo Eggs–Rice; có thể đặt Tea lân cận khi kinh doanh ba sản phẩm này.
- **Dựa vào luật nào và vì sao:** Dựa vào các luật `Rice -> Eggs` và `Rice, Tea -> Eggs`, cả hai đều có lift cao và confidence cao, cho thấy việc đặt gần hoặc bán kèm có cơ sở quan sát được.
- **Một hạn chế của kết luận:** Bộ dữ liệu chỉ có 40 hóa đơn sau làm sạch và là dữ liệu giả lập; không có thông tin mùa vụ, khuyến mãi, thời gian hay hành vi khách hàng dài hạn, nên luật không chứng minh nguyên nhân và không thể đánh giá tổng doanh thu tăng thêm.
