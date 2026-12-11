# Cloud Lab 6 Submission — S3 Events with AWS Lambda

- **Student name:** LOU Chumdararith
- **Student ID:** e20220360
- **Learner Lab user name:** voclabs/user4518472=LOU_Chumdararith
- **Bucket name:** my-bucket-667191010432
- **Date completed:** 2026-12-11

---

## Files sorted by type

![Uploaded file moved into its type folder](images/01-s3-organized.png)

## CloudWatch logs

![CloudWatch log events](images/02-cloudwatch-logs.png)


## Function code

My function code is in [lambda_function.py](lambda_function.py).

---

## Questions

1. When I click **Upload**, the file goes into the bucket (Amazon S3), and S3 creates an `ObjectCreated:Put` event. The bucket has a notification pointing at my function, so S3 sends the event to AWS Lambda. Lambda runs the function with `LabRole`. The function reads the bucket name and key from the event, calls S3 again to copy the object into `<type>/` and delete the original, then lists the bucket and prints one `We have N type file(s).` line per folder. Lambda sends that output to Amazon CloudWatch Logs, and it shows up in the log group `/aws/lambda/educative-lambda-function`.
2. The function writes into the same bucket that triggers it. An upload is a PUT event, and the function's `copy_object` is a Copy event, so a PUT-only trigger doesn't fire again for the function's own copy. With **All object create events**, every copy would start the function again. In this code the second run tries to copy the object onto itself, S3 refuses, and Lambda retries. If the code wrote a new key each time, it would loop forever and the bill would grow.
3. The role needs access to S3 (`s3:GetObject`, `s3:PutObject`, `s3:DeleteObject` for the copy and delete, and `s3:ListBucket` for `list_objects_v2`), and permission to write to CloudWatch Logs (`logs:CreateLogGroup`, `logs:CreateLogStream`, `logs:PutLogEvents`) so the `print` output gets stored.
4. AWS runs it. Lambda starts an execution environment when an event arrives, runs the function and shuts it down, so I never touch a server. I pay for invocations and compute time (duration times memory; one run here took about 450 ms at 128 MB), plus a little for S3 and log storage. When the function is idle, it costs nothing.


## Clean up

- [x] Lambda function deleted.
- [x] S3 bucket emptied and deleted.
