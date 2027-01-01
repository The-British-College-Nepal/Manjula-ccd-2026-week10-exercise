# Week 10 Terraform AWS EC2 Provisioning Evidence

Completed on 1 January 2027 using AWS CloudShell and Terraform v1.11.4.

- **Student Name:** Manjula Joshi
- **Student ID:** 77576093
- **AWS Region:** ap-southeast-2 (Sydney)
- **Instance Type:** t3.micro
- **Terraform Output `instance_id`:** i-0668f5bab994fd28d
- **Terraform Output `public_ip`:** 3.25.98.132
- **Terraform Output `website_url`:** http://3.25.98.132
- **Cleanup Confirmed (`terraform destroy` Complete):** Yes

## Reflection & Observations

1. Terraform formatting, validation and the Step 2 structural checks passed. The original successful plan in Sydney showed `Plan: 2 to add, 0 to change, 0 to destroy.` The default region (us-east-1) was denied by the AWS account policy, so I used Sydney. The first apply created security group `sg-02a07ee2b29fa48cf`, but AWS rejected t2.micro as not eligible for the account's Free Tier. I checked the eligible instance types and used t3.micro instead. The retry plan showed `Plan: 1 to add, 0 to change, 0 to destroy.` and the retry returned `Apply complete! Resources: 1 added, 0 changed, 0 destroyed.` The security group and EC2 instance were therefore created across the two attempts. I verified the live website using curl, which returned the heading: **Provisioned Automatically with Terraform on AWS EC2!**
2. The `terraform.tfstate` file records the resources Terraform manages and their actual AWS identifiers. Terraform uses it to compare current infrastructure with the configuration and decide what to create, change or destroy. It can contain sensitive infrastructure details, so it must not be committed to GitHub. The state was kept in CloudShell, separate from the repository.
3. The `user_data.sh` script ran when the EC2 instance first started. It installed Nginx, wrote the HTML page and enabled and started the service automatically. This removed the need to connect through SSH or install the web server manually.
4. In Week 2, provisioning through the AWS Console required manually selecting the AMI, instance type and security group. Terraform HCL describes the infrastructure in code, making the process repeatable, easier to review in Git and less likely to produce inconsistent configurations. The plan also shows the proposed changes before applying them.
5. The destroy plan showed `Plan: 0 to add, 0 to change, 2 to destroy.` Terraform reported `Destroy complete! Resources: 2 destroyed.` I checked the empty Terraform state list, confirmed the EC2 instance state was `terminated` using the AWS CLI, and confirmed that the security group no longer existed (`InvalidGroup.NotFound`). The recorded website URL is historical evidence and is no longer expected to be available.
