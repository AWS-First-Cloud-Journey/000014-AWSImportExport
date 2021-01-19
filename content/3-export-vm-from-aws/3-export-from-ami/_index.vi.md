+++
title = "Export máy ảo từ AMI"
date = 2020
weight = 3
chapter = false
pre = "<b>3.3. </b>"
+++

**Nội dung:**
- [Export máy ảo từ EC2 AMI](#export-máy-ảo-từ-ec2-ami)
- [Thử nghiệm triển khai máy ảo đã export](#thử-nghiệm-triển-khai-máy-ảo-đã-export)

#### Export máy ảo từ EC2 AMI

Để export máy ảo nhằm triển khai lên môi trường ảo hóa, AWS hỗ trợ việc export trực tiếp từ EC2 Instance thông qua việc sử dụng AWS CLI.

1. Bạn hãy access vào **EC2 Management console** để lấy thông tin **AMI ID** cần export. (VD: **ami-012749ad93ceca959**)
![Export AMI](../../../images/3/8.png?width=90pc)
2. Chạy lệnh ```aws ec2 export-image``` để khởi chạy tiến trình export AMI ra định dạng mong muốn cho môi trường ảo hóa của bạn.
   - --instance-id: Instance ID đã lấy từ danh sách EC2 instance. (VD: **i-087d31f809bed2934**)
   - --disk-image-format: Định dạng tập tin máy ảo/đĩa cứng máy ảo (VD: **VHD**)
   - --s3-export-location: Xác định vị trí tập tin được export ra (S3 bucket lưu trữ (**import-bucket-20201011**), Đường dẫn lưu trữ trong bucket (**export/**))

```bash
aws ec2 export-image --image-id ami-012749ad93ceca959 --disk-image-format VHD --s3-export-location S3Bucket=import-bucket-20201011,S3Prefix=exports/
-------------------------------------------------------
|                     ExportImage                     |
+--------------------+--------------------------------+
|  DiskImageFormat   |  VHD                           |
|  ExportImageTaskId |  export-ami-0f7a643ec6042081f  |
|  ImageId           |  ami-012749ad93ceca959         |
|  Progress          |  0                             |
|  Status            |  active                        |
|  StatusMessage     |  validating                    |
+--------------------+--------------------------------+
||                 S3ExportLocation                  ||
|+---------------+-----------------------------------+|
||  S3Bucket     |  import-bucket-20201011           ||
||  S3Prefix     |  exports/                         ||
|+---------------+-----------------------------------+|
```
![Export AMI](../../../images/3/9.png?width=90pc)

3. Sẽ mất một khoảng thời gian để có thể export AMI ra tập tin **VHD** sử dụng để triển khai trên môi trường ảo hóa Hyper-V. Bạn có thể sử dụng lệnh ```aws ec2 describe-export-image-tasks``` để kiểm tra tiến độ export.
```bash
aws ec2 describe-export-image-tasks --export-image-task-ids export-ami-0f7a643ec6042081f
```
![Export AMI](../../../images/3/10.png?width=90pc)
4. Sau khi hoàn thành, bạn sẽ có tập tin ổ đĩa của máy ảo được lưu trữ trong S3 bucket.
![Export AMI](../../../images/3/11.png?width=90pc)

#### Thử nghiệm triển khai máy ảo đã export

Sau khi tải tập tin đĩa cứng vhd về hệ thống on-premise, bạn có thể thử triển khai máy ảo sử dụng tập tin vhd này.

![Export AMI](../../../images/3/12.png?width=90pc)

Máy ảo được khởi chạy thành công.

![Export AMI](../../../images/3/13.png?width=90pc)