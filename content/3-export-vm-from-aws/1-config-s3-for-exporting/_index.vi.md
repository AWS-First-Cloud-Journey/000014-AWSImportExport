+++
title = "Thiết lập S3 bucket ACL"
date = 2020
weight = 1
chapter = false
pre = "<b>3.1. </b>"
+++

Khi thực hiện thao tác export instance từ AWS sang các định dạng môi trường ảo hóa, chúng ta sẽ phải lưu trữ chúng trên S3 bucket.

Tiến trình này sẽ được thực hiện bởi user mặc định của AWS là vm-import-export@amazon.com. Vì vậy, bạn cần phải gán quyền cho user này trên S3 bucket thông qua ACL.

**Nội dung**
- [Cấu hình ACL cho S3 bucket](#cấu-hình-acl-cho-s3-bucket)
- [Danh sách Canonical ID của user vm-import-export@amazon.com theo từng Region:](#danh-sách-canonical-id-của-user-vm-import-exportamazoncom-theo-từng-region)

#### Cấu hình ACL cho S3 bucket

1. Truy cập **Amazon S3 Management console**.
2. Ở thanh điều hướng, chọn **Buckets**.
3. Tạo một bucket để lưu các file được export từ EC2 và AMI. (Ví dụ: **export-bucket-2021**). Sau đó, bỏ chọn **Block all public access**
{{% notice warning %}}
Tên của S3 Bucket phải là đặt biệt và không được trùng với bất kỳ tên nào đã có sẵn.
{{% /notice %}}
4. Trong trang thông tin bucket, chọn mục **Permissions**.
![ACL](../../../images/3/2.png?width=90pc)
5. Cuộn xuống dưới tới mục **Access control list (ACL)**, chọn **Edit**.
6. Trong trang thay đổi **Access control list (ACL)**, chọn **Add grantee**.
![ACL](../../../images/3/3.png?width=90pc)
7. Nhập các thông tin của grantee được cho phép truy cập tới S3 bucket này:
   - **Grantee**: Nhập Canonical ID của user cần thêm quyền (thường thì bạn sẽ nhập **c4d8eabf8db69dbe46bfe0e517100c554f01200b104d59cd408e777ba442a322**)
   - **Objects**: Chọn **Write**
   - **Bucket ACL**: Chọn **Read**
8. Chọn **Save changes**.
![ACL](../../../images/3/4.png?width=90pc)

{{% notice note %}}
Ở nội dung Grantee, đối với mỗi Region khác nhau, chúng ta có các Canonical ID khác nhau tùy thuộc vào từng Region. Danh sách Canonical ID được liệt kê ở bên dưới.
{{% /notice %}}



#### Danh sách Canonical ID của user vm-import-export@amazon.com theo từng Region:

> **Africa (Cape Town)**  
> ```3f7744aeebaf91dd60ab135eb1cf908700c8d2bc9133e61261e6c582be6e33ee```
> 
> **Asia Pacific (Hong Kong)**  
> ```97ee7ab57cc9b5034f31e107741a968e595c0d7a19ec23330eae8d045a46edfb```
> 
> **Europe (Milan)**  
> ```04636d9a349e458b0c1cbf1421858b9788b4ec28b066148d4907bb15c52b5b9c```
> 
> **Middle East (Bahrain)**  
> ```aa763f2cf70006650562c62a09433f04353db3cba6ba6aeb3550fdc8065d3d9f```
> 
> **China (Beijing)**  
> ```834bafd86b15b6ca71074df0fd1f93d234b9d5e848a2cb31f880c149003ce36f```
> 
> **AWS GovCloud (US)**  
> ```af913ca13efe7a94b88392711f6cfc8aa07c9d1454d4f190a624b126733a5602```
> 
> **All other Regions**  
> ```c4d8eabf8db69dbe46bfe0e517100c554f01200b104d59cd408e777ba442a322```