---
title: "Chuẩn bị máy ảo"
date: "`r Sys.Date()`"
weight: 1
chapter: false
pre: "<b>1. </b>"
---

#### Tổng quan

Trong phần này, bạn sẽ thực hiện việc khởi tạo một instance trên môi trường ảo hóa on-premises với hệ điều hành **Ubuntu Desktop**.

Hướng dẫn này sẽ hướng dẫn bạn triển khai instance trên môi trường ảo hóa **VMware Workstation** trên cơ sở hạ tầng on-premises.

#### Chuẩn bị instance trên môi trường ảo hóa VMware Workstation

> **Lưu ý:** Để thực hiện bước này, bạn cần cài đặt **VMware Workstation Pro**. Mặc dù phần mềm này có phí, bạn có thể sử dụng miễn phí trong 30 ngày đầu tiên.

1. Bắt đầu bằng việc cài đặt **VMware Workstation Pro** từ [đây](https://www.vmware.com/products/workstation-pro/workstation-pro-evaluation.html).

2. Tiếp theo, tải hệ điều hành [Ubuntu](https://ubuntu.com/download/desktop).

3. Mở VMware Workstation và chọn **Create a New Virtual Machine**.

    ![VMware Workstation](/images/2/0001.png?featherlight=false&width=90pc)

4. Ở màn hình **Welcome to the New Virtual Machine Wizard**, chọn **Typical (recommended)**.

    ![VMware Workstation](/images/2/0002.png?featherlight=false&width=90pc)

5. Tại màn hình **Guest Operating System Installation**, chọn **Image file (.iso)** của phiên bản mới nhất của Ubuntu dành cho Desktop. Bạn có thể tải tệp này từ [Ubuntu Releases](https://ubuntu.com/download/desktop).

    ![VMware Workstation](/images/2/0003.png?featherlight=false&width=90pc)

6. Tại màn hình **Easy Install Information**, nhập **Username** là **awsstudent** và đặt **password** tương ứng.

    ![VMware Workstation](/images/2/0004.png?featherlight=false&width=90pc)

7. Đặt tên cho instance tại màn hình **Name the Virtual Machine**, ví dụ: **Ubuntu**.

    ![VMware Workstation](/images/2/0005.png?featherlight=false&width=90pc)

8. Thiết lập dung lượng storage tại màn hình **Specify Disk Capacity**, nhập giá trị **20GB**.

    ![VMware Workstation](/images/2/0006.png?featherlight=false&width=90pc)

9. Xem lại các thông số và chọn **Finish** để bắt đầu quá trình cài đặt.

    ![VMware Workstation](/images/2/0007.png?featherlight=false&width=90pc)

10. Hoàn tất quá trình cài đặt hệ điều hành **Ubuntu** trên VMware.

    ![VMware Workstation](/images/2/0008.png?featherlight=false&width=90pc)

11. Thực hiện cấu hình cho user.

    ![VMware Workstation](/images/2/0009.png?featherlight=false&width=90pc)

12. Khi quá trình cài đặt và cấu hình hoàn tất, bạn cần cài đặt OpenSSH Server để có thể kết nối SSH tới instance qua các lệnh sau:

    ```bash
    sudo apt install openssh-server
    sudo systemctl start ssh
    sudo systemctl enable ssh
    ```

    ![VMware Workstation](/images/2/00010.png?featherlight=false&width=90pc)
    ![VMware Workstation](/images/2/00011.png?featherlight=false&width=90pc)
    ![VMware Workstation](/images/2/00012.png?featherlight=false&width=90pc)