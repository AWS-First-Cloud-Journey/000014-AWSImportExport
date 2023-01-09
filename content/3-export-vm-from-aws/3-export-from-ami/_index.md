---
title : "Export virtual machine from AMI"
date : "`r Sys.Date()`"
weight : 3
chapter : false
pre : " <b> 3.3 </b> "
---

#### Export virtual machine from EC2 AMI

To export virtual machines for deployment to virtualized environments, AWS supports exporting from AMI through the use of the AWS CLI.

1. Please access the EC2 Management console to get the AMI ID information to export.

![ VMWare Workstation](/images/8/0006.png?featherlight=false&width=90pc)

2. Run the command aws ec2 export-image to launch the process of exporting the AMI to the desired format for your virtualized environment.

- --image-id: The AMI ID retrieved from the list of EC2 instances.
- --disk-image-format: Virtual machine hard disk/virtual machine file format (e.g. vmdk or vhdx)
- --s3-export-location: Specify the location of the exported file:
- S3 bucket storage (eg import-bucket-2021)
- Storage path in the bucket (eg export/)

![ VMWare Workstation](/images/9/0001.png?featherlight=false&width=90pc)

3. It will take some time to be able to export the AMI to a VHD file used for deployment on a Hyper-V virtualized environment (or a VMDK file if you use VMWare Workstation). You can use the aws ec2 describe-export-image-tasks command to check the export progress.

```
aws ec2 describe-export-image-tasks --export-image-task-ids <YourExportImageTaskID>
```

![ VMWare Workstation](/images/9/0001.png?featherlight=false&width=90pc)

4. Once done, you will have the virtual machine's disk file stored in the S3 bucket.

![ VMWare Workstation](/images/8/0005.png?featherlight=false&width=90pc)


#### Deployment of exported virtual machine

After downloading the vhd hard disk file to the on-premise system, you can try to deploy the virtual machine using this vhd file.