---
title: "Export virtual machine from AMI"
date: "2025-10-23"
weight: 3
chapter: false
pre: " <b> 3.3 </b> "
---

#### Export virtual machine from Amazon EC2 AMI

To export virtual machines for deployment to on-premises virtualization environments, AWS supports export from AMI through the use of AWS CLI.

1. Access the EC2 Management Console to get the AMI ID information needed for export.

![EC2 Management Console](/images/9/1.png?featherlight=false&width=90pc)

2. Run the `aws ec2 export-image` command to initiate the process of exporting AMI to the desired format for your virtualization environment.

- `--image-id`: AMI ID obtained from the EC2 instance list.
- `--disk-image-format`: Virtual machine/virtual disk file format (e.g., vmdk or vhdx)
- `--s3-export-location`: Specify the location where the exported file will be stored:
  - Storage S3 bucket (e.g., import-bucket-2025-1a)
  - Storage path in bucket (e.g., export/)
- Run the `aws ec2 export-image` command to initiate the process of exporting AMI to the desired format for your virtualization environment.
```
aws ec2 export-image --image-id ami-00c080525267e8b49 --disk-image-format VMDK --s3-export-location S3Bucket=export-bucket-2025-1a,S3Prefix=exports/
```
{{% notice tip %}}
You can modify the parameters as appropriate (such as **ami-00c080525267e8b49** and **export-bucket-2025-1a**).
{{% /notice %}}

![AWS CLI Export Image](/images/9/2.png?featherlight=false&width=90pc)
![AWS CLI Export Image](/images/9/3.png?featherlight=false&width=90pc)
![AWS CLI Export Image](/images/9/4.png?featherlight=false&width=90pc)


3. The process of exporting AMI to VHD file (for deployment on Hyper-V) or VMDK (for VMware) will take some time (approximately 1 hour 40 minutes - 2 hours). You can use the `aws ec2 describe-export-image-tasks` command to check export progress:

```
aws ec2 describe-export-image-tasks --export-image-task-ids <YourExportImageTaskID>
```
```
aws ec2 describe-export-image-tasks --export-image-task-ids export-ami-2a8aa02b0667d023t
```
![Check Export Progress](/images/9/5.png?featherlight=false&width=90pc)
![Check Export Progress](/images/9/6.png?featherlight=false&width=90pc)

#### Use the following command to check progress in table format
```
while ($true) { aws ec2 describe-export-image-tasks --region ap-southeast-1 --export-image-task-ids export-ami-2a8aa02b0667d023t --query "ExportImageTasks[0].[Status,Progress,StatusMessage]" --output table; Start-Sleep -Seconds 20 }
```

![Check Export Progress](/images/9/7.png?featherlight=false&width=90pc)
![Check Export Progress](/images/9/8.png?featherlight=false&width=90pc)

4. After completion, you will have the virtual machine's virtual disk file stored in the S3 bucket.

![Check Export Progress](/images/9/9.png?featherlight=false&width=90pc)
![Check Export Progress](/images/9/10.png?featherlight=false&width=90pc)
#### Testing deployment of exported virtual machine

After downloading the VHD virtual disk file to the on-premises system, you can try deploying the virtual machine using this VHD file on the corresponding virtualization platform.
