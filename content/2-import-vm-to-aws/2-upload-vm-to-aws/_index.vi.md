---
title: "Tải máy ảo lên AWS"
date: "2025-10-23"
weight: 2
chapter: false
pre: " <b> 2.2 </b> "
---

#### Lưu trữ tập tin máy ảo bằng Amazon S3

Trong bước này, chúng ta sẽ sử dụng Amazon S3 để lưu trữ các tập tin máy ảo đã được xuất từ môi trường ảo hóa on-premises.

> **Lưu ý:** Tên của S3 bucket cần phải là duy nhất trên toàn cầu và không trùng lặp với bất kỳ bucket nào đã tồn tại.

#### Tạo S3 bucket để lưu trữ máy ảo

Để tạo S3 bucket, thực hiện các bước sau:

1. Truy cập vào Amazon S3 console.
   - Trong thanh điều hướng, chọn **Buckets**.
   - Chọn **Create bucket** để tạo một S3 bucket mới.

   ![Amazon S3 Console](/images/4/1.png?featherlight=false&width=90pc)

2. Trong trang Create bucket, cấu hình các thông số cho S3 bucket:
   - **Bucket name:** Nhập tên cho bucket. Tên này phải là duy nhất trên toàn cầu. (Ví dụ: ```import-bucket-2025-1a```)
   

   ![Create Bucket](/images/4/2.png?featherlight=false&width=90pc)

3. Bỏ chọn tùy chọn **Block all public access** để cho phép truy cập công khai. AWS sẽ hiển thị cảnh báo, chọn **I acknowledge that the current settings might result in this bucket and the objects within becoming public**.

   ![Public Access Settings](/images/4/3.png?featherlight=false&width=90pc)
   ![Create Bucket Button](/images/4/4.png?featherlight=false&width=90pc)

4. Chọn **Create bucket**.

   ![Bucket Created](/images/4/5.png?featherlight=false&width=90pc)

5. Bucket được tạo thành công.

   ![Upload to S3](/images/4/6.png?featherlight=false&width=90pc)

### Tải máy ảo lên S3 bucket

1. Sau khi tạo bucket, tiếp theo chúng ta sẽ tải lên các tập tin máy ảo đã được xuất từ môi trường ảo hóa on-premises.

   - Truy cập vào S3 bucket vừa tạo. (Ví dụ: import-bucket-2023)
   - Tại phần **Objects**, chọn **Upload**.

   ![Upload to S3](/images/4/7.png?featherlight=false&width=90pc)

2. Kéo và thả các tập tin máy ảo vào cửa sổ này hoặc chọn **Add files** để chọn các tập tin máy ảo. Sau đó, nhấn **Upload**.
   Trong ví dụ này, chúng ta đã tạo máy ảo bằng VMware Workstation, tập tin máy ảo là Ubuntu-disk1.vmdk.

   ![Select Files](/images/4/8.png?featherlight=false&width=90pc)
![Upload Progress](/images/4/9.png?featherlight=false&width=90pc)
3. Quá trình tải lên tập tin vào S3 bucket sẽ mất một khoảng thời gian nhất định(từ 40-60 phút).

   
   ![Upload to S3](/images/4/10.png?featherlight=false&width=90pc)
   ![Upload to S3](/images/4/11.png?featherlight=false&width=90pc)