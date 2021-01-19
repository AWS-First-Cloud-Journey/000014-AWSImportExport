+++
title = "Triển khai Instance từ AMI"
date = 2020
weight = 4
chapter = false
pre = "<b>2.4. </b>"
+++

**Nội dụng:**
- [Khởi tạo máy EC2 từ AMI](#khởi-tạo-máy-ec2-từ-ami)
- [Kiểm thử hoạt động máy ảo EC2](#kiểm-thử-hoạt-động-máy-ảo-ec2)

#### Khởi tạo máy EC2 từ AMI

Để tiến hành triển khai máy ảo từ AMI vừa import, chúng ta thực hiện các bước sau:

1. Truy cập vào **EC2 Management console**.
2. Ở thanh điều hướng, chọn **AMIs**.
3. Chọn AMI vừa được bạn import từ máy ảo (VD: **import-ami-08a9efac866dfcb04**). Sau đó chọn **Launch**.
![Deploy](../../../images/2/23.png?width=90pc)
4. Việc khởi tạo máy ảo sẽ được chuyển ngay đến **Step 2: Choose an Instance Type**.
5. Ở trang **Step 2: Choose an Instance Type**, chọn loại EC2 mà bạn cần triển khai.
![Deploy](../../../images/2/24.png?width=90pc)
6. Chọn **Review and Launch**.
{{% notice note %}}
Nếu bạn cần thiết lập các cấu hình khác cho EC2, hãy chọn **Next** từng mục.
{{% /notice %}}
7. Ở trang **Step 7: Review Instance Launch**, kiểm tra lại các thiết lập và chọn **Launch**.
![Deploy](../../../images/2/25.png?width=90pc)
8. Ở cửa sổ **Select an existing key pair or create a new key pair**, chọn key pair mà bạn sử dụng, sau đó chọn **Launch Instances**.
![Deploy](../../../images/2/26.png?width=90pc)
9. Hãy chờ một chút, máy ảo sẽ được triển khai và khởi động.
![Deploy](../../../images/2/27.png?width=90pc)
![Deploy](../../../images/2/28.png?width=90pc)

Vậy là chúng đã hoàn tất việc import máy ảo từ Hyper-V lên nền tảng AWS thông qua việc tạo ra AMI từ tập tin VHDX của máy ảo.

#### Kiểm thử hoạt động máy ảo EC2

Sau khi EC2 instance được tạo và khởi động, chúng ta sẽ thử truy cập vào instance này để kiểm tra khả năng hoạt động của máy chủ ứng dụng sau khi import.

1. Sử dụng SSH Client kết nối đến EC2 Instance.
![Deploy](../../../images/2/29.png?width=90pc)
2. Truy cập thử vào ứng dụng đã được khởi chạy trên EC2 Instance.
![Deploy](../../../images/2/30.png?width=90pc)

Ta thấy kết quả là máy ảo sau khi import vẫn hoạt động bình thường và khởi chạy ứng dụng.

Chúng ta đã hoàn tất quá trình Import máy chủ lên AWS.