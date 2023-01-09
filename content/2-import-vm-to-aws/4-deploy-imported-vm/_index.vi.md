---
title : "Triển khai Instance từ AMI"
date :  "`r Sys.Date()`" 
weight : 4
chapter : false
pre : " <b> 2.4 </b> "
---


#### Khởi tạo máy EC2 từ AMI

Để tiến hành triển khai máy ảo từ AMI vừa import, chúng ta thực hiện các bước sau:

1. Để tiến hành triển khai máy ảo từ AMI vừa import, chúng ta thực hiện các bước sau:

   - Truy cập vào EC2 Management console.
   - Ở thanh điều hướng, chọn AMIs.
   - Chọn AMI vừa được bạn import từ máy ảo (VD: import-ami-08a9efac866dfcb04). Sau đó chọn Launch.

![ VMWare Workstation](/images/6/0001.png?featherlight=false&width=90pc)

2. **Name**, nhập **Import-Server**

![ VMWare Workstation](/images/6/0002.png?featherlight=false&width=90pc)

3. Giữ mặc định AMI.

![ VMWare Workstation](/images/6/0003.png?featherlight=false&width=90pc)

4. Giữ nguyên **Instance type** và chọn **Create new key pair**

![ VMWare Workstation](/images/6/0004.png?featherlight=false&width=90pc)

5. Đièn thông tin key pair và chọn **Create key pair**

![ VMWare Workstation](/images/6/0005.png?featherlight=false&width=90pc)

6. Để mặc định **Network settings**

![ VMWare Workstation](/images/6/0006.png?featherlight=false&width=90pc)

7. Chọn **View all instances**

![ VMWare Workstation](/images/6/0007.png?featherlight=false&width=90pc)

8. Kiểm tra instance đã tạo.

![ VMWare Workstation](/images/6/0008.png?featherlight=false&width=90pc)

9. Thực hiện SSH vào instance.

![ VMWare Workstation](/images/6/0009.png?featherlight=false&width=90pc)

10. Chọn **SSH**

![ VMWare Workstation](/images/6/00010.png?featherlight=false&width=90pc)

11. Hoàn thành thông tin SSH.

![ VMWare Workstation](/images/6/00011.png?featherlight=false&width=90pc)

12. Nhập password.

![ VMWare Workstation](/images/6/00012.png?featherlight=false&width=90pc)

13. Hoàn thành SSH.

![ VMWare Workstation](/images/6/00013.png?featherlight=false&width=90pc)

14. Kiểm tra ping thử.

![ VMWare Workstation](/images/6/00014.png?featherlight=false&width=90pc)

