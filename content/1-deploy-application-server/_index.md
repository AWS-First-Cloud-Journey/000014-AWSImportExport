+++
title = "Chuẩn bị máy ảo"
date = 2020
weight = 1
chapter = false
pre = "<b>1. </b>"
+++

#### Tổng quan

Ở bước này, bạn sẽ thực hiện khởi tạo một máy ảo trên môi trường ảo hóa on-prem của bạn. Máy ảo mà sẽ khởi tạo là **Ubuntu 16.04.6 Desktop**.

**Nội dung:**
- [1.1. Chuẩn bị máy ảo tại môi trường ảo hóa Hyper-V](#11-chuẩn-bị-máy-ảo-tại-môi-trường-ảo-hóa-hyper-v)
- [1.2. Chuẩn bị máy ảo tại môi trường ảo hóa VMWare Workstation](#12-chuẩn-bị-máy-ảo-tại-môi-trường-ảo-hóa-vmware-workstation)
 
Trong khuôn khổ bài thực hành, bạn sẽ triển khai máy ảo tại môi trường ảo hóa **Hyper-V** hoặc **VMWare Workstation** ở on-premise.

#### 1.1. Chuẩn bị máy ảo tại môi trường ảo hóa Hyper-V
{{% notice note %}}
**Hyper-V** là công nghệ ảo hóa dành riêng cho các máy chủ sử dụng hệ điều hành Windows. Bạn chỉ có quyền truy cập vào công nghệ này nếu máy tính của bạn sử dụng **Windows 10** với các phiên bản *Enterprise*, *Professional*, hay *Education*. Nếu không, bạn sẽ không thể sử dụng được Hyper-V và nên sử dụng VMWare Workstation cho xuyên suốt bài thực hành này.
{{% /notice %}}
1. Cài đặt Hyper-V theo chỉ dẫn ở [Install Hyper-V on Windows 10](https://docs.microsoft.com/en-us/virtualization/hyper-v-on-windows/quick-start/enable-hyper-v).
2. Truy cập vào Hyper-V, chọn **New**, chọn **Virtual Machine**
![HyperV](../../../images/1/hyper1.png?width=90pc)
3. Tại **Before you begin** chọn **Next**
![HyperV](../../../images/1/hyper2.png?width=90pc)
4. Đặt tên cho máy ảo, ở đây đặt **Ubuntu**. Tại **Location**, chọn thư mục lưu trữ cho bài lab này.
![HyperV](../../../images/1/hyper3.png?width=90pc)
5. Tại bước **Specify Generation**, chọn **Generation 1**
6. Tại bước **Assign Memory**, đặt thông số Ram phù hợp với nhu cầu
7. Tại bước **Configure Networking**, chọn **Default Switch**
8. Tại bước **Connect Virtual Hard Disk**, chọn **Size** là 20GB.
9. Tại bước **Installation Options**, chọn tới **Image file (.iso)** của **Ubuntu 16.04.6 Desktop**. Bạn có thể tải file này ở [trang Ubuntu Releases](https://releases.ubuntu.com/16.04/)
10.  Ta có tổng hợp thông tin cấu hình như sau:
![HyperV](../../../images/1/hyper4.png?width=90pc)
11. Chọn **Finish** để hoàn tất
12. Trong quá trình cài đặt máy ảo Ubuntu, đặt tên người dùng là **awsstudent**
13. Sau khi quá trình cài đặt và cấu hình hoàn tất, bạn cần cài đặt **OpenSSH Server** trên máy ảo vừa được tạo để kết nối SSH tới máy ảo này bằng các câu lệnh sau:
    ```
    sudo apt install openssh-server
    sudo systemctl start ssh
    sudo systemctl enable ssh
    ```

#### 1.2. Chuẩn bị máy ảo tại môi trường ảo hóa VMWare Workstation
{{% notice note %}}
Để thực hiện được bước này, bạn cần cài đặt **VMWare Workstation Pro**. Tuy ứng dụng có tính phí, nhưng bạn sẽ được phép sử dụng miễn phí trong vòng 30 ngày đầu tiên.
{{% /notice %}}
1. Cài đặt VMWare Workstation Pro tại [Download WMWare Workstation Pro](https://www.vmware.com/products/workstation-pro/workstation-pro-evaluation.html).
1. Truy cập vào VMWare Workstation, chọn **File**, chọn **New Virtual Machine**
![VMWare](../../../images/1/vm1.png?width=90pc)
2. Tại **Welcome to the New Virtual Machine Wizard**, chọn **Typical (recommended)**
![VMWare](../../../images/1/vm2.png?width=90pc)
3. Tại **Guest Operating System Installation**, chọn tới **Image file (.iso)** của **Ubuntu 16.04.6 Desktop**. Bạn có thể tải file này ở [trang Ubuntu Releases](https://releases.ubuntu.com/16.04/)
![VMWare](../../../images/1/vm3.png?width=90pc)
4. Tại **Easy Install Information** điền Username là **awsstudent** và nhập mật khẩu
![VMWare](../../../images/1/vm4.png?width=90pc)
5. Tại **Name the Virtual Machine** đặt tên máy ảo là **Ubuntu**
6. Tại **Specify Disk Capacity** nhập 20GB
7. Xem lại các thông số và chọn **Finish** để tiến hành cài đặt
![VMWare](../../../images/1/vm5.png?width=90pc)
8. Sau khi quá trình cài đặt và cấu hình hoàn tất, bạn cài đặt OpenSSH Server để kết nối SSH tới máy ảo này bằng các câu lệnh sau:
    ```
    sudo apt install openssh-server
    sudo systemctl start ssh
    sudo systemctl enable ssh
    ```