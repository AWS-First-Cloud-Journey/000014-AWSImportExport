---
title: "Export máy ảo từ EC2 Instance"
date: "2025-10-23"
weight: 2
chapter: false
pre: " <b> 3.2 </b> "
---

Để export máy ảo nhằm triển khai lên môi trường ảo hóa on-premises, AWS hỗ trợ việc export trực tiếp từ EC2 Instance thông qua AWS CLI.

#### Export máy ảo từ EC2 Instance

1. Truy cập vào Amazon EC2 console để lấy thông tin Instance ID cần export.

![EC2 Console](/images/8/1.png?featherlight=false&width=90pc)

2. Chạy lệnh `aws ec2 create-instance-export-task` để khởi tạo task export EC2 Instance ra định dạng phù hợp với môi trường ảo hóa đích. Cần nhập các tham số sau:

   - `--instance-id`: Instance ID đã lấy từ danh sách EC2 instances.
   - `--target-environment`: Môi trường ảo hóa đích (VD: vmware)
   - `--export-to-s3-task`: Xác định các thông số của máy ảo được export:
     - Định dạng (vmdk)
     - S3 bucket lưu trữ (export-bucket-2025-1a)
     - Prefix trong bucket (vms/)

   Để tránh lỗi nhập liệu, tạo file JSON `export-task.json` chứa các thông số cho `--export-to-s3-task`:

   ```json
   {
     "ContainerFormat": "ova",
     "DiskImageFormat": "VMDK", 
     "S3Bucket": "export-bucket-2025-1a",
     "S3Prefix": "vms/"
   }
   ```
  - Tiếp đó chạy lệnh `aws ec2 create-instance-export-task` để khởi tạo task export EC2 Instance ra định dạng phù hợp với môi trường ảo hóa đích .
  ```
  aws ec2 create-instance-export-task --region ap-southeast-1 --instance-id i-0105385d970f46b0d --target-environment vmware --export-to-s3-task file://E:\export-task.json
  ```
{{% notice tip %}}
Bạn có thể chỉnh sửa thông số lại cho phù hợp như (**region** và **instance id** )
{{% /notice %}}



  ![AWS CLI Export Task](/images/8/2.png?featherlight=false&width=90pc)

3. Quá trình export có thể mất một khoảng thời gian(khoảng 1 giờ 40 phút). Sử dụng lệnh sau để kiểm tra tiến độ:

   ```
   aws ec2 describe-export-tasks --export-task-ids <ExportTaskID>
   ```

![Check Export Task Status](/images/8/3.png?featherlight=false&width=90pc)

![S3 Bucket](/images/8/4.png?featherlight=false&width=90pc)

- Sử dụng lệnh sau để kiểm tra tiến độ theo dạng bảng 
```
for /l %i in (0,0,1) do @aws ec2 describe-export-tasks --export-task-ids export-i-3735a7cb27bdb401t --query "ExportTasks[0].[State,StatusMessage]" --output table & timeout /t 20 >nul
```
{{% notice tip %}}
Bạn có thể chỉnh sửa thông số lại cho phù hợp như (**export-i-3735a7cb27bdb401t** thay bằng **export-task-ids** của bạn  )
{{% /notice %}}
![S3 Bucket](/images/8/5.png?featherlight=false&width=90pc)
![S3 Bucket](/images/8/6.png?featherlight=false&width=90pc)
4. Sau khi hoàn thành, file máy ảo sẽ được lưu trong S3 bucket đã chỉ định (**khoảng 1 giờ 40 phút**).

![S3 Bucket](/images/8/7.png?featherlight=false&width=90pc)

#### Thử nghiệm triển khai máy ảo đã export

Sau khi download file disk image (VMDK hoặc VHD) về hệ thống on-premises, bạn có thể triển khai máy ảo sử dụng file này trên nền tảng ảo hóa tương ứng (VMware hoặc Hyper-V).