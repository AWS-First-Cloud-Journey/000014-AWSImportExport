---
title: "Setting up S3 bucket ACL"
date: "2025-10-23"
weight: 1
chapter: false
pre: "<b> 3.1 </b>"
---

#### Guide to storing Export files on Amazon S3 Bucket

When exporting instances from AWS environment to other virtualization environments, storing them on S3 bucket is very important.

#### Step 1: Create S3 Bucket to store Export files

- Access [Amazon S3 Management Console](https://console.aws.amazon.com/s3/).
- In the navigation pane, select **Buckets**.
- Click **Create bucket** to create a new S3 bucket.
- On the Create bucket page, enter the necessary information:
  - **Bucket name**: Enter a name for the bucket. The name must be globally unique. Example: `export-bucket-2025-1a`
  

   ![Illustration](/images/7/1.png?featherlight=false&width=90pc)

#### Step 2: Configure Block Public Access and Permissions

1. Uncheck **Block all public access** to allow public access. AWS will display a warning, you need to select **I acknowledge that the current settings might result in this bucket and the objects within becoming public**.

   ![Illustration](/images/7/2.png?featherlight=false&width=90pc)
   ![Illustration](/images/7/3.png?featherlight=false&width=90pc)

2. Click **Create bucket**.

   ![Illustration](/images/7/4.png?featherlight=false&width=90pc)

#### Step 3: Configure Access Control List (ACL)

1. Select **Bucket owner enforced** in the **Object Ownership** section.

   ![Illustration](/images/7/5.png?featherlight=false&width=90pc)
    ![Illustration](/images/7/6.png?featherlight=false&width=90pc)

2. Enable **ACLs**, then click **Save changes**.

   ![Illustration](/images/7/7.png?featherlight=false&width=90pc)
   ![Illustration](/images/7/8.png?featherlight=false&width=90pc)

3. Click **Add grantee**.

   ![Illustration](/images/7/9.png?featherlight=false&width=90pc)

4. Enter **Canonical ID** and select **Write** Objects and **Read** bucket ACL permissions, then click **Save changes**.

   ![Illustration](/images/7/10.png?featherlight=false&width=90pc)
   

5. Add **Bucket Policy** 

 - Go to S3 → Bucket → Permissions → Bucket policy → Edit.

 - Paste the following minimum policy (change bucket name and prefix accordingly):
```json

{
  "Version":"2012-10-17",
  "Statement":[
    {
      "Sid":"AllowVmImportExportToWrite",
      "Effect":"Allow",
      "Principal":{"CanonicalUser":"c4d8eabf8db69dbe46bfe0e517100c554f01200b104d59cd408e777ba442a322"},
      "Action":[ "s3:GetBucketAcl", "s3:PutObject" ],
      "Resource":[
        "arn:aws:s3:::export-bucket-2025-1a",
        "arn:aws:s3:::export-bucket-2025-1a/exports/*"
      ]
    }
  ]
}

```
![Illustration](/images/7/12.png?featherlight=false&width=90pc)
![Illustration](/images/7/13.png?featherlight=false&width=90pc)
![Illustration](/images/7/14.png?featherlight=false&width=90pc)


**Note**: Canonical ID will vary depending on AWS Region. Below is the list of Canonical IDs for user `vm-import-export@amazon.com` by region.

#### List of Canonical IDs for user vm-import-export@amazon.com by AWS Region:

> **Africa (Cape Town)**  
> `3f7744aeebaf91dd60ab135eb1cf908700c8d2bc9133e61261e6c582be6e33ee`
> 
> **Asia Pacific (Hong Kong)**  
> `97ee7ab57cc9b5034f31e107741a968e595c0d7a19ec23330eae8d045a46edfb`
> 
> **Europe (Milan)**  
> `04636d9a349e458b0c1cbf1421858b9788b4ec28b066148d4907bb15c52b5b9c`
> 
> **Middle East (Bahrain)**  
> `aa763f2cf70006650562c62a09433f04353db3cba6ba6aeb3550fdc8065d3d9f`
> 
> **China (Beijing)**  
> `834bafd86b15b6ca71074df0fd1f93d234b9d5e848a2cb31f880c149003ce36f`
> 
> **AWS GovCloud (US)**  
> `af913ca13efe7a94b88392711f6cfc8aa07c9d1454d4f190a624b126733a5602`
> 
> **Other Regions**  
> `c4d8eabf8db69dbe46bfe0e517100c554f01200b104d59cd408e777ba442a322`
