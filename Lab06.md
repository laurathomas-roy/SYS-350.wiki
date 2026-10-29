# Module 8: Local AWS with floci

Knowing how to work with and utilize AWS is an incredibly valuable skill to have, and is currently in high demand. However, having the ability to learn these skills can have barriers:

- Running RDS, Lambda, and S3 in a test environment can be **expensive**
- It is **complex**: IAM users, billing alerts, region selection, etc.
- As a student, it can be very easy to create expensive resources, compromising **safety**

As a solution to this, we will be trying out [floci](https://floci.io/) in this lab, which is a local AWS emulator that has the capability of emulating **119 AWS services**.

### AWS Services Utilized in the Module

Within this lab, we will be using six core AWS services:

<!-- obsidian -->
Service | What it is on AWS
-- | --
S3 (Simple Storage Device) | Object storage. Files, called objects, live in buckets and are addressed by URL; S3 can also host static websites
DynamoDB | Managed NoSQL database for key-value and document data at any scale
Lambda | Serverless functions. You upload code and AWS runs it per request; there are no servers to provision or patch
EC2 (Elastic Compute Cloud) | Virtual machines on demand, called instances, billed by the second
RDS (Relational Database Service) | Managed relational databases. PostgreSQL and MySQL run on AWS-managed hardware with automated backups and patching
IAM (Identity and Access Management) | Roles and policies that control which principals may call which AWS APIs

## Installing floci

floci will run as a single Docker container (`floci/floci` on Docker hub).

<img width="453" height="211" alt="image" src="https://github.com/user-attachments/assets/b9b89f8f-ba7a-43c1-b24d-a5acd7f725b0" />

The `7001` port mapping will make the Lesson 7 database reachable from my host. `FLOCI_SERVICES_UI_ENABLED` skips floci's web consoles so it does not attempt to pull a second image at startup. Now, to start floci and verify it is running!

<img width="879" height="356" alt="image" src="https://github.com/user-attachments/assets/331ddf61-17e1-4fd2-8a4a-bdd76f2fbb7b" />

## Terraform Provider Configuration

flcoi will be implementing the AWS API using the `hashicorp/aws` source. The only difference is that instead of having it pointed at AWS, I will be pointing it at localhost!

<img width="410" height="584" alt="image" src="https://github.com/user-attachments/assets/43d3816e-3263-4978-bc17-e3cfaee8239b" />

## S3 Static Website

In this section, I will aim to create an S3 bucket with static website hosting. I will then upload the sites files into the bucket. First, I will create the website files! I created a site directory in my mod8 directory with two pages: `error.html` and `index.html`.

<img width="597" height="154" alt="image" src="https://github.com/user-attachments/assets/96646efc-5be3-4df5-b26f-ebfb7b0a4a2d" />

<img width="627" height="149" alt="image" src="https://github.com/user-attachments/assets/3bad1de4-3240-4725-9b08-d22aef1598be" />



