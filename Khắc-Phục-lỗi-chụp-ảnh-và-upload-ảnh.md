# Một một lỗi thường gặp:
1. Nhấn vào khung chụp ảnh sau đó chụp ảnh nhưng ảnh không hiện thị trong khung chụp ảnh.
2. Nhấn vào khung chụp ảnh văng ứng dụng.
3. Upload sau báo lỗi không thể update.

# Cách khắc phục:
+ khắc phục **mục 1**: Ứng dụng chưa được cấp quyền truy cập bộ nhớ (read/write) vì vậy cần cấp quyền để ứng dụng hoạt động [hướng dẫn](https://github.com/MobileTeamSU12/SU12_DOCCUMENT_TUTORIAL/wiki/Kh%E1%BA%AFc-Ph%E1%BB%A5c-l%E1%BB%97i-ch%E1%BB%A5p-%E1%BA%A3nh-v%C3%A0-upload-%E1%BA%A3nh#1c%E1%BA%A5p-quy%E1%BB%81n-s%E1%BB%AD-d%E1%BB%A5ng-khi-s%E1%BB%AD-d%E1%BB%A5ng-app) .
+ khắc phục **mục 2**: Ứng dụng chưa được cấp quyền truy cập camera vì vậy cần cấp quyền để ứng dụng hoạt động [hướng dẫn](https://github.com/MobileTeamSU12/SU12_DOCCUMENT_TUTORIAL/wiki/Kh%E1%BA%AFc-Ph%E1%BB%A5c-l%E1%BB%97i-ch%E1%BB%A5p-%E1%BA%A3nh-v%C3%A0-upload-%E1%BA%A3nh#1c%E1%BA%A5p-quy%E1%BB%81n-s%E1%BB%AD-d%E1%BB%A5ng-khi-s%E1%BB%AD-d%E1%BB%A5ng-app) .
+ khắc phục **mục 3**: Ảnh khi chụp để upload sau đã bị xóa vì vậy cần xóa ca bảo trì hoặc checklist... upload sau và thao tác thực hiện lại và upload trực tiếp.

# I.	Các bước cấp quyền sử dụng app MobiMap:
## 1.	Cấp quyền sử dụng khi sử dụng app:
-	B1: mở app lần đầu -> hiển thị các dialog cấp quyền sử dụng app MobiMap. NSD thao tác các bước như ảnh bên dưới. Sau khi thực hiện xong các bước -> app được cấp quyền sử dụng và các lần sử dụng tiếp theo không cần cấp quyền lại -> Chuyển sang B2.
 ![](https://user-images.githubusercontent.com/77382687/153113605-10174c51-8e77-4da0-b57e-3826a43d991d.png)
•	TH NSD chọn Chỉ lần này -> app được cấp quyền sử dụng cho lần hiện tại. Sau đó, những lần sử dụng app tiếp theo sẽ hiển thị lại các dialog tại B1 -> Chuyển sang B2.
•	TH chọn Từ chối: app sẽ không được cấp quyền. Xem mục 2. Từ chối cấp quyền.
-	B2: sau khi gán quyền tại B1 -> hiển thị màn hình Quyền truy cập vào mọi tệp, NSD chọn item Mobimap -> gạt chọn Cho phép truy cập để quản lý tất cả tệp -> hoàn tất cấp quyền sử dụng cho app mobimap.
 ![](https://user-images.githubusercontent.com/77382687/153113611-6862099b-e055-4bcd-be81-2fef8fe01898.png)
## 2.	Từ chối cấp quyền: 
-	B1: hiện thị dialog Cài đặt quyền truy cập. Click button Cancel -> từ chối cấp lại quyền còn thiếu -> sẽ không sử dụng được app Mobimap.
 ![](https://user-images.githubusercontent.com/77382687/153113613-462dff5c-4425-456f-b348-24b1795b303c.png)
-	B2: click OK -> hiển thị màn hình Thông tin ứng dụng. Chọn Quyền -> hiển thị màn hình Quyền ứng dụng. Màn hình hiển thị thông tin các quyền đã cấp và chưa được cấp của ứng dụng MobiMap.
 ![](https://user-images.githubusercontent.com/77382687/153113616-4892c97a-e2e7-4447-94c7-ad428c732fe3.png)
-	B3: chọn mục Tệp và nội dụng nghe nhìn -> hiển thị màn hình Quyền Tệp và nội dung nghe nhìn, NSD tick chọn option Cho phép quản lý tất cả các tệp. Click icon back về màn hình Quyền ứng dụng.
 ![](https://user-images.githubusercontent.com/77382687/153113619-a6e0e5c5-4370-473b-9dba-ae50d2febf39.png)
-	B4: chọn mục: Máy ảnh -> hiển thị Quyền Máy ảnh, NSD tick chọn option Chỉ cho phép khi dùng ứng dụng. Click icon back, quay về màn hình Quyền ứng dụng
 ![](https://user-images.githubusercontent.com/77382687/153113620-ead627df-ed17-4fdb-a0f6-7adb6e5642b5.png)
-	B5: chọn mục: Điện thoại -> hiển thị Quyền Điện thoại, NSD tick chọn option Cho phép. Click icon back, quay về màn hình Quyền ứng dụng
 ![](https://user-images.githubusercontent.com/77382687/153113624-7922f40b-9c08-4633-b9f3-8576758ee759.png)
-	B6: chọn mục: Vị trí -> hiển thị Quyền vị trí, NSD tick chọn option Luôn cho phép. Click icon back, quay về màn hình Quyền ứng dụng
 ![](https://user-images.githubusercontent.com/77382687/153113625-92ead174-c462-4cd8-994b-120d2354faf6.png)
 	Lưu ý: Nếu không cấp đủ quyền cho ứng dụng thì sẽ không thể sử dụng app MobiMap cho đến khi người dùng cấp đầy đủ các quyền cần thiết.

## 3.	Kiểm tra quyền đã cấp cho ứng dụng: NSD có thể xem và kiểm tra lại các quyền của ứng dụng bằng cách:
-	B1. Vào mục Cài đặt, chọn Ứng dụng và thông báo -> hiển thị màn hình chi tiết.
-	B2. Chọn Xem tất cả <n> ứng dụng (n: số lượng các ứng dụng cài trong máy)
 ![](https://user-images.githubusercontent.com/77382687/153113627-1bd8186b-7b90-4783-91ac-733b9ab12a63.png)
-	B3. Chọn MobiMap -> hiển thị màn hình Thông tin ứng dụng và NSD chọn mục Quyền. Thực hiện các thao tác như B2. của mục 2.
![](https://user-images.githubusercontent.com/77382687/153113628-06e4559c-28cf-4280-b63a-dc0c608bd383.png)
 
## 4.	Kiểm tra quyền truy cập đặc biệt: 
-	B1. Vào mục Cài đặt, chọn Ứng dụng và thông báo -> hiển thị màn hình ứng dụng & thông báo. NSD chọn mục Nâng cao -> hiển thị danh sách.
-	B2. chọn mục Quyền truy cập đặc biệt  hiển thị màn hình Quyền truy cập đặc biệt.
-	B3. NSD chọn mục Quyền truy cập vào mọi tệp. Thực hiện các thao tác như B2. của mục 1.
![](https://user-images.githubusercontent.com/77382687/153113631-34eee190-cdb2-4450-91fb-d1cd22b1a1c5.png)
# II.	Hướng dẫn sử dụng chức năng User Report:
## A. Mục đích của chức năng
Chức năng user report này dành giúp cho người dùng có thể nhanh chóng ghi nhận lại các trường hợp lỗi và hỗ trợ cho ISC dễ dàng tái hiện lại các trường hợp lỗi để có thể xử lý một cách nhanh chóng và chính xác nhất
## B.Hướng dẫn sử dụng 
### 1. Report lỗi

B1. Click icon app  mobimap fcam trên thiết bị điện thoại -> Hiển thị MH Login

 ![](https://github.com/MobileTeamSU12/SU12_DOCCUMENT_TUTORIAL/blob/main/Doccument_Image_Tutorial/report_1.png)
 
B2. Click vào icon ![](https://github.com/MobileTeamSU12/SU12_DOCCUMENT_TUTORIAL/blob/main/Doccument_Image_Tutorial/report.PNG)  -> Hiển thị hiện các button thành phần để sử dụng dành cho chức năng user report gồm: 
+ ![](https://github.com/MobileTeamSU12/SU12_DOCCUMENT_TUTORIAL/blob/main/Doccument_Image_Tutorial/image_screen.PNG) : chụp màn hình lỗi 
+ ![](https://github.com/MobileTeamSU12/SU12_DOCCUMENT_TUTORIAL/blob/main/Doccument_Image_Tutorial/image_record.PNG) : quay video các trường hợp xảy ra lỗi 
+ ![](https://github.com/MobileTeamSU12/SU12_DOCCUMENT_TUTORIAL/blob/main/Doccument_Image_Tutorial/image_report.PNG) : mở dialog giúp user đóng góp các ý kiến dành cho trường hợp lỗi mà họ đang gặp phải 
+ ![](https://github.com/MobileTeamSU12/SU12_DOCCUMENT_TUTORIAL/blob/main/Doccument_Image_Tutorial/close_border.png) : button đóng. 

B3. Click icon  ![](https://github.com/MobileTeamSU12/SU12_DOCCUMENT_TUTORIAL/blob/main/Doccument_Image_Tutorial/close_border.png) -> ẩn ds các button các button thành phần để sử dụng dành cho chức năng user report

 ![](https://github.com/MobileTeamSU12/SU12_DOCCUMENT_TUTORIAL/blob/main/Doccument_Image_Tutorial/report_2.png)

### 2. Chụp ảnh màn hình lỗi: 

B1. Click vào icon  ![](https://github.com/MobileTeamSU12/SU12_DOCCUMENT_TUTORIAL/blob/main/Doccument_Image_Tutorial/image_screen.PNG)   để chụp lại ảnh màn hình hiện tại -> Ảnh vừa được chụp sẽ được hiện trên màn hình.
 
B2. Click vào icon ![](https://github.com/MobileTeamSU12/SU12_DOCCUMENT_TUTORIAL/blob/main/Doccument_Image_Tutorial/paster.PNG) ->  ảnh chụp màn hình vừa được chụp sẽ được thêm trực tiếp vào dialog đóng góp ý kiến của chức năng report. Ngược lại, click vào ![](https://github.com/MobileTeamSU12/SU12_DOCCUMENT_TUTORIAL/blob/main/Doccument_Image_Tutorial/close.png) -> hủy thêm hình ảnh vào dialog đóng góp ý kiến  của chức năng report.
 
 ![](https://github.com/MobileTeamSU12/SU12_DOCCUMENT_TUTORIAL/blob/main/Doccument_Image_Tutorial/report_3.png)

### 3. Quay phim màn hình

B1. Click vào icon   ![](https://github.com/MobileTeamSU12/SU12_DOCCUMENT_TUTORIAL/blob/main/Doccument_Image_Tutorial/image_record.PNG)  -> Xuất hiện một dialog yêu cầu cấp quyền để thực hiện quay màn hình

![](https://github.com/MobileTeamSU12/SU12_DOCCUMENT_TUTORIAL/blob/main/Doccument_Image_Tutorial/report_9.PNG)

B2. Click vào icon   ![](https://github.com/MobileTeamSU12/SU12_DOCCUMENT_TUTORIAL/blob/main/Doccument_Image_Tutorial/chophep.PNG)  để tiến hành quay phim lại các thao tác hiện tại của người dùng.
-> Clip vừa được quay sẽ được lưu trong bộ nhớ của thiết bị di động.

### 4. Dialog đóng góp ý kiến trường hợp lỗi

Click vào icon ![](https://github.com/MobileTeamSU12/SU12_DOCCUMENT_TUTORIAL/blob/main/Doccument_Image_Tutorial/image_report.PNG)  ->  sẽ xuất hiện một hiển thị dialog New Report để người dùng có thể nhập các trường hợp lỗi gặp phải trực tiếp vào đó để gửi về cho đội hỗ trợ.
+ Button ![](https://github.com/MobileTeamSU12/SU12_DOCCUMENT_TUTORIAL/blob/main/Doccument_Image_Tutorial/clear.PNG)  : refresh lại form report 
+ Button ![](https://github.com/MobileTeamSU12/SU12_DOCCUMENT_TUTORIAL/blob/main/Doccument_Image_Tutorial/add.PNG) : tiến hành gửi thông tin cần hỗ trợ trên form report lên server để ISC tiến hành xử lý 
+ Textbox ![](https://github.com/MobileTeamSU12/SU12_DOCCUMENT_TUTORIAL/blob/main/Doccument_Image_Tutorial/enter_title.PNG)  : đây là phần tiêu để của của form report
+ Textbox ![](https://github.com/MobileTeamSU12/SU12_DOCCUMENT_TUTORIAL/blob/main/Doccument_Image_Tutorial/enter_descrip.PNG) :đây là phần chú thích của form report
+ icon ![](https://github.com/MobileTeamSU12/SU12_DOCCUMENT_TUTORIAL/blob/main/Doccument_Image_Tutorial/location.PNG) : cập nhật lại vị trí của người dùng lúc gặp lỗi
+ icon ![](https://github.com/MobileTeamSU12/SU12_DOCCUMENT_TUTORIAL/blob/main/Doccument_Image_Tutorial/log_api.PNG) : cập nhật lại 3 api vừa được sử dụng gần nhất
+ icon ![](https://github.com/MobileTeamSU12/SU12_DOCCUMENT_TUTORIAL/blob/main/Doccument_Image_Tutorial/add_image.PNG) :mở thư mục hình ảnh được lưu trong máy để người dùng chọn ảnh vào cho form report

 ![](https://github.com/MobileTeamSU12/SU12_DOCCUMENT_TUTORIAL/blob/main/Doccument_Image_Tutorial/report_5.PNG)

**Người dùng có thể add một trong các lựa chọn sau: 
Click vào icon ![](https://github.com/MobileTeamSU12/SU12_DOCCUMENT_TUTORIAL/blob/main/Doccument_Image_Tutorial/location.PNG)  thì có  để cung cấp vị trí hiện tại của mình khi gặp lỗi -> Hiển thị một icon location sẽ được add vào phần includes và icon ![](https://github.com/MobileTeamSU12/SU12_DOCCUMENT_TUTORIAL/blob/main/Doccument_Image_Tutorial/location.PNG)  sẽ được đổi sang màu xám . 

 ![](https://github.com/MobileTeamSU12/SU12_DOCCUMENT_TUTORIAL/blob/main/Doccument_Image_Tutorial/report_6.png)

 Click vào icon ![](https://github.com/MobileTeamSU12/SU12_DOCCUMENT_TUTORIAL/blob/main/Doccument_Image_Tutorial/log_api.PNG)  -> app sẽ tự động ghi nhận lại 3 API gần nhất trong quá trình sử dụng đến lúc gặp lỗi và icon  ![](https://github.com/MobileTeamSU12/SU12_DOCCUMENT_TUTORIAL/blob/main/Doccument_Image_Tutorial/log_api.PNG) sẽ được đổi sang màu xám.

 ![](https://github.com/MobileTeamSU12/SU12_DOCCUMENT_TUTORIAL/blob/main/Doccument_Image_Tutorial/report_7.png)	

Click vào icon ![](https://github.com/MobileTeamSU12/SU12_DOCCUMENT_TUTORIAL/blob/main/Doccument_Image_Tutorial/add_image.PNG)  -> hiển thị thư viện ảnh về trường hợp lỗi mà người dùng đã chụp trước đó được lưu ở bộ nhớ của thiết bị di động -> user chọn ảnh. Ngoài ra,  Click ảnh -> Phóng lớn hình ảnh. 

 ![](https://github.com/MobileTeamSU12/SU12_DOCCUMENT_TUTORIAL/blob/main/Doccument_Image_Tutorial/report_8.png)

Người dùng cũng có thể bỏ các lựa chọn như thêm hình, log api, vị trí vừa cung cấp bằng cách nhấn vào icon ![](https://github.com/MobileTeamSU12/SU12_DOCCUMENT_TUTORIAL/blob/main/Doccument_Image_Tutorial/close.png) . 


 
