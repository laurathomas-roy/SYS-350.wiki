# Module 8: Local AWS with floci

[code for this lab](https://github.com/laurathomas-roy/SYS-350/tree/master/mod8)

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

I then implemented the following Terraform configuration into `main.tf`:

<img width="596" height="747" alt="image" src="https://github.com/user-attachments/assets/fb58009d-0709-4e42-9f85-ee4a6f227158" />

After saving, I went to the terminal and fetched both pages from the bucket:

<img width="709" height="259" alt="image" src="https://github.com/user-attachments/assets/64e96af3-4154-41fd-85d5-3caba96d3314" />

<img width="855" height="242" alt="image" src="https://github.com/user-attachments/assets/366033ad-14f5-47eb-a180-cf48ac756fef" />

<img width="712" height="76" alt="image" src="https://github.com/user-attachments/assets/4f700766-e5e6-44d6-a4f7-0391cc0122d9" />

<img width="832" height="343" alt="image" src="https://github.com/user-attachments/assets/be5a9b3b-dd8a-4197-8dff-a365970d64e5" />

<img width="876" height="186" alt="image" src="https://github.com/user-attachments/assets/96e6125d-887f-43e7-9a17-42ab89fce19d" />

From this, I am able to learn more about the S3 bucket lifecycle, website hosting configuration, and uploading local files with `source` and `source_hash`.

## DynamoDB and Lambda

Lambda is responsible for running application code in response to events without requiring any server management. DynamoDB stores application data in a managed NoSQL database. Together, they can create a simple serverless application!

Starting off, I am going to create a lambda directory, as well as create a deployment package:

<img width="474" height="87" alt="image" src="https://github.com/user-attachments/assets/46d61584-e3c1-4fd9-a1b3-257f18aecb4c" />

<img width="786" height="64" alt="image" src="https://github.com/user-attachments/assets/1efdc01f-6aba-4dc7-a499-83b79f4288d3" />

In my terraform configuration, I added the following resources to support my lambda configuration:

<img width="492" height="625" alt="image" src="https://github.com/user-attachments/assets/9df6ab20-a33a-4b1a-bd1e-6b83c6f6c76b" />

Once I saved the configuration, I applied the changes and verified resources:

<img width="886" height="342" alt="image" src="https://github.com/user-attachments/assets/b4c6c91f-8da0-4e95-9716-66df6de2959a" />

<img width="884" height="184" alt="image" src="https://github.com/user-attachments/assets/6459c17d-210f-44dd-a605-1e77b05b9196" />

As of now, there are several services available, all with different Terraform resources and use cases:

- S3: Object storage and static website (`aws_s3_bucket`)
- DynamoDB: NoSQL database (`aws_dynamodb_table`)
- Lambda: Serverless functions (`aws_lambda_function`)
- RDS: PostreSQL/MySQL database (`aws_db_instance`)
- IAM: Access control (`aws_iam_role`)

## EC2 Instances

### EC2 in floci

The EC2 service in floci will implement the whole control plane, including VPCs, subnets, security groups, EBS volumes, AMIs and instances. Calling `RunInstances` will boot a Docker container from floci. Each instance will publish an SSH port on the host, starting at 2200 and incrementing.

### Adding the EC2 Endpoint

Going back into my Terraform Config, I added `ec2` to the `endpoints` block:

<img width="346" height="130" alt="image" src="https://github.com/user-attachments/assets/c01a1783-06ed-46de-8253-f963912ed0bc" />

I also configured floci to resolve a real AMI, looking up the latest Amazon Linux AMI:

<img width="451" height="193" alt="image" src="https://github.com/user-attachments/assets/1cd3b97c-8298-4d1c-88ab-d92b3bd55a7f" />

Lastly, I implemented a security group allowing inbound HTTP, then launching an instance using the reoslved AMI:

<img width="514" height="505" alt="image" src="https://github.com/user-attachments/assets/1be7570d-f0c8-488a-ab96-e448f3a29cbd" />

Now, to deploy and verify!

<img width="695" height="177" alt="image" src="https://github.com/user-attachments/assets/48651abf-daa6-4283-9549-c9dbec552f2a" />

<img width="881" height="275" alt="image" src="https://github.com/user-attachments/assets/50f1124a-77cb-43b1-9289-f0f41adb68e4" />

<img width="891" height="405" alt="image" src="https://github.com/user-attachments/assets/bbe54efa-08bd-44aa-9632-0bc3a72d596b" />

### SSH into the Instance

As mentioned, floci implements SSH capabilities through registered key pairs injected at launch.  I an first going to generate a throwaway ED25519 key pair:

<img width="682" height="75" alt="image" src="https://github.com/user-attachments/assets/29e1ba79-ff30-437c-9462-ccc8dd3a2cdc" />

Next, I appended the key pair resource, then added a line to `aws_instance.web`:

<img width="506" height="275" alt="image" src="https://github.com/user-attachments/assets/b607db2f-801a-41dd-acbe-14ee8f4d3c81" />

Lastly, I applied and logging into the published SSH port:

<img width="881" height="145" alt="image" src="https://github.com/user-attachments/assets/92307645-85ec-4d6a-b9a1-fa9884a0fe7b" />

<img width="890" height="403" alt="image" src="https://github.com/user-attachments/assets/91f881bd-b926-4f62-aaed-c430f53f34e7" />

## RDS Databases

floci's RDS service runs real database containers. When you create a PostgreSQL instance, floci starts a PostgreSQL Docker container. You connect to it with a standard client and run real SQL. It is not a mock. The default engine images are `postgres:16-alpine` for PostgreSQL and `mysql:8.0` for MySQL.

### Creating a PostgreSQL Instance

I added the `rds` endpoint to my provider and then created the database:

<img width="367" height="148" alt="image" src="https://github.com/user-attachments/assets/0c95adb7-adb0-42bd-a962-eb83cc3da137" />

<img width="461" height="351" alt="image" src="https://github.com/user-attachments/assets/bc40f082-9c34-44e8-96ee-dce1462c5162" />

And apply and verify:

<img width="806" height="189" alt="image" src="https://github.com/user-attachments/assets/c8308e03-06ef-4aaf-8751-8c3669a34793" />

<img width="880" height="255" alt="image" src="https://github.com/user-attachments/assets/ec99f5b8-26bf-41ad-b55d-742c27b1cd96" />

<img width="595" height="62" alt="image" src="https://github.com/user-attachments/assets/bed79704-ec3e-459d-b4f7-5e9150cbe868" />

Lastly, I will connect with psql:

<img width="874" height="331" alt="image" src="https://github.com/user-attachments/assets/54743c7d-9f23-4b14-a749-aae4a9240d0a" />

## PHP and Apache on EC2

In `main.tf`, I added the PHP instance resource:

<img width="701" height="481" alt="image" src="https://github.com/user-attachments/assets/995e20bb-daf9-460c-a154-5fe998114a8f" />

I then applied and tested the page:

<img width="867" height="205" alt="image" src="https://github.com/user-attachments/assets/471aa069-e854-4831-a4ed-06879ebc5052" />

**this concludes my work for this lab.**

## Reflection

- This lab was an interesting experience to learn more about the implementation of floci using terraform and docker. However, I do not feel that I learned much about how AWS or floci work, but rather told how to implement it. I would like to be able to learn more about the capabilities and resources of AWS/floci. Overall, though, this was a great lab for displaying how simple it is to implement these resources into an environment.