---
title : "Upload virtual machine to AWS"
date : "`r Sys.Date()`"
weight : 2
chapter : false
pre : " <b> 2.2 </b> "
---

#### Storing Virtual Machine Files in Amazon S3

In this step, we will use Amazon S3 to store the virtual machine file that has been exported from the virtualized environment.

> **Note:** The name of the S3 Bucket must be unique and cannot match any existing names.

#### Create S3 Bucket to Store Virtual Machines

To create an S3 bucket, follow these steps:

1. Access the Amazon S3 Management console:
   - In the navigation bar, select **Buckets**.
   - Click on **Create bucket** to create a new S3 bucket.

   ![VMWare Workstation](/images/4/0001.png?featherlight=false&width=90pc)

2. On the Create bucket page, set the parameters for the S3 bucket:
   - **Bucket name**: Enter a unique bucket name (e.g., import-bucket-2023).
   - **Region**: Select the storage region of the bucket.

   ![VMWare Workstation](/images/4/0002.png?featherlight=false&width=90pc)

3. Uncheck **Block all public access** to allow public access. AWS will issue a warning; acknowledge it by selecting **I acknowledge that the current settings might result in this bucket and the objects within becoming public**.

   ![VMWare Workstation](/images/4/0003.png?featherlight=false&width=90pc)

4. Select **Create bucket**.

   ![VMWare Workstation](/images/4/0004.png?featherlight=false&width=90pc)

5. You will see a confirmation message indicating successful bucket creation.

   ![VMWare Workstation](/images/4/0005.png?featherlight=false&width=90pc)

#### Upload Virtual Machine to S3 Bucket

1. After creating the bucket, proceed to upload the virtual machine file exported in the previous section:
   - Access the S3 bucket you created (e.g., import-bucket-2023).
   - In the **Objects** section, click on **Upload**.

   ![VMWare Workstation](/images/4/0006.png?featherlight=false&width=90pc)

2. Drag and drop the exported virtual machine file from the on-prem virtualization environment into the window, or select **Add files** to choose the virtual machine file. Then click on **Upload**. For example, if you created a virtual machine using VMWare Workstation, the virtual machine file might be named `Ubuntu-disk1.vmdk`.

   ![VMWare Workstation](/images/4/0009.png?featherlight=false&width=90pc)

3. It may take some time for the file to be uploaded to the S3 bucket.

   ![VMWare Workstation](/images/4/00010.png?featherlight=false&width=90pc)
