+++
title = "Tải máy ảo lên AWS"
date = 2020
weight = 2
chapter = false
pre = "<b>2.2. </b>"
+++

Ở bước này, chúng ta sẽ sử dụng Amazon S3 để lưu trữ tập tin máy ảo đã được export từ môi trường ảo hóa ra ngoài.

{{% notice warning %}}
Tên của S3 Bucket phải là đặt biệt và không được trùng với bất kỳ tên nào đã có sẵn.
{{% /notice %}}

**Nội dung:**
- [Tạo S3 bucket lưu trữ máy ảo](#tạo-s3-bucket-lưu-trữ-máy-ảo)
- [Upload máy ảo lên S3 Bucket](#upload-máy-ảo-lên-s3-bucket)

#### Tạo S3 bucket lưu trữ máy ảo

Để tạo S3 bucket, chúng ta thực hiện các bước:

1. Truy cập **Amazon S3 Management console**.
2. Ở thanh điều hướng, chọn **Buckets**.
3. Chọn **Create bucket** để tạo S3 bucket mới.
![S3 bucket](../../../images/2/7.png?width=90pc)
4. Ở trang **Create bucket**, thiết lập các thông số cho S3 bucket.
   - **Bucket name**: Nhập tên bucket. Tên này phải là duy nhất và không dược trùng. (VD: **import-bucket-2021**)
   - **Region**: Chọn region lưu trữ của bucket. 
   ![S3 bucket](../../../images/2/8.png?width=90pc)
   - Bỏ lựa chọn **Block all public access** để cho phép truy cập công cộng. Sau đó, AWS sẽ đưa ra cảnh báo, và bạn chọn **I acknowledge that the current settings might result in this bucket and the objects within becoming public.**
   ![2_BlockPublicAccess](../../../images/2/2_BlockPublicAccess.png?width=90pc)
5. Chọn **Create bucket**.

#### Upload máy ảo lên S3 Bucket

Sau khi tạo bucket, chúng ta sẽ tiến hành tải lên tập tin máy ảo mà chúng ta đã export ở phần trước.

1. Truy cập vào S3 bucket mà bạn đã tạo ở trên. (VD: **import-bucket-2021**)
2. Ở mục **Objects**, chọn **Upload**.
![S3 bucket](../../../images/2/9.png?width=90pc)
3. Kéo và thả tập tin máy ảo đã được export từ môi trường ảo hóa on-prem vào cửa sổ hoặc chọn **Add files** để chọn tập tin máy ảo. Sau đó, chọn **Upload**.
   - Nếu bạn tạo máy ảo bằng Hyper-V, file tập tin máy ảo trong ví dụ là **Ubuntu.vhdx**
   ![S3 bucket](../../../images/2/10.png?width=90pc)
   - Nếu bạn tạo máy ảo bằng VMWare Workstation, file tập tin máy ảo trong ví dụ là **Ubuntu-disk1.vmdk**
   ![2_Upload](../../../images/2/2_Upload.png?width=90pc)
4. Sẽ mất một khoảng thời gian để có thể tải tập tin lên S3 bucket.
