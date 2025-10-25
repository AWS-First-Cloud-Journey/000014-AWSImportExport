---
title: "Import virtual machine to AWS"
date: "2025-10-23"
weight: 3
chapter: false
pre: " <b> 2.3 </b> "
---

In this step, you will create an IAM role named **vmimport** and import the virtual machine that was uploaded to the Amazon S3 bucket in the previous step into an Amazon Machine Image (AMI). The entire process will be performed using the AWS Command Line Interface (CLI).

### Create IAM role vmimport
![ VMWare Workstation](/images/5/1.png?featherlight=false&width=90pc)
Before importing the virtual machine into AWS, you need to create the necessary IAM role.

1. Create a file named ```trust-policy.json``` to allow the VM Import/Export service to assume the vmimport role:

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

2. Use the AWS CLI create-role command to create the vmimport IAM role and assign the trust policy:

```
aws iam create-role --role-name vmimport --assume-role-policy-document "file://E:\trust-policy.json"
```
![ VMWare Workstation](/images/5/2.png?featherlight=false&width=90pc)
![ VMWare Workstation](/images/5/3.png?featherlight=false&width=90pc)
3. Check the created role in the IAM console.
![ VMWare Workstation](/images/5/3.1.png?featherlight=false&width=90pc)
4. View the Trust relationships of the role.
![ VMWare Workstation](/images/5/3.2.png?featherlight=false&width=90pc)
5. Create a file ```role-policy.json``` containing the necessary IAM policies:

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


6. Attach the policy to the vmimport role using the AWS CLI put-role-policy command:

```
aws iam put-role-policy --role-name vmimport --policy-name vmimport --policy-document "file://E:\role-policy.json"
```
![ VMWare Workstation](/images/5/4.png?featherlight=false&width=90pc)

7. Check the role permissions in the IAM console.
![ VMWare Workstation](/images/5/4.1.png?featherlight=false&width=90pc)
### Import virtual machine to AMI

Use the AWS CLI to import the virtual machine to AMI:

{{% notice warning %}}
Ensure that the on-premise virtual machine does not use UEFI boot as Amazon EC2 does not support it.
{{% /notice %}}

{{% notice warning %}}  
For Linux virtual machines, check the kernel version supported by AWS. Refer to [OS requirements](https://docs.aws.amazon.com/vm-import/latest/userguide/vmie_prereqs.html#vmimport-operating-systems).
{{% /notice %}}

1. Run the AWS CLI ec2 import-image command:

```
aws ec2 import-image --description "VM Image" --disk-containers Format=vmdk,UserBucket="{S3Bucket=import-bucket-2025-1a,S3Key=Unbutu-disk1.vmdk}"
```
![ VMWare Workstation](/images/5/5.png?featherlight=false&width=90pc)

![ VMWare Workstation](/images/5/7.png?featherlight=false&width=90pc)
2. The import process may take 5-10 minutes depending on the virtual machine size.

3. After completion, the new AMI will appear in the AMIs list with the AMI name being the task ID.

4. Check to ensure the Amazon EBS volume is not encrypted. 

![ VMWare Workstation](/images/5/8.png?featherlight=false&width=90pc)