# VStack and HStack

<img width="800" alt="image" src="https://user-images.githubusercontent.com/2113816/195124778-d7aa564d-013e-40eb-97b3-4a0c40ec93ae.png">

Sử dụng stacks trong SwiftUI cho phép bạn sắp xếp nhiều views thành một view với các properties nhất định. 
Có 3 loại stacks trong SwiftUI:

1. **VStack**: Ngăn xếp dọc, hiển thị views từ trên xuống dưới
2. **HStack**: Ngăn xếp ngang, hiển thị views từ trái sang phải
3. **ZStack**: Ngăn xếp dựa trên chiều sâu, hiển thị views dưới lên trên

<img width="800" alt="image" src="https://user-images.githubusercontent.com/2113816/195126752-aefcf9d9-e02a-4bcd-83dc-ddaac892fc65.png">

## Các properties:
* **VStack** và **HStack** có 2 properties là _Alignment_ và _Spacing_.
* **ZStack** thì có propertie là _Alignment_.

#### — Alignment:
##### VStack
* ._center_ — align ở giữa.
* ._leading_ — align views từ trái.
* ._trailing_ — align views từ phải.

##### HStack
* ._center_ — align ở giữa.
* ._top_ — align views từ top.
* ._bottom_ — align views từ top.
* ._firstTextBaseline_.
* ._lastTextBaseline_.

#### — Spacing: 
* Xác định khoảng không gian giữa các subviews trong stack.


***
# Size classes

<img width="800" alt="image" src="https://user-images.githubusercontent.com/2113816/195466113-1273cf3f-46f4-407e-9744-5e4cda6bee73.png">

**Định nghĩa:** Size Classes là các đặc điểm tự động được gán cho các vùng nội dung dựa vào kích thước của chúng, là một công cụ giúp việc xây dựng giao diện người dùng cho các thiết bị iOS dễ dàng hơn. 

Hiện tại, mỗi thuộc tính kích thước có 2 biến thể: **compact** hoặc **regular** Điều này cung cấp cho chúng ta nhiều trạng thái có thể có cho một chế độ xem nhất định:
* Regular width và height
* Compact width và height
* Regular width và compact height

Khái niệm Size Classes và giá trị màn hình tương ứng của chúng có thể được tìm thấy trên [Tài liệu của Apple](https://developer.apple.com/design/human-interface-guidelines/ios/visual-design/adaptivity-and-layout/).