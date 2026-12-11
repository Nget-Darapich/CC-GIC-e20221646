# Cloud Lab 6 Submission — S3 Events with AWS Lambda

Copy this template to `cc-lab-YOUR_ID/lab6/README.md` in your own repository. Follow [the instructions](lab6-instruction.md). Put your screenshots in `lab6/images/` and your function code in `lab6/lambda_function.py`.

- **Student name:** Nget Darapich
- **Student ID:** e20221646
- **Learner Lab user name:** voclabs/user5622976=NGET_DARAPICH
- **Bucket name:** my-bucket-428411048780
- **Date completed:** 11 December 2026

---

## Files sorted by type

![Uploaded file moved into its type folder](images/01-s3-organized.png)

Which files did you upload, and which folders did the function create?

## CloudWatch logs

![CloudWatch log events](images/02-cloudwatch-logs.png)

## Function code

My function code is in [lambda_function.py](lambda_function.py).

---

## Questions

1. Describe, step by step, what happens from the moment you click **Upload** until the log line appears in CloudWatch. Name each AWS service involved.
2. Why was the trigger limited to **PUT** events? What would happen with **All object create events**?
3. The function uses `LabRole`. Which two permissions does this role need for the function to work?
4. You never started or stopped a server in this lab. Who runs your code, and what do you pay for?

## Answers

## 1. What Happens From Upload to CloudWatch Log
1. Upload a file to **Amazon S3** (`PUT`).
2. The S3 trigger fires and calls **AWS Lambda**.
3. **AWS Lambda** uses **AWS IAM** (`LabRole`) for permissions.
4. Lambda copies the file into its type folder (like `png/`) and deletes the original in **Amazon S3**.
5. Lambda lists/counts files per folder in **Amazon S3** and `print()`s the result.
6. **Amazon CloudWatch** saves that `print()` message with a timestamp.

**Services involved:** Amazon S3, AWS Lambda, AWS IAM, and Amazon CloudWatch.

## 2. Why Only **PUT** Events?
- Uploading a file is a `PUT` event, while copying a file inside S3 is not. Using `PUT` stops Lambda from triggering itself again when it copies the file into a folder.
- **All object create events** would trigger Lambda again on the copy. With this code, it tries to copy a file onto itself and fails/retries (or could loop infinitely with different code).

## 3. Two Permissions `LabRole` Needs
1. **Amazon S3 permissions:** List/read objects and copy/delete objects in the bucket.
2. **Amazon CloudWatch Logs permissions:** Create log streams/groups and write logs.

## 4. Who Runs It & What You Pay For
- **Who runs it:** **AWS** runs the code on **AWS Lambda**—you do not manage or start/stop servers.
- **What you pay for:** You pay for **the AWS services used and actions allowed** mainly **Lambda** runtime/requests and **S3** storage/requests (while **IAM** is free).

## Problems and how I solved them (optional)

## AI note (optional)

One suggestion an AI tool gave you and how you checked it.

## Clean up

- [x] Lambda function deleted.
- [x] S3 bucket emptied and deleted.
