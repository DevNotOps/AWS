# AWS Hands-on Notes

My AWS CLI cheat sheet and AWS Cloud Quest lab write-ups: IAM, EC2, S3, RDS, EFS and static website hosting.

## 1. The project and the problem it solves

AWS has many services and long commands that are easy to forget. This repo keeps working command examples and step-by-step lab walkthroughs with screenshots, so I (and others learning) can repeat them.

## 2. Technologies and versions

- AWS CLI (v2 syntax)
- Services: IAM, EC2, S3, RDS, EFS, VPC / security groups
- Some CLI outputs were captured against a local emulator (account ID `000000000000`), so they match real AWS output format but did not create real resources.

## 3. Requirements and dependencies

- An AWS account for the console labs (AWS Cloud Quest labs run in a provided sandbox)
- AWS CLI installed and configured with `aws configure`

## 4. Install and run

```bash
aws --version
aws configure          # enter your own access key, secret and region
```

Then copy the commands from the notes in `README.md`. Replace the placeholders (`bucket_name`, `db_name`, key names, AMI ID) with your own values.

## 5. Environment variables and secrets

None are stored here. Do not commit access keys. Use `aws configure`, a profile, or `AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY` / `AWS_DEFAULT_REGION` in your own shell. The values in the examples (names, passwords, IDs) are placeholders.

## 6. How to use it

- `README.md`: CLI notes in order: contact info, IAM users, EC2 key pairs and instances, S3 (make bucket, list, upload, download, delete), and RDS.
- `aws-cloud-quest-labs/Cloud-Computing-Essentials/`: build a static website on an S3 bucket.
- `aws-cloud-quest-labs/file-system-in-the-cloud/`: create a security group for NFS and an EFS file system, then mount it from EC2.

## 7. Screenshots / demo

Each lab folder has an `images/` directory, and the screenshots are shown inline in that lab's README.

## 8. Tests

No automated tests. Run each command and compare with the sample output shown. Delete the resources afterwards to avoid charges.
