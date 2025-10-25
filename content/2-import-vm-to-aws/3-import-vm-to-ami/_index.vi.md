
---
title: "Import máy ảo vào AWS"
date: "2025-10-23"
weight: 3
chapter: false
pre: " <b> 2.3 </b> "
---

Ở bước này, bạn sẽ tạo một IAM role có tên **vmimport** và import máy ảo đã được tải lên Amazon S3 bucket ở bước trước thành Amazon Machine Image (AMI). Toàn bộ quá trình sẽ được thực hiện bằng AWS Command Line Interface (CLI).

### Tạo IAM role vmimport
![ VMWare Workstation](/images/5/1.png?featherlight=false&width=90pc)
Trước khi thực hiện việc import máy ảo vào AWS, bạn cần tạo IAM role cần thiết.

1. Tạo một file có tên ```trust-policy.json``` để cho phép dịch vụ VM Import/Export assume role vmimport:

```json
{
   "Version": "2012-10-17",
   "Statement": [
      {
         "Effect": "Allow",
         "Principal": { "Service": "vmie.amazonaws.com" },
         "Action": "sts:AssumeRole",
         "Condition": {
            "StringEquals":{
               "sts:Externalid": "vmimport"
            }
         }
      }
   ]
}
```

2. Sử dụng AWS CLI command create-role để tạo IAM role vmimport và gán trust policy:

```
aws iam create-role --role-name vmimport --assume-role-policy-document "file://E:\trust-policy.json"
```
![ VMWare Workstation](/images/5/2.png?featherlight=false&width=90pc)
![ VMWare Workstation](/images/5/3.png?featherlight=false&width=90pc)
3. Kiểm tra role đã tạo trong IAM console.
![ VMWare Workstation](/images/5/3.1.png?featherlight=false&width=90pc)
4. Xem Trust relationships của role.
![ VMWare Workstation](/images/5/3.2.png?featherlight=false&width=90pc)
5. Tạo file ```role-policy.json``` chứa các IAM policy cần thiết:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:GetBucketLocation",
        "s3:GetObject",
        "s3:ListBucket"
      ],
      "Resource": [
        "arn:aws:s3:::import-bucket-2025-1a",
        "arn:aws:s3:::import-bucket-2025-1a/*"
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
        "arn:aws:s3:::export-bucket-2025-1a",
        "arn:aws:s3:::export-bucket-2025-1a/*"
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


6. Gán policy vào role vmimport sử dụng AWS CLI command put-role-policy:

```
aws iam put-role-policy --role-name vmimport --policy-name vmimport --policy-document "file://E:\role-policy.json"
```
![ VMWare Workstation](/images/5/4.png?featherlight=false&width=90pc)

7. Kiểm tra permissions của role trong IAM console.
![ VMWare Workstation](/images/5/4.1.png?featherlight=false&width=90pc)
### Import máy ảo thành AMI

Sử dụng AWS CLI để import máy ảo thành AMI:

{{% notice warning %}}
Đảm bảo máy ảo on-premise không sử dụng UEFI boot vì Amazon EC2 không hỗ trợ.
{{% /notice %}}

{{% notice warning %}}  
Đối với máy ảo Linux, kiểm tra phiên bản kernel được AWS hỗ trợ. Tham khảo [OS requirements](https://docs.aws.amazon.com/vm-import/latest/userguide/vmie_prereqs.html#vmimport-operating-systems).
{{% /notice %}}

1. Chạy AWS CLI command ec2 import-image:

```
aws ec2 import-image --description "VM Image" --disk-containers Format=vmdk,UserBucket="{S3Bucket=import-bucket-2025-1a,S3Key=Unbutu-disk1.vmdk}"
```
![ VMWare Workstation](/images/5/5.png?featherlight=false&width=90pc)

![ VMWare Workstation](/images/5/7.png?featherlight=false&width=90pc)
2. Quá trình import có thể mất 5-10 phút tùy kích thước máy ảo.

3. Sau khi hoàn thành, AMI mới sẽ xuất hiện trong danh sách AMIs với AMI name là task ID.

4. Kiểm tra để đảm bảo Amazon EBS volume không bị encrypted. 

![ VMWare Workstation](/images/5/8.png?featherlight=false&width=90pc)
