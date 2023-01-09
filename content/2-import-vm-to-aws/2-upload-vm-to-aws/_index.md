---
title : "Upload virtual machine to AWS"
date : "`r Sys.Date()`"
weight : 2
chapter : false
pre : " <b> 2.2 </b> "
---

In this step, we will use Amazon S3 to store the virtual machine file that has been exported from the virtualized environment.

{{% notice warning %}}
The name of the S3 Bucket must be unique and cannot match any existing names.
{{% /notice %}}

#### Create S3 bucket to store virtual machines

To create an S3 bucket, we perform the following steps:

1. Access the Amazon S3 Management console.
- In the navigation bar, select Buckets.
- Select **Create bucket** to create a new S3 bucket.

![ VMWare Workstation](/images/4/0001.png?featherlight=false&width=90pc)

2. On the Create bucket page, set the parameters for the S3 bucket.
- **Bucket name**: Enter the bucket name. This name must be unique and not duplicate. (Example: import-bucket-2023)
- **Region**: Select the storage region of the bucket.

![ VMWare Workstation](/images/4/0002.png?featherlight=false&width=90pc)

3. Uncheck **Block all public access** to allow public access. AWS will then issue a warning, and you select **I acknowledge that the current settings might result in this bucket and the objects within becoming public**.

![ VMWare Workstation](/images/4/0003.png?featherlight=false&width=90pc)

4. Select **Create bucket**.

![ VMWare Workstation](/images/4/0004.png?featherlight=false&width=90pc)

5. Successful bucket creation

![ VMWare Workstation](/images/4/0005.png?featherlight=false&width=90pc)

#### Upload virtual machine to S3 Bucket

1. After creating the bucket, we will proceed to upload the virtual machine file that we exported in the previous section.

- Access to the S3 bucket you created above. (Example: import-bucket-2023)
- In the **OObjects** section, select **Upload**

![ VMWare Workstation](/images/4/0006.png?featherlight=false&width=90pc)

2. Drag and drop the exported virtual machine file from the on-prem virtualization environment into the window or select Add files to select the virtual machine file. Then select **Upload**.
You create a virtual machine using VMWare Workstation, the virtual machine file in the example is Ubuntu-disk1.vmdk.


![ VMWare Workstation](/images/4/0009.png?featherlight=false&width=90pc)

3. It will take some time for the file to be uploaded to the S3 bucket.

![ VMWare Workstation](/images/4/00010.png?featherlight=false&width=90pc)