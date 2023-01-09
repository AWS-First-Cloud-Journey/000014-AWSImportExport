---
title : "Thiết lập S3 bucket ACL"
date :  "`r Sys.Date()`" 
weight : 1 
chapter : false
pre : " <b> 3.1 </b> "
---

Khi thực hiện thao tác export instance từ AWS sang các định dạng môi trường ảo hóa, chúng ta sẽ phải lưu trữ chúng trên S3 bucket.

Tiến trình này sẽ được thực hiện bởi user mặc định của AWS là vm-import-export@amazon.com. Vì vậy, bạn cần phải gán quyền cho user này trên S3 bucket thông qua ACL.

1. Tạo s3 bucket để lưu trữ **export**. 

   - Truy cập Amazon S3 Management console.
   - Ở thanh điều hướng, chọn Buckets.
   - Chọn Create bucket để tạo S3 bucket mới.
   - Ở trang Create bucket, thiết lập các thông số cho S3 bucket.
   - Bucket name: Nhập tên bucket. Tên này phải là duy nhất và không dược trùng. (VD: import-bucket-2021)
   - Region: Chọn region lưu trữ của bucket.

![ VMWare Workstation](/images/7/0001.png?featherlight=false&width=90pc)

2. Bỏ lựa chọn **Block all public access** để cho phép truy cập công cộng. Sau đó, AWS sẽ đưa ra cảnh báo, và bạn chọn **I acknowledge that the current settings might result in this bucket and the objects within becoming public**.

![ VMWare Workstation](/images/7/0002.png?featherlight=false&width=90pc)

3. Chọn **Create bucket**.

![ VMWare Workstation](/images/7/0003.png?featherlight=false&width=90pc)

4. Hoàn thành tạo bucket.

![ VMWare Workstation](/images/7/0004.png?featherlight=false&width=90pc)

5.Edit **Access control list(ACL)**. Chọn **bucket owner enforced**

![ VMWare Workstation](/images/7/0005.png?featherlight=false&width=90pc)

6. Chọn **ACLs enabled**, chọn **Save changes**.

![ VMWare Workstation](/images/7/0006.png?featherlight=false&width=90pc)

7. Chọn **Add grantee**

![ VMWare Workstation](/images/7/0007.png?featherlight=false&width=90pc)

8. Nhập **Canonical ID** và chọn **Write** Objects và **Read** của **Bucket ACL**. Sau đó, chọn **Save changes**.

![ VMWare Workstation](/images/7/0008.png?featherlight=false&width=90pc)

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