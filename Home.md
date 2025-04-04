# Tài liệu hướng dẫn cài đặt và sử dụng module Fileserver
Module fileserver - module cho phép người dùng quản lý dữ liệu như 1 dịch vụ quản lý và lưu trữ, cho phép người dùng chia sẻ tập tin, tài liệu, …

![Giao diện module file-server](https://github.com/Tuyen02/Wiki_imgs/blob/main/trangchu.png)

## 1. Hướng dẫn cài đặt
* Bước 1: Tải và cài đặt NukeViet 4 theo hướng dẫn sau: https://wiki.nukeviet.vn/nukeviet4:setup:localhost (nên chọn chế độ đa ngôn ngữ)

* Bước 2: Tải module theo link sau: https://github.com/Tuyen02/module-fileserver và sao chép 2 file module, themes vào phần cài đặt nukeviet đã cài đặt

* Bước 3: Sau khi cài đặt xong vào trang quản trị mục "Thiết lập layout" chọn layout "main" cho module fileserver mở module fileserver từ trang quản trị

> Ngoài ra bạn có thể cài module theo cách cài đặt gói ứng dụng như sau: 

![import module](https://github.com/Tuyen02/Wiki_imgs/blob/main/importmodule.png)

**Lưu ý:** module có sử dụng thư viện PhpSpreadsheet và elasticsearch.Vui lòng cài đặt trước khi sử dụng.
Bạn có thể cài đặt PhpSpreadsheet qua ứng dụng Composer theo hướng dẫn sau https://www.youtube.com/watch?v=Sf196Do48n8

Để cấu hình elastic hãy sửa lại ở menu Cấu hình trong giao diện Admin (chức năng này chỉ hoạt động trong localhost và đang ở phiên bản thử nghiệm)

![elastic_config](https://github.com/Tuyen02/Wiki_imgs/blob/main/Cauhinh.png)

## 2. Hướng dẫn sử dụng ngoài site
### a. Chức năng tạo file/folder mới
Chức năng này cho phép người dùng thêm mới file/folder cả trong csdl và trong máy người dùng. File/folder mới được tạo sẽ được lưu ở đường dẫn ‘./nukeviet/uploads/fileserver/’   vd: /uploads/fileserver/abc

Các thao tác tạo folder mới như sau:
* Click nút tạo mới -> Hộp thoai tạo mới xuất hiện 

![Hình ảnh modal tạo file/folder mới](https://github.com/Tuyen02/Wiki_imgs/blob/main/taothanhcong.png)

* Chọn loại và điền tên file/folder muốn tạo -> kích nút ‘Tạo mới’ 

* Nếu nhập tên đã có hệ thống sẽ báo trùng tên và gợi ý tên mới

![nhap trung ten](https://github.com/Tuyen02/Wiki_imgs/blob/main/taotrungten.png)

Thao tác tạo file cũng tương tự.

### b. Chức năng xóa 
Chức năng này cho phép người dùng xóa file theo từng file:

Cách hoạt động: 

![Hình ảnh chọn chức năng xóa](https://github.com/Tuyen02/Wiki_imgs/blob/main/xoa1.png)

* Chọn file cần xóa rồi nhấn vào biểu tượng thùng rác ở cùng hàng như ảnh trên

### c. Chức năng đổi tên 
Chức năng này cho phép người dùng đổi tên file/folder.

Cách hoạt động: 

![Hình ảnh chọn chức năng đổi tên file/folder](https://github.com/Tuyen02/Wiki_imgs/blob/main/xoafunc.png)

* Chọn file/folder cần đổi tên và nhấn nút đổi tên như trên hình

![Hình ảnh modal đổi tên](https://github.com/Tuyen02/Wiki_imgs/blob/main/rename_ok.png)

* Nhập tên mới và nhấn nút xác nhận -> hệ thống thông báo kết quả rồi hiển thị lại dữ liệu sau khi đổi tên 
* Nếu nhập tên trùng với tên đã có thì hệ thống sẽ báo lỗi như phần tạo file và gợi ý tên mới

![Rename false](https://github.com/Tuyen02/Wiki_imgs/blob/main/rename_false.png)

### d. Chức năng sửa nội dung file
Chức năng này cho phép người dùng cập nhật, thêm mới nội dung file text (.txt, .doc). 

![Hình ảnh chọn chức năng sửa nội dung file](https://github.com/Tuyen02/Wiki_imgs/blob/main/down_func.png)

Cách hoạt động: 

* Chọn file text mà bạn cần thêm, sửa nội dung (Bạn có thể nhấn nút theo màn hình hoặc click trực tiếp và tên file) -> thêm /sửa nội dung -> nhấn lưu -> hệ thống sẽ trả về kết quả.

![Giao điện hiển thị kết quả và nội dung khi sửa và nhấn lưu](https://github.com/Tuyen02/Wiki_imgs/blob/main/xemfiletext.png)

### e. Chức năng sao chép và di chuyển file
Chức năng này cho phép người dùng sao chép hoặc di chuyển file/ sang 1 folder khác

![Hình ảnh chọn chức năng sao chép](https://github.com/Tuyen02/Wiki_imgs/blob/main/copy%26move_func1.png)

Cách hoạt động: 

* Click nút icon như trong hình trên -> hệ thống sẽ chuyển sang trang sao chép
* Chọn các folder mong muốn
* Nhấn nút sao chép hoặc di chuyển

![Hình ảnh chọn folder đích muốn sao chép hoặc di chuyển](https://github.com/Tuyen02/Wiki_imgs/blob/main/copydetail.png)

* Nếu trong thư mục đích đã có file. Hệ thống sẽ báo file đã tồn tại và không thể di chuyển hay sao chép file 

### f.	Chức năng tìm kiếm file
Chức năng cho phép bạn tìm kiếm theo tên và thể loại mà bạn muốn tìm kiếm: 
* Nhập dữ liệu cần tìm -> chọn thể loại -> nhấn nút tìm kiếm

![Hình ảnh chọn dữ liệu tìm kiếm](https://github.com/Tuyen02/Wiki_imgs/blob/main/timkiem%20(2).png)

Kết quả trả về sẽ được hiển thị ra màn hình như trên. 

### g. Chức năng Upload file
Chức năng cho phép người dùng tải các file có sẵn trong máy và ghi xuống csdl cũng như đường dẫn ‘\nukeviet\uploads\fileserver\’ 

Cách hoạt động:

* Kích nút upload -> Chọn file cần upload -> Nhấn mở -> File sẽ được thêm và hiển thị ra màn hình

![Hình ảnh chọn file để upload](https://github.com/Tuyen02/Wiki_imgs/blob/main/upload%20(2).png)

**Lưu ý:** một số loại file không được phép upload như: .js, .xml, .json, ...

### h. Chức năng xem nôi dung file/ xem nội dung folder

Với chức năng này thì người dùng chỉ cần click vào file/folder để xem nội dung file.
 
* Chọn folder để xem các file/ folder con:

![Hình ảnh xem nội dung folder](https://github.com/Tuyen02/Wiki_imgs/blob/main/filecon.png)

* Chọn file để xem được nội dung của file:

![Hình ảnh xem nội dung file](https://github.com/Tuyen02/Wiki_imgs/blob/main/xemfiletext.png)
* Chọn file để xem nội dung các file đã nén

![Hình ảnh xem nội dung file nén](https://github.com/Tuyen02/Wiki_imgs/blob/main/xemfilenen.png)

**Lưu ý**: module mới chỉ phát triển để có thể xem nội dung của file text( .txt, .doc), ảnh( .png, .jpg), file pdf, dạng audio (.mp3), video (.mp4),. Chức năng xem các thể loại file khác sẽ được cập nhật sớm.

### i. Chức năng phân quyền

Chức năng này cho phép admin thay đổi quyền sử dụng file với từng đối tượng. 

![Hình ảnh chọn chức năng phân quyền](https://github.com/Tuyen02/Wiki_imgs/blob/main/rename_func.png)

Các đối tượng ở đây sẽ là : admin, nhóm người dùng, khác với các quyền tương ứng: 

1 - không xem, không sửa.

2 - có thể xem nhưng không sửa.

3 - có thể xem và sửa. 

Admin sẽ có quyền mặc định là 3. 

Đây là giao diện hiển thị của admin

![Hình ảnh chọn chức năng phân quyền](https://github.com/Tuyen02/Wiki_imgs/blob/main/phanquyen.png)

Với nhóm người dùng thì sẽ chỉ cho phép hiển thị những file có mức quyền bằng 2 và chỉ cho phép xem cũng như tải xuống nội dung file. 

![Hình ảnh hiển thị giao diện phía người dùng( chỉ hiển thị các file có quyền xem)](https://github.com/Tuyen02/Wiki_imgs/blob/main/Picture24.png)

Hình trên là giao diện hiển thị của nhóm người dùng với những file có quyền đọc. 
Cách hoạt động như sau: 
* Click nút thay đổi quyền -> lựa chọn quyền tương ứng -> nhấn lưu để cập nhật.

![Hình ảnh giao diện xử lý phân quyền](https://github.com/Tuyen02/Wiki_imgs/blob/main/Picture25.png)

Quyền sẽ được tính bằng cách cộng các check box theo cột: với hình ảnh trên thì quyền với nhóm người và khác tương ứng là 

1- không xem, không sửa lên màn hình hiển thị của nhóm người đang không hiển thị file 1.png này.

### j. Chức năng download

Chức năng này cho phép bạn tải file từ hệ thống về máy.

Cách hoạt động: 

* Click vào icon download tương ứng với file muốn tải xuống.

![Hình ảnh chọn chức năng tải xuống](https://github.com/Tuyen02/Wiki_imgs/blob/main/perm_func.png)

### k. Chức năng nén file và giải nén

Chức năng này cho phép tạo file nén các file/folder cần thiết.

Cách hoạt động: 

* Click chọn checkbox các file cần nén và click vào nút nén

![Hình ảnh chọn file/folder và chọn chức năng nén](https://github.com/Tuyen02/Wiki_imgs/blob/main/nen.png)

* Nếu không chọn checkbox thì hệ thống sẽ báo lỗi: 

![check_box](https://github.com/Tuyen02/Wiki_imgs/blob/main/checkbox_nen.png)

* Hệ thống sẽ hiển thị modal nén: 

![modal nen](https://github.com/Tuyen02/Wiki_imgs/blob/main/nenok.png)

* Nhập tên file nén

* Nếu nhập tên file nén đã có thì hệ thống sẽ báo trùng tên và gợi ý tên mới như phần tạo mới

![Hình ảnh hiển thị kết quả màn hình sau khi nén](https://github.com/Tuyen02/Wiki_imgs/blob/main/nen%20trung%20ten.png)

*  Click vào xem nội dung file nén và nhấn nút giải nén nếu cần. Hệ thống sẽ thông báo trạng thái giải nén và chuyển về màn hình chính nếu giải nén thành công

### l. Chức năng xóa file theo checkbox
Chức năng này cho phép bạn có thể xóa các nhiều file trong 1 lần xóa dựa vào số lượng checkbox mà bạn chọn:

![Hình ảnh hiển thị chức năng xóa theo checkbox](https://github.com/Tuyen02/Wiki_imgs/blob/main/nen_func.png)

Cách hoạt động:
* Chọn checkbox các file cần xóa -> nhấn nút xóa như trên hình -> xác nhận xóa. Hệ thống sẽ thông báo và hiển thị kết quả xóa ra màn hình.

## 3. Hướng dẫn sử dụng admin site

a. Cấu hình module

![cấu hình](https://github.com/Tuyen02/Wiki_imgs/blob/main/cauhinh1.png)

* Bước 1: Cài đặt elastic và chạy elastic
* Bước 2: Vào trang cấu hình như trong ảnh và chọn check box , điền thông tin cấu hình elasticsearch
* Bước 3: Nhấn xác nhận
* Bước 4: Chọn đồng bộ dữ liệu để cập nhật dữ liệu elastic 

Lưu ý: Luôn phải bật elastic để sử dụng tính năng này.

b. Chức năng cấp quyền truy cập

![Hình ảnh giao diện admin](https://github.com/Tuyen02/Wiki_imgs/blob/main/pic36.png)

* Chọn nhóm người và nhấn xác nhận để thay đổi nhóm người có quyền có quyền truy cập.

Với nhóm người bạn có thể thêm bằng cách sử dụng module Tài khoản có sẵn trong nukeViet như hình sau:

![Thêm nhóm người bằng module Tài khoản](https://github.com/Tuyen02/Wiki_imgs/blob/main/img36.png)

c. Chức năng export dữ liệu

* Xuất dữ liệu ra file excel như sau:

![Xuất dữ liệu ra excel](https://github.com/Tuyen02/Wiki_imgs/blob/main/pic34.png)

d. Chức năng import dữ liệu

* Nhập dữ liệu có sẵn vào module:

![Import dữ liệu](https://github.com/Tuyen02/Wiki_imgs/blob/main/pic35.png)

e. Chức năng xem lịch sử xóa file

![Giao diện thùng rác](https://github.com/Tuyen02/Wiki_imgs/blob/main/pic37.png)

Các thao tác:

* Tìm kiếm các folder/file đã bị xóa

* Khôi phục các folder/file

* Xóa vĩnh viễn khỏi hệ thống

Lưu ý: Các folder/file lưu trữ trong thùng rác quá 30 ngày sẽ bị xóa khỏi hệ thống

