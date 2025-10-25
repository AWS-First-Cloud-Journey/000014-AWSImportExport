---
title: "Export máy ảo từ AMI"
date: "2025-10-23"
weight: 3
chapter: false
pre: " <b> 3.3 </b> "
---

#### Export máy ảo từ Amazon EC2 AMI

Để export máy ảo nhằm triển khai lên môi trường ảo hóa on-premises, AWS hỗ trợ việc export từ AMI thông qua việc sử dụng AWS CLI.

1. Truy cập vào EC2 Management Console để lấy thông tin AMI ID cần export.

![EC2 Management Console](/images/9/1.png?featherlight=false&width=90pc)

2. Chạy lệnh `aws ec2 export-image` để khởi chạy tiến trình export AMI ra định dạng mong muốn cho môi trường ảo hóa của bạn.

- `--image-id`: AMI ID đã lấy từ danh sách EC2 instance.
- `--disk-image-format`: Định dạng tập tin máy ảo/đĩa ảo (ví dụ: vmdk hoặc vhdx)
- `--s3-export-location`: Xác định vị trí tập tin được export ra:
  - S3 bucket lưu trữ (ví dụ: import-bucket-2025-1a)
  - Đường dẫn lưu trữ trong bucket (ví dụ: export/)
- Chạy lệnh `aws ec2 export-image` để khởi chạy tiến trình export AMI ra định dạng mong muốn cho môi trường ảo hóa của bạn.
```
aws ec2 export-image --image-id ami-00c080525267e8b49 --disk-image-format VMDK --s3-export-location S3Bucket=export-bucket-2025-1a,S3Prefix=exports/
```
{{% notice tip %}}
Bạn có thể chỉnh sửa thông số lại cho phù hợp như (**ami-00c080525267e8b49** và **export-bucket-2025-1a** của bạn. )
{{% /notice %}}

![AWS CLI Export Image](/images/9/2.png?featherlight=false&width=90pc)
![AWS CLI Export Image](/images/9/3.png?featherlight=false&width=90pc)
![AWS CLI Export Image](/images/9/4.png?featherlight=false&width=90pc)


3. Quá trình export AMI ra tập tin VHD (để triển khai trên Hyper-V) hoặc VMDK (cho VMware) sẽ mất một khoảng thời gian (**Khoảng 1 giờ 40 phút - 2 giờ**). Bạn có thể sử dụng lệnh `aws ec2 describe-export-image-tasks` để kiểm tra tiến độ export:

```
aws ec2 describe-export-image-tasks --export-image-task-ids <YourExportImageTaskID>
```
```
aws ec2 describe-export-image-tasks --export-image-task-ids export-ami-2a8aa02b0667d023t
```
![Check Export Progress](/images/9/5.png?featherlight=false&width=90pc)
![Check Export Progress](/images/9/6.png?featherlight=false&width=90pc)
####  Sử dụng lệnh sau để kiểm tra tiến độ theo dạng bảng 
```
while ($true) { aws ec2 describe-export-image-tasks --region ap-southeast-1 --export-image-task-ids export-ami-2a8aa02b0667d023t --query "ExportImageTasks[0].[Status,Progress,StatusMessage]" --output table; Start-Sleep -Seconds 20 }
```
{{% notice tip %}}
Bạn có thể chỉnh sửa thông số lại cho phù hợp như (**export-ami-2a8aa02b0667d023t**  của bạn. )
{{% /notice %}}


![Check Export Progress](/images/9/7.png?featherlight=false&width=90pc)
![Check Export Progress](/images/9/8.png?featherlight=false&width=90pc)

4. Sau khi hoàn thành, bạn sẽ có tập tin đĩa ảo của máy ảo được lưu trữ trong S3 bucket thời gian chờ (**Khoảng 1 giờ 40 phút - 2 giờ**).

![Check Export Progress](/images/9/9.png?featherlight=false&width=90pc)
![Check Export Progress](/images/9/10.png?featherlight=false&width=90pc)

#### Thử nghiệm triển khai máy ảo đã export

Sau khi tải tập tin đĩa ảo VHD về hệ thống on-premises, bạn có thể thử triển khai máy ảo sử dụng tập tin VHD này trên nền tảng ảo hóa tương ứng.