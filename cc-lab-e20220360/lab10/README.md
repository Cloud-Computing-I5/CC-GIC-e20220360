# Cloud Lab 10 Submission — Infrastructure as Code

- **Student name:** LOU Chumdararith
- **Student ID:** e20220360
- **Learner Lab user name:** voclabs/user4518472=LOU_Chumdararith
- **Where I ran Terraform:** AWS CloudShell (`linux_amd64`, Terraform v1.10.5, `hashicorp/aws` v5.100.0)
- **Date completed:** 2026-12-23

---

## Part 10.1 — AWS CloudFormation

### Stack created

![](images/01-cf-resources.png)

![](images/02-cf-outputs.png)

![](images/03-cf-browser.png)

### Stack updated

![](images/04-cf-updated-resources.png)

![](images/05-cf-updated-outputs.png)

![](images/06-cf-second-browser.png)

Templates: [original](cloudformation/CloudFormation_Lab_Template.yaml) · [updated](cloudformation/CloudFormation_Lab_Updated_Template.yaml)

---

## Part 10.2 — Terraform

### S3 bucket, object and policy

![](images/07-tf-s3-apply.png)

![](images/08-tf-object-apply.png)

![](images/09-tf-s3-ls.png)

![](images/10-tf-bucket-policy.png)

### Lambda function and function URL

![](images/11-tf-lambda-apply.png)

![](images/12-tf-function-url.png)

![](images/13-tf-function-url-browser.png)

### EC2 instance

![](images/14-tf-security-group.png)

![](images/15-tf-public-ip.png)

![](images/16-tf-react-app.png)

My Terraform code: [main.tf](terraform/main.tf) · [lambda.py](terraform/lambda.py) · [index.html](terraform/index.html)

---

## Questions

1. In the Changeset preview, `SecondInstance` and `SecondSecurityGroup` were marked **Add**, and `Instance` was marked **Modify** with Replacement set to **Conditional**. After the update finished, `Instance` kept the exact same physical ID (`i-0d61c0a39c82f913e`), so it was modified in place instead of replaced.
2. Deleting one stack removes every resource it created together in the right order, so I don't have to hunt down each EC2 instance and security group by hand. It's also way less likely I forget something and get billed for it later.
3. I had to run `terraform init` again because the Lambda step added a new `data "archive_file"` block, which needs the `archive` provider plugin. Terraform won't run `apply` until `init` downloads that new provider.
4. `terraform.tfstate` tracks every resource Terraform manages along with its real AWS IDs, attributes, and sometimes sensitive values like secrets or passwords. It shouldn't go in Git because anyone reading the repo could see sensitive data and teammates could mess up the state if they push conflicting copies.
5. Without `depends_on`, Terraform might try to set the `public-read` ACL before turning off Block Public Access or setting object ownership to `BucketOwnerPreferred`. That makes AWS reject the ACL call with an access error.
6. Both CloudFormation and Terraform let me describe AWS resources in text files and spin them up or tear them down in one step. The main difference I noticed is CloudFormation runs inside AWS and only works with AWS, while Terraform runs from my terminal (or CloudShell), uses its own state file, and works with lots of different providers.

## Problems and how I solved them

- When I ran `terraform apply` for `resource "aws_s3_bucket"`, both `hashicorp/aws` v6.75.0 and v4.67.0 failed because the Learner Lab SCP blocks `s3:GetBucketObjectLockConfiguration`. The bucket had already been created before that read call, so I switched it to `data "aws_s3_bucket"` and managed ownership controls, public access block, ACL, object, and policy with Terraform.
- The Lambda function URL returned `Internal Server Error` right after `terraform apply`, then worked fine and returned the HTML page a few seconds later once permissions settled.

## Clean up

- [ ] Stack `cf-lab-stack` deleted.
- [ ] `terraform destroy` finished with *Destroy complete*.
