---
title : "Tải máy ảo lên AWS"
date :  "`r Sys.Date()`" 
weight : 2
chapter : false
pre : " <b> 2.2 </b> "
---

Ở bước này, chúng ta sẽ sử dụng Amazon S3 để lưu trữ tập tin máy ảo đã được export từ môi trường ảo hóa ra ngoài.

{{% notice warning %}}
Tên của S3 Bucket phải là đặt biệt và không được trùng với bất kỳ tên nào đã có sẵn.
{{% /notice %}}

#### Tạo S3 bucket lưu trữ máy ảo

Để tạo S3 bucket, chúng ta thực hiện các bước:

1. Truy cập Amazon S3 Management console.
- Ở thanh điều hướng, chọn Buckets.
- Chọn **Create bucket** để tạo S3 bucket mới.

![ VMWare Workstation](/images/4/0001.png?featherlight=false&width=90pc)

2. Ở trang Create bucket, thiết lập các thông số cho S3 bucket.
- **Bucket name**: Nhập tên bucket. Tên này phải là duy nhất và không dược trùng. (VD: import-bucket-2023)
- **Region**: Chọn region lưu trữ của bucket.

![ VMWare Workstation](/images/4/0002.png?featherlight=false&width=90pc)

3. Bỏ lựa chọn **Block all public aaccess** để cho phép truy cập công cộng. Sau đó, AWS sẽ đưa ra cảnh báo, và bạn chọn **I acknowledge that the current settings might result in this bucket and the objects within becoming public**.

![ VMWare Workstation](/images/4/0003.png?featherlight=false&width=90pc)

4. Chọn **Create bucket**.

![ VMWare Workstation](/images/4/0004.png?featherlight=false&width=90pc)

5. Tạo bucket thành công

![ VMWare Workstation](/images/4/0005.png?featherlight=false&width=90pc)

#### Upload máy ảo lên S3 Bucket

1. Sau khi tạo bucket, chúng ta sẽ tiến hành tải lên tập tin máy ảo mà chúng ta đã export ở phần trước.

- Truy cập vào S3 bucket mà bạn đã tạo ở trên. (VD: import-bucket-2023)
- Ở mục **OObjects**, chọn **Upload**

![ VMWare Workstation](/images/4/0006.png?featherlight=false&width=90pc)

2. Kéo và thả tập tin máy ảo đã được export từ môi trường ảo hóa on-prem vào cửa sổ hoặc chọn Add files để chọn tập tin máy ảo. Sau đó, chọn **Upload**.
Bạn tạo máy ảo bằng VMWare Workstation, file tập tin máy ảo trong ví dụ là Ubuntu-disk1.vmdk.


![ VMWare Workstation](/images/4/0009.png?featherlight=false&width=90pc)

3. Sẽ mất một khoảng thời gian để có thể tải tập tin lên S3 bucket.

![ VMWare Workstation](/images/4/00010.png?featherlight=false&width=90pc)