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