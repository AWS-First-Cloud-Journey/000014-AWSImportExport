---
title: "Export virtual machine from Instance"
date: "2025-10-23"
weight: 2
chapter: false
pre: " <b> 3.2 </b> "
---

To export virtual machines for deployment to on-premises virtualization environments, AWS supports direct export from EC2 Instance through AWS CLI.

#### Export virtual machine from EC2 Instance

1. Access the Amazon EC2 console to get the Instance ID information needed for export.

![EC2 Console](/images/8/1.png?featherlight=false&width=90pc)

2. Run the `aws ec2 create-instance-export-task` command to initiate the task of exporting EC2 Instance to a format suitable for the target virtualization environment. You need to enter the following parameters:

   - `--instance-id`: Instance ID obtained from the EC2 instances list.
   - `--target-environment`: Target virtualization environment (e.g., vmware)
   - `--export-to-s3-task`: Specify the parameters of the exported virtual machine:
     - Format (vmdk)
     - Storage S3 bucket (export-bucket-2025-1a)
     - Prefix in bucket (vms/)

   To avoid input errors, create a JSON file `export-task.json` containing the parameters for `--export-to-s3-task`:

   ```json
   {
     "ContainerFormat": "ova",
     "DiskImageFormat": "VMDK", 
     "S3Bucket": "export-bucket-2025-1a",
     "S3Prefix": "vms/"
   }
   ```
  - Then run the `aws ec2 create-instance-export-task` command to initiate the task of exporting EC2 Instance to a format suitable for the target virtualization environment.
  ```
  aws ec2 create-instance-export-task --region ap-southeast-1 --instance-id i-0105385d970f46b0d --target-environment vmware --export-to-s3-task file://E:\export-task.json
  ```
{{% notice tip %}}
You can modify the parameters as appropriate (such as **region** and **instance id**)
{{% /notice %}}



  ![AWS CLI Export Task](/images/8/2.png?featherlight=false&width=90pc)

3. The export process may take some time (approximately 1 hour 40 minutes). Use the following command to check progress:

   ```
   aws ec2 describe-export-tasks --export-task-ids <ExportTaskID>
   ```

![Check Export Task Status](/images/8/3.png?featherlight=false&width=90pc)

![S3 Bucket](/images/8/4.png?featherlight=false&width=90pc)

- Use the following command to check progress in table format:
```
for /l %i in (0,0,1) do @aws ec2 describe-export-tasks --export-task-ids export-i-3735a7cb27bdb401t --query "ExportTasks[0].[State,StatusMessage]" --output table & timeout /t 20 >nul
```
{{% notice tip %}}
You can modify the parameters as appropriate (such as **export-i-3735a7cb27bdb401t** replace with your **export-task-ids**)
{{% /notice %}}
![S3 Bucket](/images/8/5.png?featherlight=false&width=90pc)
![S3 Bucket](/images/8/6.png?featherlight=false&width=90pc)
4. After completion, the virtual machine file will be saved in the specified S3 bucket (**approximately 1 hour 40 minutes**).

![S3 Bucket](/images/8/7.png?featherlight=false&width=90pc)

#### Testing deployment of exported virtual machine

After downloading the disk image file (VMDK or VHD) to the on-premises system, you can deploy the virtual machine using this file on the corresponding virtualization platform (VMware or Hyper-V).