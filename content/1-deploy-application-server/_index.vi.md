---
title : "Chuẩn bị máy ảo"
date :  "`r Sys.Date()`" 
weight : 1 
chapter : false
pre : " <b> 1. </b> "
---

#### Tổng quan

Ở bước này, bạn sẽ thực hiện khởi tạo một máy ảo trên môi trường ảo hóa on-prem của bạn. Máy ảo mà sẽ khởi tạo là **Ubuntu  Desktop**.
 
Trong khuôn khổ bài thực hành, bạn sẽ triển khai máy ảo tại môi trường ảo hóa **VMWare Workstation** ở on-premise.

#### Chuẩn bị máy ảo tại môi trường ảo hóa VMWare Workstation

{{% notice note %}}
Để thực hiện được bước này, bạn cần cài đặt **VMWare Workstation Pro**. Tuy ứng dụng có tính phí, nhưng bạn sẽ được phép sử dụng miễn phí trong vòng 30 ngày đầu tiên.
{{% /notice %}}

1. Cài đặt VMWare Workstation Pro tại [Download WMWare Workstation Pro](https://www.vmware.com/products/workstation-pro/workstation-pro-evaluation.html).

2. Tải hệ điều hành [Ubuntu](https://ubuntu.com/download/desktop)


3. Truy cập vào VMWare Workstation, chọn **Create a New Virtual Machine**

![ VMWare Workstation](/images/2/0001.png?featherlight=false&width=90pc)

4. Tại **Welcome to the New Virtual Machine WWizard**, chọn **Typical (recommended)**

![ VMWare Workstation](/images/2/0002.png?featherlight=false&width=90pc)

5. Tại **Guest Operating System Insstallation**, chọn tới **Image file (.iso)** của Ubuntu bản mới nhất dành cho Desktop. Bạn có thể tải file này ở trang [Ubuntu Release](https://ubuntu.com/download/desktop)

![ VMWare Workstation](/images/2/0003.png?featherlight=false&width=90pc)

6. Tại **Easy Install Innformation** điền **Username** là **awsstudent** và nhập **mật khẩu**.

![ VMWare Workstation](/images/2/0004.png?featherlight=false&width=90pc)

7. Tại **Name the Virtual MMachine** đặt tên máy ảo là **Ubuntu**

![ VMWare Workstation](/images/2/0005.png?featherlight=false&width=90pc)

8. Tại **Specify Disk CCapacity** nhập **20GB**

![ VMWare Workstation](/images/2/0006.png?featherlight=false&width=90pc)

9. Xem lại các thông số và chọn Finish để tiến hành cài đặt.

![ VMWare Workstation](/images/2/0007.png?featherlight=false&width=90pc)

10. Hoàn thành các phần cài đặt **Ubuntu** trong VMware.

![ VMWare Workstation](/images/2/0008.png?featherlight=false&width=90pc)

11. Cấu hình user.

![ VMWare Workstation](/images/2/0009.png?featherlight=false&width=90pc)

12. Sau khi quá trình cài đặt và cấu hình hoàn tất, bạn cài đặt OpenSSH Server để kết nối SSH tới máy ảo này bằng các câu lệnh sau:

```
sudo apt install openssh-server
sudo systemctl start ssh
sudo systemctl enable ssh
```

![ VMWare Workstation](/images/2/00010.png?featherlight=false&width=90pc)

![ VMWare Workstation](/images/2/00011.png?featherlight=false&width=90pc)

![ VMWare Workstation](/images/2/00012.png?featherlight=false&width=90pc)

