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

***

# ScrollView
* Tạo horizontal & vertical ScrollView
* Sử dụng ScrollViewReader


***

# LazyVStack và LazyHStack
Theo mặc định, VStack và HStack của SwiftUI tải lên trước tất cả content của chúng, điều này có thể sẽ chậm nếu bạn sử dụng chúng trong chế độ scroll view. Nếu bạn muốn tải nội dung một cách lazily - tức là chỉ khi nó scrolling vào khu vực có thể nhìn thấy, bạn nên sử dụng LazyVStack và LazyHStack.

**LazyVStack**

View sắp xếp các items con theo chiều dọc, chỉ khởi tạo các items khi cần thiết. LazyVStack không tạo các mục cho đến khi nó cần hiển thị items trên màn hình.

Trong ví dụ sau, một ScrollView chứa một LazyVStack bao gồm một hàng dọc các text views. Stack căn chỉnh với cạnh trên cùng của ScrollView và sử dụng spacing mặc định giữa các text views.

<img width="730" alt="image" src="https://user-images.githubusercontent.com/2113816/179162517-c17c1a28-45bd-403e-bdd2-9daeddc8ee0a.png">


**LazyHStack**

Tường tự LazyVStack LazyVStack là view sắp xếp các items con theo chiều ngang, chỉ khởi tạo các items khi cần thiết. LazyVStack không tạo các mục cho đến khi nó cần hiển thị items trên màn hình.

<img width="730" alt="image" src="https://user-images.githubusercontent.com/2113816/179164679-02565d59-87cc-4e14-bf26-4b23fcf784ce.png">

***

# LazyVGrid và LazyHGrid

Trước đây trên iOS 13, chúng ta đã có thể dùng List để thay thế UITableView, nhưng lại không có View nào tương ứng để thay thế UICollectionView. Từ iOS 14, SwiftUI đã được thêm 2 View mới là LazyVGrid và LazyHGrid để thay thế cho UICollectionView trong UIKit.

Các khái niệm cơ bản trong SwiftUI grid layout:

**1. GridItem**

Trong grid layout SwiftUI mỗi phần tử được gọi là GridItem. Chúng ta có thể thay đổi size, spacing và căn chỉnh từng GridItem trong parent view. 
Có 3 loại GridItem:
* **Fixed** — Phần tử có kích thước cố định bất kể hướng hay kích thước màn hình.
> `var items: [GridItem] = Array(repeating: .init(.fixed(120)), count: 2)`

* **Flexible** — Linh hoạt để tự thay đổi kích thước theo không gian có sẵn.
> `var items: [GridItem] = Array(repeating: .init(.flexible()), count: 2)`

* **Adaptive** — Có thể thích ứng với kích thước hoặc hướng màn hình, với chiều rộng hoặc chiều cao tối thiểu được cung cấp.
Ví dụ: nó có thể là hai cột trên iPhone, nhưng trên iPad, nó thích ứng với kích thước nhất định và làm cho nó thành ba cột.
> `var items: [GridItem] = Array(repeating: .init(.adaptive(minimum: 120)), count: 2)`

**2. LazyVGrid**

LazyVGrid là một dạng view vùng chứa và sắp xếp các child views của nó trong một grid theo chiều dọc, chỉ khởi tạo các views này khi cần thiết.

LazyVGrid có thể được chia thành nhiều cột tuỳ theo yêu cầu của bạn. API mang lại sự linh hoạt để config size của phần tử hoặc làm cho nó trở nên flexible hoặc adaptive.

> `init(columns: [GridItem], alignment: HorizontalAlignment = .center, spacing: CGFloat? = nil, pinnedViews: PinnedScrollableViews = .init(), @ViewBuilder content: () -> Content)`

<img width="550" alt="image" src="https://user-images.githubusercontent.com/2113816/179148762-26fe8094-d6b0-4626-b7f8-36a2af32f449.png">

**3. LazyHGrid**
LazyHGrid có thể được chia thành nhiều hàng. Các tính năng và sử dụng tương tự như LazyVGrid.

LazyHGrid chứa các thông số tương tự để tùy chỉnh: row để định vị cho từng mục, căn chỉnh trong view, khoảng cách giữa grid và next item trong view và các views được ghim vào liên kết với scroll view.

<img width="550" alt="image" src="https://user-images.githubusercontent.com/2113816/179148784-63593fb6-5563-4054-9e13-13e032e8195f.png">