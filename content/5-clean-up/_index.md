+++
title = "Clean up resources"
date = 2021-06-22T09:29:03+07:00
weight = 5
chapter = false
pre = "<b>5. </b>"
+++

In this section, you will clean up resources on AWS Cloud to avoid incurring costs.
1. Delete the EC2 Instance created in the lab
    - Access **EC2 Management Console**
    - On the left navigation bar, select Intances
    - Select all EC2 Instances related to the lab.
    - Click Actions.
    - Click Manage Instance State.
    - Select Terminate.
    - Click Change State.
8. Delete the Security Group created with EC2 Instance
    - Access **EC2 Management Console**
    - On the left navigation bar, select Security Groups
    - Select all Security Groups related to the lab.
    - Click Actions.
    - Click Delete security groups
    - Click Delete
2. Delete AMI
    - Access **EC2 Management Console**
    - On the left navigation bar, select AMIs
    - Select the AMI related to the lab.
    - Click Actions.
    - Click Deregister.
    - Click Continue.
3. Delete S3 Bucket
    - Access **S3 Management Console**
    - On the left navigation bar, select Buckets
    - Select the Bucket related to the lab and delete all the content. Or, tick the Bucket related to the card and select Empty.
    - When you see the Empty Bucket prompt, type *permanently delete* in the empty box.
    - Select Exit.
    - Tick the Bucket that has just been deleted and select Delete.
    - When you get the Delete bucket prompt, type the name of the bucket you want to delete in the empty box.
    - Select Delete Bucket.
    - Repeat until all buckets related to the post are deleted.
4. With the IAM Role **vmimport**, you can keep it for future use.