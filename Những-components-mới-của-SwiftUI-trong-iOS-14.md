## 1. TextEditor
TextEditor là một dạng View trong SwiftUI cho phép bạn hiển thị và chỉnh sửa văn bản trong ứng dụng. Văn bản có thể gồm nhiều dòng và có thể scroll được. Làm theo hướng dẫn này để tìm hiểu cách tạo, sử dụng và config TextEditor.

Để khởi tạo TextEditor, bạn cần chuyển vào một liên kết với biến @State lưu trữ văn bản đã nhập trong TextEditor 
<img width="550" alt="image" src="https://user-images.githubusercontent.com/2113816/178921975-bb18b0de-feb6-49c1-95e1-79e757492a4b.png">

Các config cơ bản cho TextEditor 
<img width="800" alt="image" src="https://user-images.githubusercontent.com/2113816/178933799-edd0b7f4-d887-4beb-b14c-36b353ed40f2.png">

Sử dụng onChange() để bắt sự kiện mỗi khi nội dung của TextEditor thay đổi
<img width="550" alt="image" src="https://user-images.githubusercontent.com/2113816/178936416-a0243d11-1d3d-40e9-8997-d2a1bc42223e.png">


## 2. LazyVGrid và LazyHGrid
Trước đây trên iOS 13, chúng ta đã có thể dùng List để thay thế UITableView, nhưng lại không có View nào tương ứng để thay thế UICollectionView. Từ iOS 14, SwiftUI đã được thêm 2 View mới là LazyVGrid và LazyHGrid để thay thế cho UICollectionView trong UIKit

## 3. LazyVStack và LazyHStack
## 4. ColorPicker