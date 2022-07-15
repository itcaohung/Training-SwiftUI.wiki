## 1. TextEditor
TextEditor là một dạng View trong SwiftUI cho phép bạn hiển thị và chỉnh sửa văn bản trong ứng dụng. Văn bản có thể gồm nhiều dòng và có thể scroll được. Làm theo hướng dẫn này để tìm hiểu cách tạo, sử dụng và config TextEditor.

Để khởi tạo TextEditor, bạn cần chuyển vào một liên kết với biến @State lưu trữ văn bản đã nhập trong TextEditor, config các setting cơ bản cho TextEditor 

<img width="650" alt="image" src="https://user-images.githubusercontent.com/2113816/178933799-edd0b7f4-d887-4beb-b14c-36b353ed40f2.png">


Sử dụng onChange() để bắt sự kiện mỗi khi nội dung của TextEditor thay đổi
<img width="650" alt="image" src="https://user-images.githubusercontent.com/2113816/178936416-a0243d11-1d3d-40e9-8997-d2a1bc42223e.png">


## 2. LazyVGrid và LazyHGrid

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

**4. PinnedScrollableViews**

PinnedScrollableViews là list các headers "ghim" bên dưới navigation title  khi scrolling. Nó có thể được sử dụng để tạo hiệu ứng sticky cho header.

<img width="730" alt="image" src="https://user-images.githubusercontent.com/2113816/179149749-04f12e2b-d533-4778-9197-5a633e943d11.png">

<img width="730" alt="image" src="https://user-images.githubusercontent.com/2113816/179149780-98b661ff-daa6-44a9-bb20-bb691be31484.png">

<img width="550" alt="image" src="https://user-images.githubusercontent.com/2113816/179153636-ba1e288c-6172-4582-89ec-923382eb8747.png">

## 3. LazyVStack và LazyHStack

Theo mặc định, VStack và HStack của SwiftUI tải lên trước tất cả content của chúng, điều này có thể sẽ chậm nếu bạn sử dụng chúng trong chế độ scroll view. Nếu bạn muốn tải nội dung một cách lazily - tức là chỉ khi nó scrolling vào khu vực có thể nhìn thấy, bạn nên sử dụng LazyVStack và LazyHStack.

**LazyVStack**

View sắp xếp các items con theo chiều dọc, chỉ khởi tạo các items khi cần thiết. LazyVStack không tạo các mục cho đến khi nó cần hiển thị items trên màn hình.

Trong ví dụ sau, một ScrollView chứa một LazyVStack bao gồm một hàng dọc các text views. Stack căn chỉnh với cạnh trên cùng của ScrollView và sử dụng spacing mặc định giữa các text views.

<img width="730" alt="image" src="https://user-images.githubusercontent.com/2113816/179162517-c17c1a28-45bd-403e-bdd2-9daeddc8ee0a.png">


**LazyHStack**

Tường tự LazyVStack LazyVStack là view sắp xếp các items con theo chiều ngang, chỉ khởi tạo các items khi cần thiết. LazyVStack không tạo các mục cho đến khi nó cần hiển thị items trên màn hình.

<img width="730" alt="image" src="https://user-images.githubusercontent.com/2113816/179164679-02565d59-87cc-4e14-bf26-4b23fcf784ce.png">


## 4. ColorPicker

Một control được sử dụng để chọn màu từ giao diện người dùng của bộ chọn màu hệ thống.

<img width="730" alt="image" src="https://user-images.githubusercontent.com/2113816/179166815-a05c9f1e-34cb-4932-855a-f7bf60637a30.png">

<img width="450" alt="image" src="https://user-images.githubusercontent.com/2113816/179166889-ce6809c9-ee7a-46d0-b52d-92a3ea680927.png">

## 5. ToolbarItem

toolbar() của SwiftUI update để cho phép đặt các button items ở phía trên trên hoặc dưới, nhưng chỉ khi view được nhúng bên trong NavigationView.

Nếu bạn muốn đặt các buttons vào toolbar ở cuối màn hình, hãy sử dụng toolbar(), sau đó tạo ToolbarItem với placement .bottomBar, như sau:

<img width="730" alt="image" src="https://user-images.githubusercontent.com/2113816/179181556-92d2366c-f6a6-4699-a175-b2cdd6c61f36.png">


Để có nhiều button, hãy sử dụng ToolbarItemGroup thay vì một ToolbarItem, sau đó đặt nhiều buttons bên trong đó:

<img width="730" alt="image" src="https://user-images.githubusercontent.com/2113816/179181894-9afe8884-9d57-4f3a-afb4-ade090b3a67e.png">

***
Tham khảo: 
* https://blog.logrocket.com/understanding-the-swiftui-grid-layout/
* https://www.hackingwithswift.com/articles/221/whats-new-in-swiftui-for-ios-14
