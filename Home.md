# Tài liệu hướng dẫn cài đặt và sử dụng module Fileserver
Module fileserver - module cho phép người dùng quản lý dữ liệu như 1 dịch vụ quản lý và lưu trữ, cho phép người dùng chia sẻ tập tin, tài liệu, …

![Giao diện module file-server](https://github.com/Tuyen02/wiki_img/blob/main/trang%20chu.png)

## 1. Hướng dẫn cài đặt
* Bước 1: Tải và cài đặt NukeViet 4.5.06 theo hướng dẫn sau: https://wiki.nukeviet.vn/nukeviet4:setup:localhost (nên chọn chế độ đa ngôn ngữ)

* Bước 2: Tải module theo link sau: https://github.com/Tuyen02/module-fileserver và sao chép 2 file module, themes vào phần cài đặt nukeviet đã cài đặt

* Bước 3: Ở trang quản trị chọn mục **Quản lý module** chọn **Thiết lập module mới** và chọn **Cài đặt** với module Fileserver

* Bước 4: Sau khi thiết lập xong vào trang quản trị mục "Thiết lập layout" chọn layout "main" cho module fileserver mở module fileserver từ trang quản trị

Ngoài ra bạn có thể cài module theo cách cài đặt gói ứng dụng như sau:

* Bước 1 : Tải và cài đặt Nukeviet 4.5.06 theo hướng dẫn trên

Để thêm gói ứng dụng vào hệ thống bạn cần giải nén file zip tải về từ link github và nén 2 thư mục **module ,themes** và tệp **config.php** thành 1 file nén mới

* Bước 2: Sau khi cài đặt xong vào trang quản trị ở phần **Mở rộng** chọn **Quản lý ứng dụng** rồi thực hiện thêm gói module như hình sau (hãy chọn file nén mà bạn đã tạo từ các thư mục module, themes và tệp config.php): 

![import module](https://github.com/Tuyen02/wiki_img/blob/main/import%20module.png)

Lưu ý: Module có sử dụng thư viện PhpSpreadsheet. Vui lòng cài đặt trước khi sử dụng. Bạn có thể cài đặt PhpSpreadsheet qua ứng dụng Composer theo hướng dẫn sau https://www.youtube.com/watch?v=Sf196Do48n8. Hoặc cài đặt trực tiếp trong project bằng cách chạy các câu lệnh sau trong terminal: composer require phpoffice/phpspreadsheet

## 2. Hướng dẫn sử dụng ngoài site
### a. Chức năng tạo tệp/thư mục mới
Chức năng này cho phép người dùng thêm mới tệp/thư mục cả trong csdl và trong máy người dùng. 

1. Các thao tác tạo thư mục mới như sau:

* Bước 1: Click nút tạo mới -> Hộp thoai tạo mới xuất hiện 

![Hình ảnh modal tạo tệp/thư mục mới](https://github.com/Tuyen02/wiki_img/blob/main/tao%20moi1.png)

* Bước 2: Chọn loại **Thư mục** và điền tên thư mục muốn tạo -> Nhập mã capcha -> Kích nút **Tạo mới **

Hệ thống sẽ thông báo nếu tại thành công 

![](https://github.com/Tuyen02/wiki_img/blob/main/tao%20ok.png)

2. Các thao tác tạo tệp mới như sau (Các tệp được tạo sẽ là tệp trống):

* Bước 1: Click nút tạo mới -> Hộp thoai tạo mới xuất hiện 

* Bước 2: Chọn loại **Tệp** và điền tên tệp muốn tạo -> Nhập mã capcha -> Kích nút **Tạo mới** 

![ket_qua_tao_file](https://github.com/Tuyen02/wiki_img/blob/main/tao%20tep%20ok.png)

* Hệ thống đã có phần gợi ý nếu tên bạn đặt đã bị trùng:

![trung ten](https://github.com/Tuyen02/wiki_img/blob/main/tao%20trung%20ten.png)

* Nhưng nếu bạn vẫn nhấn nút tạo thì hệ thống sẽ thông báo lỗi và yêu cầu thực hiện lại thao tác

* Nếu nhập tên tệp có phần đuôi không cho phép thì sẽ hiển thị thông báo sau và yêu cầu nhập lại

![sai_duoi](https://github.com/Tuyen02/wiki_img/blob/main/luu%20y%20tao%20duoi%20file.png)

* Nếu nhập mã capcha sai thì hệ thống cũng sẽ thông báo và yêu cầu nhập lại

![capcha_sai](https://github.com/Tuyen02/wiki_img/blob/main/saicaptcha.png)

Bạn có thể tắt tính năng captcha xác nhận theo hướng dẫn sau:

* Bước 1: Truy cập trang quản trị -> chọn mục **Cấu hình ** -> chọn **Thiết lập an ninh** -> chọn **Cấu hình hiển thị captcha** rồi lăn con trỏ xuống dưới 

![tatcaptcha1](https://github.com/Tuyen02/wiki_img/blob/main/tat%20captcha1.png)

* Bước 2: Chọn **Không sử dụng** sau đó nhân  **Lưu** để hoàn thành tắt captcha

![tatcaptcha 2](https://github.com/Tuyen02/wiki_img/blob/main/tatcaptcha2.png)

Để bật lại captcha thì vui long thực hiện lại các thao tác như trên nhưng thay vì chọn **Không sử dụng** thì hãy chọn **Captcha hình** để bật lại.

### b. Chức năng xóa 

Chức năng này cho phép người dùng xóa theo từng thư mục/tệp hoặc có thể xóa tất cả theo checkbox:

Cách hoạt động cho xóa theo từng thư mục/ tệp

* Bước 1: Chọn tệp cần xóa rồi nhấn vào biểu tượng thùng rác ở cùng hàng như ảnh sau:

![Hình ảnh chọn chức năng xóa](https://github.com/Tuyen02/wiki_img/blob/main/xoa%20btn.png)

* Bước 2: Nhấn **Ok** để xác nhận xóa 

![xn_xoa](https://github.com/Tuyen02/wiki_img/blob/main/xoa%20ko%20.png)

Thông báo sau khi xóa:

![xoa_ok](https://github.com/Tuyen02/wiki_img/blob/main/xoa%20ok.png)

Cách hoạt động cho xóa theo checkbox thư mục/ tệp

* Bước 1: Chọn checkbox các tệp cần xóa 

![xoa all](https://github.com/Tuyen02/wiki_img/blob/main/xoa%20all.png)

* Bước 2: Nhấn nút xóa như trên hình 

![xac nhan ](https://github.com/Tuyen02/wiki_img/blob/main/xoa%20all%20ko.png)

* Bước 3: Xác nhận xóa. 

Hệ thống sẽ thông báo và hiển thị kết quả xóa ra màn hình.

![ket qua xoa](https://github.com/Tuyen02/wiki_img/blob/main/xoa%20all%20ok.png)

### c. Chức năng đổi tên 

Chức năng này cho phép người dùng đổi tên tệp/thư mục : 

Cách hoạt động: 

* Bước 1: Chọn tệp/thư mục cần đổi tên và nhấn nút đổi tên như trên hình

![Hình ảnh chọn chức năng đổi tên tệp/thư mục ](https://github.com/Tuyen02/wiki_img/blob/main/doi%20ten%20btn.png)

* Bước 2: Nhập tên mới và nhấn nút xác nhận -> hệ thống thông báo kết quả rồi hiển thị lại dữ liệu sau khi đổi tên 

![Hình ảnh modal đổi tên](https://github.com/Tuyen02/wiki_img/blob/main/doi%20ten%20ok.png)

Nếu nhập tên trùng với tên đã có thì hệ thống sẽ báo lỗi như phần tạo tệp và gợi ý tên mới

![Rename false](https://github.com/Tuyen02/wiki_img/blob/main/doi%20ten%20bi%20trung.png)

### d. Chức năng sửa nội dung tệp 

Chức năng này cho phép người dùng cập nhật, thêm mới nội dung tệp text (.txt). 

Cách hoạt động: 

* Bước 1: Chọn tệp text mà bạn cần thêm, sửa nội dung (Bạn có thể nhấn nút theo màn hình hoặc click trực tiếp và tên tệp) 

![Hình ảnh chọn chức năng sửa nội dung file](https://github.com/Tuyen02/wiki_img/blob/main/edit%201.png)

* Bước 2: Thêm /sửa nội dung.

* Bước 3: Nhấn lưu -> hệ thống sẽ trả về kết quả.

![Giao điện hiển thị kết quả và nội dung khi sửa và nhấn lưu](https://github.com/Tuyen02/wiki_img/blob/main/edit%20ok.png)

Trường hợp nếu người dùng không có thay đổi gì mà nhấn lưu thì hệ thống sẽ thông báo "Không có thay đổi"

![ko thay doi](https://github.com/Tuyen02/wiki_img/blob/main/edit%20false.png)

### e. Chức năng sao chép và di chuyển tệp 

Chức năng này cho phép người dùng sao chép hoặc di chuyển tệp sang 1 thư mục khác

Cách hoạt động: 

* Bước 1: Click nút icon như trong hình trên -> hệ thống sẽ chuyển sang trang sao chép

![Hình ảnh chọn chức năng sao chép](https://github.com/Tuyen02/wiki_img/blob/main/copy_btn.png)

* Bươc 2: Chọn các thư mục đích (thư mục để tệp mới được sao chép hay copy đến)

![thư mục_dich](https://github.com/Tuyen02/wiki_img/blob/main/copyside.png)

* Bước 3: Nhấn nút sao chép hoặc di chuyển

![Hình ảnh chọn thư mục đích muốn sao chép hoặc di chuyển](https://github.com/Tuyen02/wiki_img/blob/main/copy_ok.png)

Nếu trong thư mục đích đã có tệp:

TH1: Nếu nội dung của tệp có khác so với nội dung tệp trong thư mục đích thì thư tệp mới sẽ ghi đè tệp cũ và tệp cũ sẽ bị loại bỏ khỏi hệ thống.

![Hình ảnh chọn thư mục đích muốn sao chép hoặc di chuyển](https://github.com/Tuyen02/wiki_img/blob/main/copy%20ghi%20de.png)

TH2: Nếu người dùng chọn thư mục đích trùng với địa chỉ hiện tại của tệp

![file_ton_tai](https://github.com/Tuyen02/wiki_img/blob/main/copy%20false.png)

### f.	Chức năng tìm kiếm tệp 

Chức năng cho phép bạn tìm kiếm theo tên và thể loại mà bạn muốn tìm kiếm: 

Bước 1: Nhập từ khóa tên folde/tệp cần tìm -> chọn thể loại (Tất cả / Thư mục /Tệp )

Bước 2: Nhấn **Tìm kiếm**

![Hình ảnh chọn dữ liệu tìm kiếm](https://github.com/Tuyen02/wiki_img/blob/main/tim%20kiem.png)

Kết quả trả về sẽ được hiển thị ra màn hình như trên. 

### g. Chức năng Upload tệp 

Chức năng cho phép người dùng tải các tệp có sẵn trong máy

Cách hoạt động:

* Bước 1: Kích nút **Tải lên**

![upload](https://github.com/Tuyen02/wiki_img/blob/main/upload.png)

* Bước 2: Chọn tệp cần upload -> Nhấn mở -> Tệp sẽ được thêm và hiển thị ra màn hình

![Hình ảnh chọn file để upload](https://github.com/Tuyen02/wiki_img/blob/main/upload_ok.png)

**Lưu ý:** một số loại tệp không được phép upload như: .js, .xml, .json, ...

### h. Chức năng phân quyền

Chức năng này cho phép admin thay đổi quyền sử dụng tệp với từng đối tượng. 

Các đối tượng ở đây sẽ là : admin, nhóm người dùng và nhóm khác với các mức quyền tương ứng: 

* Mức 1 - Không xem, không sửa.

* Mức 2 - Có thể xem nhưng không sửa.

* Mức 3 - Có tất cả các quyền như xem, sửa, xóa, upload,.... 

Admin sẽ có quyền mặc định ở mức 3 (Xem, sửa, xóa,...). 

Cách hoạt động: 

Bước 1: Click nút thay đổi quyền

![Hình ảnh chọn chức năng phân quyền](https://github.com/Tuyen02/wiki_img/blob/main/phan%20quyen%20btn.png)

Bước 2: Chọn selectbox lựa chọn quyền tương ứng 

![chon selectbox](https://github.com/Tuyen02/wiki_img/blob/main/chon%20selectbox.png)

Bước 3: Nhấn **Lưu** để cập nhật.

![ket qua](https://github.com/Tuyen02/wiki_img/blob/main/phan%20quyen%20ok.png)

Giải thích hình trên

 * Với nhóm người dùng thì sẽ chỉ cho phép hiển thị những tệp có quyền ở mức 3 (Cho phép xem và chỉnh sửa): cho phép xem cũng như chỉnh sửa nội dung tệp. 

* Với nhóm khác thì đang có quyền ở mức 1 không xem, không sửa tức là tệp này sẽ không hiển thị với nhóm người dùng khác này

Tương tự như chức năng sửa nội dung thì nếu không có thay đổi gì mà nhấn lưu thì hệ thống sẽ thông báo "Không có thay đổi"

![khong thay doi](https://github.com/Tuyen02/wiki_img/blob/main/phan%20quyen%20ko%20thay%20doi.png)

### j. Chức năng download

Chức năng này cho phép bạn tải tệp/thư mục từ hệ thống về máy.

Cách hoạt động: 

*  Bước 1: Click vào icon download tương ứng với tệp muốn tải xuống.

![Hình ảnh chọn chức năng tải xuống](https://github.com/Tuyen02/wiki_img/blob/main/download%20btn.png)

Kết quả tải xuống sẽ được hiển thị tương ứng ở góc trái trên trình duyệt:

![down ok](https://github.com/Tuyen02/wiki_img/blob/main/download%20ok.png)

Nếu người dùng tải xuống thư mục thì thư mục đó sẽ được gói trong 1 tệp nén trùng tên. Để sử dụng thì hãy giải nén tệp đó để sử dụng thư mục cần tải xuống
 
### k. Chức năng nén và giải nén

Chức năng này cho phép tạo tệp nén các tệp/thư mục cần thiết.

Cách hoạt động: 

* Bước 1: Click chọn checkbox các tệp cần nén và click vào nút nén

![Hình ảnh chọn tệp /thư mục và chọn chức năng nén](https://github.com/Tuyen02/wiki_img/blob/main/nen%20btn.png)

Nếu không chọn checkbox thì hệ thống sẽ báo lỗi: 

![check_box](https://github.com/Tuyen02/Wiki_imgs/blob/main/checkbox_nen.png)

Hệ thống sẽ hiển thị modal nén: 

![modal nen](https://github.com/Tuyen02/wiki_img/blob/main/modal%20nen%20ok.png)

* Bước 2: Nhập tên tệp nén

Nếu nhập tên tệp nén đã có thì hệ thống sẽ báo trùng tên và gợi ý tên mới như phần tạo mới

![nen trung ten](https://github.com/Tuyen02/wiki_img/blob/main/modal%20nen%20trung%20ten.png)

Kết quả nén sẽ được hiển thị ra màn hình .

* Bước 3: Click vào xem nội dung tệp nén và nhấn nút giải nén nếu cần. Hệ thống sẽ thông báo trạng thái giải nén và chuyển về màn hình chính nếu giải nén thành công

![giai nen side](https://github.com/Tuyen02/wiki_img/blob/main/giai%20nen%20slide.png)

Hệ thống sẽ thông báo kết quả nén và chuyển về màn hình chính với kết quả như sau nếu thành công: 

![giai nen ok](https://github.com/Tuyen02/wiki_img/blob/main/ket%20qua%20sau%20khi%20giai%20nen.png)

## 3. Hướng dẫn sử dụng admin site

### a. Cấu hình module

Để cấu hình module bạn cần truy cập trang quản trị và chọn Module FileServer như hình sau rồi chọn mục  **Cấu hình**. Các thao tác như sau:

![cấu hình](https://github.com/Tuyen02/wiki_img/blob/main/cau%20hinh%20side.png)

1. Cấu hình Elasticsearch

Đầu tiên bạn phải cài đặt Elasticsearch và chạy Elasticsearch

Bạn có thể tham khảo cách cài đặt sau: [Hướng dẫn cài đặt Elasticsearch](https://viblo.asia/p/series-elasticsearch-huong-dan-cai-dat-elasticsearch-tren-windows-10-3P0lPmBp5ox)

Sau đó ở trang quản trị

* Bước 1: Tích chọn checkbox

* Bước 2: Điền thông tin cấu hình Elasticsearch bao gồm: địa chỉ, cổng, tài khoản và mật khẩu Elasticsearch

* Bước 3: Nhấn **Lưu** để cấu hình Elasticsearch

![cấu hình](https://github.com/Tuyen02/wiki_img/blob/main/cau%20hinh%20elastic.png)

Sau khi cấu hình thành công hệ thống sẽ thông báo kết quả như trên hình

2. Đồng bộ hóa dữ liệu giữa cơ sở dữ liệu và Elasticsearch 

**Lưu ý:** Để đồng bộ dữ liệu bạn cần hoàn thành bước 2 trước khi thự hiện.

* Bước 1: Nhấn nút đồng bộ dữ liệu.

* Bước 2: Hệ thống hiển thị thông báo có muốn đồng bộ hay không nhấn **Có**

![đồng bộ](https://github.com/Tuyen02/wiki_img/blob/main/dong%20bo%20du%20lieu.png) 

### b. Chức năng cấp quyền truy cập

* Bước 1: Truy cập trang quản trị sau đó chọn **FileServer** ở menu phía bên trái 

![Hình ảnh giao diện admin](https://github.com/Tuyen02/wiki_img/blob/main/chon%20nhom%20nguoi%20dung.png)

* Bước 2: Chọn nhóm người và nhấn **Xác nhận** để thay đổi nhóm người có quyền có quyền truy cập.

Các nhóm người dùng được cấp quyền ở đây tương ứng sẽ là các user thuộc các nhóm tương ứng trong checkbox để khi bạn cài đặt phân quyền thì nhóm người nãy sẽ có các quyền chỉnh sửa tương ứng. Ví dụ: bạn đang có 1 tài khoản thuộc nhóm "Lập trình viên". Khi bạn đăng nhập vào hệ thống và muốn tương tác với các thư mục/ tệp trong module Fileserver thì bạn phải liên hệ với Admin để cấp quyền cho nhóm "Lập trình viên" của bạn. 

Bạn có thể thêm nhóm người bằng cách sử dụng module **Tài khoản** và chọn mục **Nhóm thành viên** theo hướng dẫn [sau](https://wiki.nukeviet.vn/nukeviet4:admin:users#nhom_thanh_vien)

### c. Chức năng export dữ liệu

Cách xuất dữ liệu như sau: 

* Bước 1: Chọn danh mục **Fileserver** rồi chọn mục **Export** ở menu phía bên trái

![Xuất dữ liệu ra excel](https://github.com/Tuyen02/wiki_img/blob/main/xuat%20du%20lieu.png)

* Bước 2: Nhấn nút **Xuất file** để tải dữ liệu xuống. File dữ liệu sẽ là file excel và có dạng như sau: 

![export_ok](https://github.com/Tuyen02/wiki_img/blob/main/xuat%20file%20ok.png)

### d. Chức năng import dữ liệu

* Bước 1: Chọn danh mục **Fileserver** rồi chọn mục **Import** ở menu phía bên trái

* Bước 2: Chuẩn bị dữ liệu theo đúng yêu cầu theo lưu ý phía dưới. Bạn có thể nhấn vào link file mẫu để tham khảo

* Bước 3: Nhấn nút **Choose File** rồi chọn tệp cần import lên hệ thống

![Import dữ liệu](https://github.com/Tuyen02/wiki_img/blob/main/import%20file.png)

Kết quả sẽ import sẽ được thông báo ra màn hình

### e. Chức năng xem lịch sử xóa tệp 

Truy cập trang quản trị sau đó chọn **FileServer** rồi chọn mục **Thùng rác** ở menu phía bên trái 

![Giao diện thùng rác](https://github.com/Tuyen02/wiki_img/blob/main/thung%20rac.png)

Các chức năng:

1. Tìm kiếm các thư mục/tệp đã bị xóa

* Bước 1: Nhập từ khóa và loại cần tìm

* Bước 2: Nhấn nút **Tìm kiếm** 

![tim_kiem_rac](https://github.com/Tuyen02/wiki_img/blob/main/tim%20kiem%20rac.png)

2. Khôi phục các thư mục/tệp 

Bạn có thể chọn khôi phục 1 hay nhiều dòng dữ liệu theo cách sau: 

* Bước 1: Chọn check box và nhấn khôi phục hoặc chọn nút khôi phục màu xanh theo từng dòng

![khoi_phuc](https://github.com/Tuyen02/wiki_img/blob/main/khoi%20phuc.png)

* Bước 2: Xác nhận đồng ý khôi phục 

![xac_nhan](https://github.com/Tuyen02/wiki_img/blob/main/xac%20nhan%20khoi%20phuc.png)

Hệ thống sẽ hiển thị thông báo kết quả khôi phục:

![restore_ok](https://github.com/Tuyen02/wiki_img/blob/main/khoi%20phcu%20thanh%20cong.png)

3. Xóa rác hệ thống

Bạn có thể chọn xóa 1 hay nhiều dòng dữ liệu theo cách sau: 

* Bước 1: Chọn check box và nhấn biểu tượng thùng rác hoặc chọn nút xóa màu đỏ theo từng dòng

![xoa_rac](https://github.com/Tuyen02/wiki_img/blob/main/xoa%20rac%20ok.png)

* Bước 2: Xác nhận đồng ý xóa 

![xac_nhan](https://github.com/Tuyen02/wiki_img/blob/main/xac%20nhan%20xoa.png)

Hệ thống sẽ hiển thị thông báo kết quả xóa:

![delete_ok](https://github.com/Tuyen02/wiki_img/blob/main/xoa%20rac%20ok.png)

**Lưu ý:** Các thư mục/tệp lưu trữ trong thùng rác quá 30 ngày sẽ bị xóa khỏi hệ thống

