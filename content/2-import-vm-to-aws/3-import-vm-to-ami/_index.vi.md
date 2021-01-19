+++
title = "Import máy ảo vào AWS"
date = 2020
weight = 3
chapter = false
pre = "<b>2.3. </b>"
+++

**Nội dụng:**
- [Tạo vmimport role](#tạo-vmimport-role)
- [Import máy ảo thành AMI](#import-máy-ảo-thành-ami)

#### Tạo vmimport role

Trước khi thực hiện việc Import máy ảo vào AWS. Bạn cần kiểm tra role cần thiết cho việc thực thi này.

1. Truy cập vào **IAM Management console**.
2. Ở thanh điều hướng, chọn **Roles**.
![S3 bucket](../../../images/2/11.png?width=90pc)
3. Nếu chưa thấy role **vmimport**, chọn **Create role** (Trường hợp bạn đã tạo, hãy kiểm tra lại quyền hạn phù hợp)
4. Ở trang **Create role**, chọn **AWS Services**. Sau đó chọn dịch vụ EC2 rồi chọn **Next: Permission**.
![S3 bucket](../../../images/2/12.png?width=90pc)
5. Giữ nguyên các thiết lập mặc định ở các bước kế tiếp.
6. Ở trang **Review**, thiết lập thông tin cho role.
   - Role name: **vmimport**
   - Giữ giá trị mặc định cho các thiết lập khác.
![S3 bucket](../../../images/2/13.png?width=90pc)
7. Chọn **Create role**.
![S3 bucket](../../../images/2/14.png?width=90pc)
8. Chọn role vmimport ở danh sách role.
9. Ở trang **Summary**, chọn **Attach policies** để thêm Policy cho role vừa tạo.
![S3 bucket](../../../images/2/14a.png?width=90pc)
10. Ở trang **Add permissions to vmimport**, chọn **Create policy**.
11. Ở trang **Create policy**, chuyển sang sử dụng JSON, bạn sử dụng đoạn json sau để thiết lập policy cho role.
```json
{
   "Version":"2012-10-17",
   "Statement":[
      {
         "Effect": "Allow",
         "Action": [
            "s3:GetBucketLocation",
            "s3:GetObject",
            "s3:ListBucket" 
         ],
         "Resource": [
            "arn:aws:s3:::import-bucket-20201011",
            "arn:aws:s3:::import-bucket-20201011/*"
         ]
      },
      {
         "Effect": "Allow",
         "Action": [
            "s3:GetBucketLocation",
            "s3:GetObject",
            "s3:ListBucket",
            "s3:PutObject",
            "s3:GetBucketAcl"
         ],
         "Resource": [
            "arn:aws:s3:::import-bucket-20201011",
            "arn:aws:s3:::import-bucket-20201011/*"
         ]
      },
      {
         "Effect": "Allow",
         "Action": [
            "ec2:ModifySnapshotAttribute",
            "ec2:CopySnapshot",
            "ec2:RegisterImage",
            "ec2:Describe*"
         ],
         "Resource": "*"
      }
   ]
}
```
![S3 bucket](../../../images/2/15.png?width=90pc)
12. Chọn **Review policy**.
13. Ở trang **Review policy**, nhập tên của policy cần tạo (VD: **ImportAmiPolicy**)
![S3 bucket](../../../images/2/16.png?width=90pc)
14. Chọn **Create policy**.
15. Tiếp tục, chúng ta chuyển trang tab **Trust relationships**. Chọn **Edit trust relationship**.
![S3 bucket](../../../images/2/17.png?width=90pc)
16. Sử dụng đoạn json sau để thiết lập relationship liên quan đến VM Import/Export cho role.
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Service": "ec2.amazonaws.com"
      },
      "Action": "sts:AssumeRole"
    },
    {
      "Sid": "",
      "Effect": "Allow",
      "Principal": {
        "Service": "vmie.amazonaws.com"
      },
      "Action": "sts:AssumeRole",
      "Condition": {
        "StringEquals": {
          "sts:ExternalId": "vmimport"
        }
      }
    }
  ]
}
```
![S3 bucket](../../../images/2/18.png?width=90pc)
17. Chọn **Update Trust Policy**.

#### Import máy ảo thành AMI

{{% notice warning %}}
Đối với máy ảo ở On-premise, hãy chắc chắn rằng bạn không sử dụng UEFI boot cho máy ảo. UEFI boot không được hỗ trợ trên AWS. Việc convert sẽ không thành công và  xuất hiện lỗi **ClientError: EFI partition detected. UEFI booting is not supported in EC2.**
{{% /notice %}}
![S3 bucket](../../../images/2/19.png?width=90pc)

{{% notice warning %}}
Đối với máy ảo Linux, hãy kiểm tra phiên bản kernel mới nhất đang được AWS support. Các kernel mới hơn hỗ trợ của AWS sẽ không thực hiện được. Yêu cầu về Hệ điều hành bạn có thể tham khảo tại [Yêu cầu Hệ điều hành](https://docs.aws.amazon.com/vm-import/latest/userguide/vmie_prereqs.html#vmimport-operating-systems)
{{% /notice %}}
![S3 bucket](../../../images/2/20.png?width=90pc)

Chúng ta sẽ sử dụng AWS CLI để khởi chạy tiến trình Import máy ảo thành AMI.

Trong Terminal trên Linux (hoặc Command Prompt/Power Shell trên Windows), chạy lệnh ```aws ec2 import-image``` để bắt đầu việc import máy ảo đã được export từ Hyper-V ra và convert thành AMI. Các thiết lập có liên quan sau:
- --description: Đặt mô tả cho AMI
- --disk-containers: Chứa thông tin xác định tập tin máy ảo. (Extension (vhdx), bucket lưu trữ (import-bucket-20201011) và đường dẫn tập tin (ShareNoteApp.vhdx))

```bash
aws ec2 import-image --description "ShareNoteApp VM Image" --disk-containers Format=vhdx,UserBucket="{S3Bucket=import-bucket-20201011,S3Key=ShareNoteApp.vhdx}"
```
![Import](../../../images/2/21.png?width=90pc)

{{% notice warning %}}
Nếu khi chạy lệnh bạn gặp lỗi **An error occurred (InvalidParameter) when calling the ImportImage operation: The service role vmimport provided does not exist or does not have sufficient permissions**, hãy kiểm tra lại bước tạo role vmimport và chắc chắn rằng role đã được tạo và thiết lập đủ quyền.
{{% /notice %}}

![Import](../../../images/2/10.png?width=90pc)

Sẽ mất 5 - 10 phút tùy thuộc vào kích thước của máy ảo để AWS có thể convert máy ảo thành AMI.

Chúng ta có thể kiểm tra tiến trình đang chạy bằng lệnh ```aws ec2 describe-import-image-tasks``` với --import-task-ids là id của task chúng ta vừa tạo ra ở trên.

```bash
aws ec2 describe-import-image-tasks --import-task-ids import-ami-08a9efac866dfcb04
```

![Import](../../../images/2/22.png?width=90pc)

Sau khi hoàn thành, chúng ta sẽ thấy trong danh sách AMI sẽ có thêm một AMI nữa với **AMI name** chính là task id mà chúng ta tạo ở trên. (VD: **import-ami-08a9efac866dfcb04**)

![Import](../../../images/2/23.png?width=90pc)