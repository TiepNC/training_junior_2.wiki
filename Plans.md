# Lesson 1: Swift
<details><summary>Details</summary>
<p>

- Nội dung: Từ Swift 4.0 trở lên có những gì mới.
- Mục tiêu: Biết và áp dụng những gì mới của Swift vào dự án
- Nhiệm vụ: Tìm hiểu
- Bài tập: Ghi lại những gì đã tìm hiểu, ứng dụng vào dự án đang làm, ghi lại đoạn code trước và sau.

</p>
</details>

# Lesson 2: UIKit
<details><summary>Details</summary>
<p>

1. Auto Layout:
	- Nội dung: Tìm hiểu các thuộc tính nâng cao của Auto Layout
		- Content hugging 
		- Content Compression
		- Intrinsic content size: Hiểu Intrinsic content size là gì? Biết tại sao label, textfield, button, stack view trên Interface Builder không cần height, nhưng View hoặc subclass của View lại cần height. 
	- Nhiệm vụ: Tìm hiểu, làm slide, làm demo.
	- Bài tập: 
		- Demo Content hugging, Content Compression 
		- UITableView bên trong một UIScrollView nhưng chiều dài của UITableView sẽ thay đổi theo kích thước của content size (Sử dụng các kiến thức trên).
2. Adaptive Layout: 
	- Nội dung: Tìm hiểu các thành phần bên dưới để tạo UI cho nhiều kích thước màn hình khác nhau.
		- Size Classes
		- Vary for Traits
	- Nhiệm vụ: Tìm hiểu, làm slide, làm demo.
	- Bài tập: Thiết kế giao diện cho Landscape Mode, Portrait Mode theo design (Design cung cấp sau).
3. Auto Layout programmatically:
	- Nội dung: Lập trình Auto Layout bằng code
		- NSLayoutConstraint 
		- NSLayoutAnchor 
		- SnapKit
	- Nhiệm vụ: Tìm hiểu, làm slide, làm demo.
	- Bài tập:  Thiết kế design (Design cung cấp sau) bằng cách sử dụng cả các thành phần trên
4. Draw:
	- Nội dung: Tìm hiểu các thành phần bên dưới có thể vẽ một số hoạt ảnh có độ phức tạp cao.
		- UIBezierPath
		- CALayer
		- CAShapeLayer
		- CATextLayer
	- Nhiệm vụ: Tìm hiểu, làm slide, làm demo
	- Bài tập:  Thiết kế biểu đồ cột (bar chart) như design (Design cung cấp sau) 
5. Animation:
	- Nội dung: Tìm hiểu các animation cơ bản
	- Bài tập:  Demo các animation mình đã tìm hiểu.

</p>
</details>

# Lesson 3: Basic Algorithm
<details><summary>Details</summary>
<p>

- Nội dung: Có kiến thức cơ bản về thuật toán, để giải quyết một số bài toán, tối ưu tốc độ xử lý, hiểu về độ phức tạp của bài toán (Big O).
	- Stack
	- Queue
	- Sort
	- Search
- Nhiệm vụ: Tìm hiểu (Tập trung vào Array và Dictionary trong Swift), làm slide
- Bài tập:  
	- Liệt kê trong iOS họ đã sử dụng các thuật toán đó vào đâu?
	- Hãy viết Stack và Queue trong Swift.
	- Phân tích được tốc độ, độ phức tạp khi sử dụng search trong array và dictionary? 
	- Nêu ra các trường hợp nào nên sử dụng array, trường hợp nào sử dụng dictionary. 
	- Độ phức tạp của .first(where:) và .last(where:) trong array có khác nhau không? 

</p>
</details>

# Lesson 4: Concurrency
<details><summary>Details</summary>
<p>

- Nội dung: Sử dụng Grand Central Dispatch (GCD), để xử lý các tác vụ đồng bộ, bất đồng bộ, tối ưu trải nghiệm, hiệu năng của ứng dụng
	- Common knowledge: Hiểu và phân biệt được
		- Đồng thời (Concurrency) và song song (Parallelism)
		- Đồng bộ (Synchronous) và bất đồng bộ (Asynchronous)
	- Grand Central Dispatch (GCD):
		- Queues and Tasks:
			- DispatchQueue
			- DispatchWorkItem
			- DispatchGroup
			- DispatchSemaphore
		- Thread Scheduling: DispatchQoS
- Nhiệm vụ: Tìm hiểu, làm slide, làm demo
- Bài tập:  
	- Sử dụng GCD gọi 3 API cũng lúc, khi nào cả ba hoàn thành thì hiển thị dữ liệu lên giao diện.
	- Sử dụng GCD viết một hàm lấy dữ liệu từ 1 API, nếu quá 3s thì sẽ cancel nhiệm vụ đó đi, ngược lại sẽ hiển thị dữ liệu lên giao diện

</p>
</details>

# Lesson 5: RxSwift
<details><summary>Details</summary>
<p>

- Nội dung: Hiểu và sử dụng RxSwift.
	- Thành phần chính của RxSwift: `Observable, Observer, Schedulers`
	- Các toán tử trong RxSwift (RxSwift Operators): `Map, Zip, Filter, FlatMap, Take, Reduce, Skip, Concat, Replay, Merge, Combine,...`
	- Hiểu và áp dụng RxSwift Subject? `Publish Subject, Replay Subject, Behavior Subject`
- Nhiệm vụ: Tìm hiểu, làm slide, demo các thành phần ở trên.

</p>
</details>

# Lesson 6: Memory:
<details><summary>Details</summary>
<p>

- Nội dung:
	- Hiểu ARC là gì? Leak memory là gì?
	- Các nhận biết và phát hiện, ngăn chặn leak memory.
	- Sử dụng Xcode tools để phát hiện rò rĩ bộ nhớ...
- Nhiệm vụ: Tìm hiểu, làm slide.

</p>
</details>

# Lesson 7: Design Pattern
<details><summary>Details</summary>
<p>

1. MVVM:
	- Nội dung: Hiểu và áp dụng thực tế mô hình MVVM
	- Nhiệm vụ: Tìm hiểu, làm slide
	- Bài tập: Viết một ứng dụng với các chức năng cơ bản sử dụng mô hình MVVM
2. Clean Architecture:
	- Nội dung: 
		- Hiểu về mô hình Clean Architecture
		- Hiểu các thành phần trong Clean Architecture 
	- Nhiệm vụ: Tìm hiểu, làm slide
	- Bài tập: 
		- Viết một ứng dụng với các chức năng cơ bản sử dụng mô hình MVVM + Clean Architecture
3. SOLID (Optional):
	- Mức độ khó (Khó hiểu, khó áp dụng), nhưng nên tìm hiểu qua, sau này sẽ giúp rất nhiều cho con đường coder.
	- Nội dung: 
		- Hiểu và áp dụng thực tế 5 nguyên tắc thiết kế (S.O.L.I.D)
		- SOLID trong Clean Architecture
	- Nhiệm vụ: Tìm hiểu, làm slide
	- Bài tập: Áp dụng vào dự án hiện tại hoặc viết một ứng dụng.

</p>
</details>

# Lesson 8: Working With Data (Data Layer)
<details><summary>Details</summary>
<p>

1. Network Service (Remote Persistence in Cloud):
	- Nội dung: Có thể tự viết một Network Service để làm việc với API
	- Nhiệm vụ: Tìm hiểu
	- Bài tập: 
		- Viết một Network Service bằng URLSession và Alamofire.
		- Retry request: Xử lý retry request khi có kết nối mạng lại
		- Refresh Token: Biết cách làm các request phải đợi khi Refresh Token và tiếp tục thực hiện sau khi Refresh Token thành công.
2. Local Persistence:
	- Nội dung: Làm việc với Realm và CoreData để lưu trữ dữ liệu.
	- Nhiệm vụ: Tìm hiểu
	- Bài tập:
		- Viết một ứng dụng danh sách công việc trong ngày (TODO LIST) sử dụng Realm
		- Viết một ứng dụng danh sách công việc trong ngày (TODO LIST) sử dụng CoreData
		- Nâng cao: Viết code sao cho dễ dàng thay đổi giữa Realm và CoreData
3. Cache:
	- Nội dung: Sử dụng các thuật toán cache để tiết kiệm thời gian, tăng tốc độ xử lý của thiết bị.
	- Nhiệm vụ: Tìm hiểu, làm slide

</p>
</details>

# Lesson 9: Design System
<details><summary>Details</summary>
<p>

1. Nội dung: Tìm hiểu và viết một bộ source bao gồm các thành phần:
	1. Base Fonts: Xây dựng cấu trúc phông chữ, có thể tái sử dụng và dễ dàng thay đổi
	2. Base Colors: Xây dựng cấu trúc các màu sắc, có thể tái sử dụng và dễ dàng thay đổi
	3. Base Themes: Xây dựng cấu trúc chủ đề, có thể tái sử dụng và dễ dàng thay đổi
	4. Base Localizes: Xây dựng cấu trúc đa ngôn ngữ, có thể tái sử dụng và dễ dàng thay đổi
2. Nhiệm vụ: Tìm hiểu, làm slide
3. Bài tập: Tạo một bộ source bao gồm các thiết kế hệ thống trên, và có thể tái sử dụng ở các dự án khác.

</p>
</details>

# Lesson 10: Control Source Code
<details><summary>Details</summary>
<p>

- Nội dung: Nắm được Gitflow, có thể control được source code.
	- Merge
	- Rebase
	- Gộp commit
	- Tạo branch theo chuẩn gitflow
	- Tạo release
- Nhiệm vụ: Tìm hiểu, làm slide
- Bài tập: Làm mẫu một tree theo đúng Gitflow.

</p>
</details>

# Lesson 11: Final Project
<details><summary>Details</summary>
<p>

- Chủ đề: Mentor và mentee sẽ thảo luận để chọn chủ đề. Nhưng phải đảm bảo các yêu cầu dưới đây.
- Yêu cầu:
	- Về cách và phương thức làm việc:
		- Sử dụng GitFlow:
			- Mentor sẽ chịu trách nhiệm hướng dẫn, review, approve Pull Request (PR).
			- Mentee sẽ thực hiện tạo branch, PR, merge, tạo release như một leader của dự án.
		- Config Environment: 
			- Các môi trường: Development, Staging, Production.
			- Tùy biến dựa vào môi trường: Tên,logo, variables...
			- Build type: các profiles khác nhau.
	- Phải áp dụng các kiến thức đã được học.
	- Source code:
		- Mô hình: sử dụng MVVM + Clean Architecture
		- Phải có Base Fonts, Colors, Themes, Localizes
		- Làm việt với Data Layer bao gồm cả Remote Persistence và Local Persistence.
		- Sử dụng RxSwift
		- Các thành phần trong code dễ dàng thay đổi, dễ dàng thay thế bằng một thứ khác (VD: Về việc gọi API có thể dễ dàng đổi từ URLSession, qua một thư viện nào đó).
	- Phải làm việc với Google Service
	- Sử dụng Network Service mình đã xây dựng, tạo framework và đăng lên Cocoapod + Carthage.
	- Trong quá trình làm ứng dụng sử dụng các công cụ của Xcode Tools.

</p>
</details>
