---
title : "Chuẩn bị máy ảo"
date :  "`r Sys.Date()`" 
weight : 1 
chapter : false
pre : " <b> 1. </b> "
---


#### Tổng quan

Ở phần này, bạn sẽ thực hiện việc khởi tạo một máy ảo trên môi trường ảo hóa on-prem của bạn với hệ điều hành **Ubuntu Desktop**.

Trong hướng dẫn này, bạn sẽ triển khai máy ảo trên môi trường ảo hóa **VMWare Workstation** trên hạ tầng on-premise.

#### Chuẩn bị máy ảo trên môi trường ảo hóa VMWare Workstation

> **Lưu ý:** Để thực hiện bước này, bạn cần cài đặt **VMWare Workstation Pro**. Dù ứng dụng này có phí, bạn có thể sử dụng miễn phí trong 30 ngày đầu tiên.

1. Bắt đầu bằng việc cài đặt **VMWare Workstation Pro** từ [đây](https://www.vmware.com/products/workstation-pro/workstation-pro-evaluation.html).

2. Tiếp theo, tải hệ điều hành [Ubuntu](https://ubuntu.com/download/desktop).

3. Mở VMWare Workstation và chọn **Create a New Virtual Machine**.

    ![VMWare Workstation](/images/2/0001.png?featherlight=false&width=90pc)

4. Ở màn hình **Welcome to the New Virtual Machine Wizard**, chọn **Typical (recommended)**.

    ![VMWare Workstation](/images/2/0002.png?featherlight=false&width=90pc)

5. Tại màn hình **Guest Operating System Installation**, chọn **Image file (.iso)** của phiên bản mới nhất của Ubuntu dành cho Desktop. Bạn có thể tải tệp này từ [Ubuntu Releases](https://ubuntu.com/download/desktop).

    ![VMWare Workstation](/images/2/0003.png?featherlight=false&width=90pc)

6. Tại màn hình **Easy Install Information**, nhập **Username** là **awsstudent** và đặt **mật khẩu** tương ứng.

    ![VMWare Workstation](/images/2/0004.png?featherlight=false&width=90pc)

7. Đặt tên cho máy ảo tại màn hình **Name the Virtual Machine**, ví dụ: **Ubuntu**.

    ![VMWare Workstation](/images/2/0005.png?featherlight=false&width=90pc)

8. Thiết lập dung lượng ổ đĩa tại màn hình **Specify Disk Capacity**, nhập giá trị **20GB**.

    ![VMWare Workstation](/images/2/0006.png?featherlight=false&width=90pc)

9. Xem lại các thông số và chọn **Finish** để bắt đầu quá trình cài đặt.

    ![VMWare Workstation](/images/2/0007.png?featherlight=false&width=90pc)

10. Hoàn tất quá trình cài đặt hệ điều hành **Ubuntu** trên VMWare.

    ![VMWare Workstation](/images/2/0008.png?featherlight=false&width=90pc)

11. Thực hiện cấu hình cho người dùng.

    ![VMWare Workstation](/images/2/0009.png?featherlight=false&width=90pc)

12. Khi quá trình cài đặt và cấu hình hoàn tất, bạn cần cài đặt OpenSSH Server để có thể kết nối SSH tới máy ảo qua các lệnh sau:

    ```bash
    sudo apt install openssh-server
    sudo systemctl start ssh
    sudo systemctl enable ssh
    ```

    ![VMWare Workstation](/images/2/00010.png?featherlight=false&width=90pc)
    ![VMWare Workstation](/images/2/00011.png?featherlight=false&width=90pc)
    ![VMWare Workstation](/images/2/00012.png?featherlight=false&width=90pc)

