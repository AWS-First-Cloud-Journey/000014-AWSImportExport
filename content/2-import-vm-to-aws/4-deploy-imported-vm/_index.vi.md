---
title : "Triển khai máy EC2 từ AMI"
date :  "`r Sys.Date()`" 
weight : 4
chapter : false
pre : " <b> 2.4 </b> "
---


#### Triển khai máy EC2 từ AMI

Dưới đây là hướng dẫn chi tiết để triển khai máy ảo từ AMI vừa được import:

1. Truy cập vào **EC2 Management Console**.

2. Trong thanh điều hướng, chọn mục **AMIs**.

3. Tìm và chọn AMI mà bạn vừa import từ máy ảo (ví dụ: `import-ami-08a9efac866dfcb04`) và sau đó bấm vào nút **Launch**.

   ![VMWare Workstation](/images/6/0001.png?featherlight=false&width=90pc)

4. **Tên (Name)**: Nhập tên cho máy ảo, ví dụ: **Import-Server**.

   ![VMWare Workstation](/images/6/0002.png?featherlight=false&width=90pc)

5. **AMI**: Giữ nguyên tùy chọn mặc định cho AMI.

   ![VMWare Workstation](/images/6/0003.png?featherlight=false&width=90pc)

6. **Loại instance (Instance Type)**: Giữ nguyên loại instance mà bạn đã chọn và chọn **Tạo cặp khóa mới (Create new key pair)**.

   ![VMWare Workstation](/images/6/0004.png?featherlight=false&width=90pc)

7. **Tên cặp khóa (Key Pair Name)**: Nhập thông tin cho cặp khóa và chọn **Tạo cặp khóa (Create key pair)**.

   ![VMWare Workstation](/images/6/0005.png?featherlight=false&width=90pc)

8. **Thiết lập mạng (Network Settings)**: Giữ nguyên thiết lập mạng mặc định.

   ![VMWare Workstation](/images/6/0006.png?featherlight=false&width=90pc)

9. Chọn **Xem tất cả các instance (View all instances)**.

   ![VMWare Workstation](/images/6/0007.png?featherlight=false&width=90pc)

10. Kiểm tra và xác nhận thông tin về instance bạn vừa tạo.

   ![VMWare Workstation](/images/6/0008.png?featherlight=false&width=90pc)

11. Thực hiện kết nối SSH vào instance.

   ![VMWare Workstation](/images/6/0009.png?featherlight=false&width=90pc)

12. Chọn **SSH** để lấy thông tin cần thiết.

   ![VMWare Workstation](/images/6/00010.png?featherlight=false&width=90pc)

13. Hoàn tất việc cung cấp thông tin SSH.

   ![VMWare Workstation](/images/6/00011.png?featherlight=false&width=90pc)

14. Nhập mật khẩu để hoàn tất quá trình kết nối SSH.

   ![VMWare Workstation](/images/6/00012.png?featherlight=false&width=90pc)

15. Sau khi kết nối SSH thành công, bạn đã hoàn tất việc triển khai máy ảo từ AMI và có thể kiểm tra tính khả dụng bằng cách thực hiện lệnh ping.

   ![VMWare Workstation](/images/6/00014.png?featherlight=false&width=90pc)


