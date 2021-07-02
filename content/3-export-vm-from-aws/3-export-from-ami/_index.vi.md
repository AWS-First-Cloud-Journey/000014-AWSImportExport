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

Để export máy ảo nhằm triển khai lên môi trường ảo hóa, AWS hỗ trợ việc export từ AMI thông qua việc sử dụng AWS CLI.

1. Bạn hãy access vào **EC2 Management console** để lấy thông tin **AMI ID** cần export.
![Export AMI](../../../images/3/8.png?width=90pc)
2. Chạy lệnh ```aws ec2 export-image``` để khởi chạy tiến trình export AMI ra định dạng mong muốn cho môi trường ảo hóa của bạn.
   - ```--image-id```: AMI ID đã lấy từ danh sách EC2 instance. 
   - ```--disk-image-format```: Định dạng tập tin máy ảo/đĩa cứng máy ảo (ví dụ: vmdk hoặc vhdx)
   - ```--s3-export-location```: Xác định vị trí tập tin được export ra:
      - S3 bucket lưu trữ (ví dụ: **import-bucket-2021**)
      - Đường dẫn lưu trữ trong bucket (ví dụ: **export/**)
   ![Export AMI](../../../images/3/9.png?width=90pc)

3. Sẽ mất một khoảng thời gian để có thể export AMI ra tập tin **VHD** sử dụng để triển khai trên môi trường ảo hóa Hyper-V (hoặc tập tin **VMDK** nếu bạn sử dụng VMWare Workstation). Bạn có thể sử dụng lệnh ```aws ec2 describe-export-image-tasks``` để kiểm tra tiến độ export.
   ```bash
   aws ec2 describe-export-image-tasks --export-image-task-ids <YourExportImageTaskID>
   ```
4. Sau khi hoàn thành, bạn sẽ có tập tin ổ đĩa của máy ảo được lưu trữ trong S3 bucket.

#### Thử nghiệm triển khai máy ảo đã export

Sau khi tải tập tin đĩa cứng vhd về hệ thống on-premise, bạn có thể thử triển khai máy ảo sử dụng tập tin vhd này.