---
title: "Upload virtual machine to AWS"
date: "2025-10-23"
weight: 2
chapter: false
pre: " <b> 2.2 </b> "
---

#### Storing Virtual Machine Files in Amazon S3

In this step, we will use Amazon S3 to store the virtual machine files that have been exported from the on-premises virtualization environment.

> **Note:** The S3 bucket name must be globally unique and cannot duplicate any existing bucket names.

#### Create S3 Bucket to Store Virtual Machines

To create an S3 bucket, follow these steps:

1. Access the Amazon S3 console.
   - In the navigation bar, select **Buckets**.
   - Click **Create bucket** to create a new S3 bucket.

   ![Amazon S3 Console](/images/4/1.png?featherlight=false&width=90pc)

2. On the Create bucket page, configure the S3 bucket parameters:
   - **Bucket name:** Enter a name for the bucket. This name must be globally unique. (Example: ```import-bucket-2025-1a```)
   

   ![Create Bucket](/images/4/2.png?featherlight=false&width=90pc)

3. Uncheck **Block all public access** to allow public access. AWS will display a warning, select **I acknowledge that the current settings might result in this bucket and the objects within becoming public**.

   ![Public Access Settings](/images/4/3.png?featherlight=false&width=90pc)
   ![Create Bucket Button](/images/4/4.png?featherlight=false&width=90pc)

4. Click **Create bucket**.

   ![Bucket Created](/images/4/5.png?featherlight=false&width=90pc)

5. The bucket is created successfully.

   ![Upload to S3](/images/4/6.png?featherlight=false&width=90pc)

### Upload Virtual Machine to S3 Bucket

1. After creating the bucket, we will upload the virtual machine files that were exported from the on-premises virtualization environment.

   - Access the S3 bucket you just created. (Example: import-bucket-2023)
   - In the **Objects** section, click **Upload**.

   ![Upload to S3](/images/4/7.png?featherlight=false&width=90pc)

2. Drag and drop the virtual machine files into this window or click **Add files** to select the virtual machine files. Then click **Upload**.
   In this example, we created a virtual machine using VMware Workstation, and the virtual machine file is Ubuntu-disk1.vmdk.

   ![Select Files](/images/4/8.png?featherlight=false&width=90pc)
![Upload Progress](/images/4/9.png?featherlight=false&width=90pc)
3. The file upload process to the S3 bucket will take some time (approximately 40-60 minutes).

   
   ![Upload to S3](/images/4/10.png?featherlight=false&width=90pc)
   ![Upload to S3](/images/4/11.png?featherlight=false&width=90pc)
