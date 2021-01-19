+++
title = "Tải máy ảo lên AWS"
date = 2020
weight = 2
chapter = false
pre = "<b>2.2. </b>"
+++

Ở bước này, chúng ta sẽ sử dụng Amazon S3 để lưu trữ tập tin máy ảo đã được export từ môi trường ảo hóa ra ngoài.

**Nội dung:**
- [Tạo S3 bucket lưu trữ máy ảo](#tạo-s3-bucket-lưu-trữ-máy-ảo)
- [Upload máy ảo lên S3 Bucket](#upload-máy-ảo-lên-s3-bucket)

#### Tạo S3 bucket lưu trữ máy ảo

Để tạo S3 bucket, chúng ta thực hiện các bước:

1. Truy cập **Amazon S3 Management console**.
2. Ở thanh điều hướng, chọn **Buckets**.
3. Chọn **Create bucket** để tạo S3 bucket mới.
![S3 bucket](../../../images/2/3.png?width=90pc)
4. Ở trang **Create bucket**, thiết lập các thông số cho S3 bucket.
   - Bucket name: Nhập tên bucket. Tên này phải là duy nhất và không dược trùng. (VD: **import-bucket-20201011**)
   - Region: Chọn region lưu trữ của bucket. (VD: **Asia Pacific (Tokyo) ap-northeast-1**)
   - Bỏ lựa chọn **Block all public access**.
![S3 bucket](../../../images/2/4.png?width=90pc)
5. Chọn **Create bucket**.

#### Upload máy ảo lên S3 Bucket

Sau khi tạo bucket, chúng ta sẽ tiến hành tải lên tập tin máy ảo mà chúng ta đã export ở phần trước.

1. Truy cập vào S3 bucket mà bạn đã tạo ở trên. (VD: **import-bucket-20201011**)
2. Ở mục **Objects**, chọn **Upload**.
![S3 bucket](../../../images/2/5.png?width=90pc)
3. Kéo và thả tập tin *<Tên Máy ảo>.vhdx* (VD: **ShareNoteApp.vhdx**) vào cửa sổ hoặc chọn **Add files** để chọn tập tin máy ảo.
![S3 bucket](../../../images/2/6.png?width=90pc)
4. Chọn **Upload**.
5. Sẽ mất một khoảng thời gian để có thể tải lên tập tin VHDX lên S3 bucket.
![S3 bucket](../../../images/2/7.png?width=90pc)
6. Quay trở lại với bucket của bạn, chọn tập tin VHDX chúng ta vừa upload.
![S3 bucket](../../../images/2/8.png?width=90pc)
7. Chọn menu **Actions**, sau đó chọn **Make public**.
8. Ở trang **Make public**, chọn **Make public** để cho phép truy cập vào tập tin từ bên ngoài.
![S3 bucket](../../../images/2/9.png?width=90pc)

