---
title : "Setting up S3 bucket ACL"
date : "`r Sys.Date()`"
weight : 1
chapter : false
pre : " <b> 3.1 </b> "
---

When we export instances from AWS to virtualized environment formats, we will have to store them on the S3 bucket.

This process will be performed by the default AWS user vm-import-export@amazon.com. Therefore, you need to assign permissions to this user on the S3 bucket via the ACL.

1. Create an s3 bucket to store **export**.

   - Access the Amazon S3 Management console.
   - In the navigation bar, select Buckets.
   - Select Create bucket to create a new S3 bucket.
   - On the Create bucket page, set the parameters for the S3 bucket.
   - Bucket name: Enter the bucket name. This name must be unique and not duplicate. (Ex: import-bucket-2021)
   - Region: Select the storage region of the bucket.

![ VMWare Workstation](/images/7/0001.png?featherlight=false&width=90pc)

2. Uncheck **Block all public access** to allow public access. AWS will then issue a warning, and you select **I acknowledge that the current settings might result in this bucket and the objects within becoming public**.

![ VMWare Workstation](/images/7/0002.png?featherlight=false&width=90pc)

3. Select **Create bucket**.

![ VMWare Workstation](/images/7/0003.png?featherlight=false&width=90pc)

4. Finish creating the bucket.

![ VMWare Workstation](/images/7/0004.png?featherlight=false&width=90pc)

5.Edit **Access control list(ACL)**. Select **bucket owner enforced**

![ VMWare Workstation](/images/7/0005.png?featherlight=false&width=90pc)

6. Select **ACLs enabled**, select **Save changes**.

![ VMWare Workstation](/images/7/0006.png?featherlight=false&width=90pc)

7. Select **Add grantee**

![ VMWare Workstation](/images/7/0007.png?featherlight=false&width=90pc)

8. Enter **Canonical ID** and select **Write** Objects and **Read** of the **Bucket ACL**. Then select **Save changes**.

![ VMWare Workstation](/images/7/0008.png?featherlight=false&width=90pc)

{{% notice note %}}
In Grantee content, for each different Region, we have different Canonical IDs depending on each Region. The list of Canonical IDs is listed below.
{{% /notice %}}


#### Canonical ID list of user vm-import-export@amazon.com by Region:

> **Africa (Cape Town)**  
> ```3f7744aeebaf91dd60ab135eb1cf908700c8d2bc9133e61261e6c582be6e33ee```
> 
> **Asia Pacific (Hong Kong)**  
> ```97ee7ab57cc9b5034f31e107741a968e595c0d7a19ec23330eae8d045a46edfb```
> 
> **Europe (Milan)**  
> ```04636d9a349e458b0c1cbf1421858b9788b4ec28b066148d4907bb15c52b5b9c```
> 
> **Middle East (Bahrain)**  
> ```aa763f2cf70006650562c62a09433f04353db3cba6ba6aeb3550fdc8065d3d9f```
> 
> **China (Beijing)**  
> ```834bafd86b15b6ca71074df0fd1f93d234b9d5e848a2cb31f880c149003ce36f```
> 
> **AWS GovCloud (US)**  
> ```af913ca13efe7a94b88392711f6cfc8aa07c9d1454d4f190a624b126733a5602```
> 
> **All other Regions**  
> ```c4d8eabf8db69dbe46bfe0e517100c554f01200b104d59cd408e777ba442a322```