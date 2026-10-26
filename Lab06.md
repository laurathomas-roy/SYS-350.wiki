# Module 6: Local AWS with floci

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