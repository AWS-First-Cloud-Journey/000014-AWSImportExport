+++
title = "Chuẩn bị máy ảo"
date = 2020
weight = 1
chapter = false
pre = "<b>1. </b>"
+++

Ở bài thực hành này, chúng ta sẽ thực hiện việc import và export các máy ảo giữa môi trường ảo hóa on-premise và nền tảng AWS. Máy ảo được sử dụng là Ubuntu 16.04.6 Desktop 

**Nội dụng:**
- [1.1. Chuẩn bị máy ảo tại môi trường ảo hóa Hyper-V](#11-chuẩn-bị-máy-ảo-tại-môi-trường-ảo-hóa-hyper-v)
- [1.2. Chuẩn bị máy ảo tại môi trường ảo hóa VMWare Workstation](#12-chuẩn-bị-máy-ảo-tại-môi-trường-ảo-hóa-vmware-workstation)
 
Trong khuôn khổ bài thực hành, chúng ta sẽ triển khai máy ảo tại môi trường ảo hóa Hyper-V và VMWare Workstation ở on-premise.

#### 1.1. Chuẩn bị máy ảo tại môi trường ảo hóa Hyper-V
1. Truy cập Hyper-V, chọn **New**, chọn **Virtual Machine**
![HyperV](../../../images/1/hyper1.png?width=90pc)
2. Tại **Before you begin** chọn **Next**
![HyperV](../../../images/1/hyper2.png?width=90pc)
3. Đặt tên cho máy ảo, ở đây đặt **Ubuntu**
![HyperV](../../../images/1/hyper3.png?width=90pc)
4. Tại **Specify Generation** chọn **Generation 1**
5. Tại **Assign Memory** đặt thông số Ram phù hợp với nhu cầu
6. Tại **Configure Networking** chọn **Default Switch**
7. Tại **Connect Virtual Hard Disk** chọn **Size** là 20GB.
8. Tại **Installation Options** chọn tới **Image file (.iso)** của Ubuntu 16.04.6 Desktop.
9.  Ta có tổng hợp thông tin cấu hình như sau:
![HyperV](../../../images/1/hyper4.png?width=90pc)
10. Chọn **Finish** để hoàn tất
11. Trong quá trình cài đặt máy ảo Ubuntu, đặt tên người dùng là **awsstudent**
12. Sau khi quá trình cài đặt và cấu hình hoàn tất, chúng ta cài đặt OpenSSH Server để kết nối SSH tới máy ảo này bằng các câu lệnh sau:
```
sudo apt install openssh-server
sudo systemctl start ssh
sudo systemctl enable ssh
```

#### 1.2. Chuẩn bị máy ảo tại môi trường ảo hóa VMWare Workstation

1. Truy cập VMWare Workstation, chọn **File**, chọn **New Virtual Machine**
![VMWare](../../../images/1/vm1.png?width=90pc)
2. Tại **Welcome to the New Virtual Machine Wizard** chọn **Typical (recommended)**
![VMWare](../../../images/1/vm2.png?width=90pc)
3. Tại **Guest Operating System Installation** chọn tới file iso Ubuntu 16.04.6 Desktop
![VMWare](../../../images/1/vm3.png?width=90pc)
4. Tại **Easy Install Information** điền Username là **awsstudent** và nhập mật khẩu
![VMWare](../../../images/1/vm4.png?width=90pc)
5. Tại **Name the Virtual Machine** đặt tên máy ảo là **Ubuntu**
6. Tại **Specify Disk Capacity** nhập 20GB
7. Xem lại các thông số và chọn **Finish** để tiến hành cài đặt
![VMWare](../../../images/1/vm5.png?width=90pc)
8. Sau khi quá trình cài đặt và cấu hình hoàn tất, chúng ta cài đặt OpenSSH Server để kết nối SSH tới máy ảo này bằng các câu lệnh sau:
```
sudo apt install openssh-server
sudo systemctl start ssh
sudo systemctl enable ssh
```