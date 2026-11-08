# Module 9: Terraform CI CD on Github Actions

[code for this lab](https://github.com/laurathomas-roy/SYS-350/tree/master/mod9)

## CI/CD for Terraform

CI/CD, or continuous integration and continuous delivery, is a modern software development practice that automates the process of building, testing, and releasing applications ([GeeksForGeeks](https://www.geeksforgeeks.org/devops/what-is-ci-cd/)). For this lab, I will be implementing a checklist that Github will run every time I push my code. It will look as such:

- **Workflow**: I will have a YAML file in my `.github/workflows/` directory named `cicd.yaml` that will trigger a run and jobs to execute
- **Job**: There will be a runner VM responsible for executing a list of steps. I will have a single job named `terraform`.
- **Step**: Steps will be either a reusable action that someone published (uses:) or a shell command (run:). If the step fails, the job will stop and mark the run.

## Terraform Project Creation

Starting in my existing repository, I checked out a branch for this module:

<img width="474" height="51" alt="image" src="https://github.com/user-attachments/assets/15880d17-673e-4a0c-bd95-84a0e0e6b9ed" />

After this, I navigated to my mod9 directory and made the following files:

<img width="358" height="165" alt="image" src="https://github.com/user-attachments/assets/81665be4-1e53-4244-9903-8e6cbe4a582d" />

Starting with `main.tf`, I added the following configuration:

```terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}

provider "aws" {
  region = "us-east-1"

  # Point at floci instead of real AWS
  endpoints {
    s3       = "http://localhost:4566"
    dynamodb = "http://localhost:4566"
    lambda   = "http://localhost:4566"
    iam      = "http://localhost:4566"
  }

  # Dummy credentials for local testing
  access_key = "test"
  secret_key = "test"

  # Skip real AWS validation
  skip_credentials_validation = true
  skip_metadata_api_check     = true
  skip_requesting_account_id  = true

  # Required for S3 path-style access
  s3_use_path_style = true
}

variable "student_name" {
  type        = string
  description = "Short lowercase name used to prefix every resource"
  default     = "student"

  validation {
    condition     = can(regex("^[a-z]{2,10}$", var.student_name))
    error_message = "Student name must be 2-10 lowercase letters."
  }
}

resource "aws_s3_bucket" "website" {
  bucket = "${var.student_name}-course-website"
}

resource "aws_s3_bucket_versioning" "website" {
  bucket = aws_s3_bucket.website.id
  versioning_configuration {
    status = "Enabled"
  }
}

resource "aws_s3_bucket_website_configuration" "website" {
  bucket = aws_s3_bucket.website.id
  index_document {
    suffix = "index.html"
  }
  error_document {
    key = "error.html"
  }
}

resource "aws_s3_object" "index" {
  bucket       = aws_s3_bucket.website.id
  key          = "index.html"
  source       = "${path.module}/site/index.html"
  source_hash  = filemd5("${path.module}/site/index.html")
  content_type = "text/html"
}

resource "aws_s3_object" "error" {
  bucket       = aws_s3_bucket.website.id
  key          = "error.html"
  source       = "${path.module}/site/error.html"
  source_hash  = filemd5("${path.module}/site/error.html")
  content_type = "text/html"
}

resource "aws_dynamodb_table" "items" {
  name         = "${var.student_name}-course-items"
  billing_mode = "PAY_PER_REQUEST"
  hash_key     = "id"

  attribute {
    name = "id"
    type = "S"
  }
}

resource "aws_iam_role" "lambda" {
  name = "${var.student_name}-lambda-role"

  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Action    = "sts:AssumeRole"
      Effect    = "Allow"
      Principal = { Service = "lambda.amazonaws.com" }
    }]
  })
}

resource "aws_lambda_function" "api" {
  function_name = "${var.student_name}-items-api"
  role          = aws_iam_role.lambda.arn
  runtime       = "python3.12"
  handler       = "lambda_function.lambda_handler"
  filename      = "${path.module}/lambda.zip"
}

output "site_url" {
  value = aws_s3_bucket_website_configuration.website.website_endpoint
}

output "table_name" {
  value = aws_dynamodb_table.items.name
}

output "function_name" {
  value = aws_lambda_function.api.function_name
}
```
Next, the site files:

<img width="529" height="125" alt="image" src="https://github.com/user-attachments/assets/131df2c9-3adc-4e14-b006-845ddf06f6a7" />

<img width="562" height="124" alt="image" src="https://github.com/user-attachments/assets/e6227487-507a-4792-9955-633ba0671c28" />

I lastly set my gitignore to the following:

<img width="416" height="94" alt="image" src="https://github.com/user-attachments/assets/060fa623-b522-4846-9c4b-9fa3061aab64" />

Now that all of my files are configured, I am going to commit my initial work:

<img width="679" height="407" alt="image" src="https://github.com/user-attachments/assets/662e963b-da5d-41a7-b582-27c6f8b493ef" />

Navigating to the repo, I am able to see the files were successfully pushed on the branch:

<img width="916" height="473" alt="image" src="https://github.com/user-attachments/assets/762e54ff-e182-4295-9e8a-740b584451b1" />

## fmt and validate Workflow

As of right now, the mod9 work only includes my Terraform project. I will be adding the `cicd.yml` file now, creating my workflow.

<img width="393" height="400" alt="image" src="https://github.com/user-attachments/assets/d182a5cf-39e5-423e-9d80-7a84e7cf30be" />

> note: this directory should be on the root repo directory. I moved it once created.

I tried committing on main and was not able to see any actions.

<img width="780" height="165" alt="image" src="https://github.com/user-attachments/assets/f6b1c31a-f346-4bd9-8403-7dfc9d4fa61b" />

After this, I repeated on the lab branch:

<img width="816" height="214" alt="image" src="https://github.com/user-attachments/assets/da3ed9a7-a85f-4e24-92c1-9ec6021b691d" />

I am able to see the workflow!

<img width="597" height="225" alt="image" src="https://github.com/user-attachments/assets/8e107b98-29dc-476a-9fe2-db56910d7f30" />

The reason I can see it on the `cicd-floci` branch and not the `master` branch is due to the fact that the former is the branch that holds the pipeline and can start it in the configuration.

### Time to break it!

In my `main.tf` file, I changed the formatting on one line to say `bucket="${var.student_name}-course-website"` and stripped the leading spaces from the line. 

<img width="466" height="260" alt="image" src="https://github.com/user-attachments/assets/526206cb-61c1-497d-b3e2-daf9a1398483" />

Then, I fixed it using `terraform fmt` and I was able to see the green run!

<img width="428" height="408" alt="image" src="https://github.com/user-attachments/assets/8249d339-20c9-4135-8d59-2ed883833707" />

> note: I had to change my other .tf files in the repo to .txt files, as the repo was looking at all of my files every push, resulting in a false failure. After this change, my tests that are supposed to be green are green:)

Breaking it again to validate, I changed an instance of `var.student_name` to `var.student_nam`. I was able to find the error in validation:

<img width="465" height="346" alt="image" src="https://github.com/user-attachments/assets/2c4ac04f-9757-4e52-bc69-87f41dd0210a" />

## floci in the Pipeline and Plan

In my `cicd.yml` file, I appended the Start floci and Plan steps after the Validate configuration:

<img width="647" height="354" alt="image" src="https://github.com/user-attachments/assets/22283f07-50fc-42d5-96aa-2a956dda7e74" />

Committing and pushing, it comes back green!

<img width="427" height="192" alt="image" src="https://github.com/user-attachments/assets/be14e175-ca4a-4cc8-8ce8-abc47c628353" />

### Breaking it again

On `main.tf`, I deleted one of the lines from the provider block (I just commented it out). Reading the plan step after pushing, I can see the error in the Plan:

<img width="362" height="84" alt="image" src="https://github.com/user-attachments/assets/22037b58-401e-454f-8b5c-8318135b12c3" />

<img width="469" height="253" alt="image" src="https://github.com/user-attachments/assets/6579990e-9ecd-4439-97d4-1282f2945be8" />

## Apply and Verify

As of right now, the workflow contains seven steps, stopping at plan. I an now going to implement the steps that will deploy and check the deployment, finishing the job with destroy. I appended the following four steps to `cicd.yml`:

<img width="984" height="370" alt="image" src="https://github.com/user-attachments/assets/3e1e5945-59bb-4e78-bc5d-ef7ac2497f0e" />

### Breaking it (third time)

At the current moment, the Lambda build package occurs after the Apply task. Pushing this as it is returns the following error:

<img width="584" height="269" alt="image" src="https://github.com/user-attachments/assets/bd1f48d3-b282-4036-bf41-93c6bc516fd0" />

Now, to fix it. I added the following to `cicd.yml`:

<img width="337" height="149" alt="image" src="https://github.com/user-attachments/assets/0047a33f-86b2-404e-86cb-f3ad49cb193e" />

<img width="581" height="173" alt="image" src="https://github.com/user-attachments/assets/4ae235fd-14f8-4a88-acc1-af65a19b3a67" />

The last part of the loop is to destroy our terraform job via `cicd.yml`:

<img width="470" height="65" alt="image" src="https://github.com/user-attachments/assets/951e73fa-e6be-4f81-b7dc-9f3c18fa4178" />

<img width="768" height="411" alt="image" src="https://github.com/user-attachments/assets/2f3f90bf-49ca-4be4-92a8-9eb9566daec6" />

## Pull Requests and Gating

In my terminal, I ran the following commands to branch off of `cicd-floci`, edit the paragraph text on the index page, pushing the branch, and opening a pull request:

<img width="735" height="472" alt="image" src="https://github.com/user-attachments/assets/904edfef-1593-41f1-8ecd-abc70be5facd" />

From here, I was able to create a pull request:

<img width="885" height="686" alt="image" src="https://github.com/user-attachments/assets/b25610a5-5627-4e80-9946-a8bf961982a3" />

A few moments later, the checks passed!

<img width="547" height="322" alt="image" src="https://github.com/user-attachments/assets/a2d35a0a-f397-4d32-9989-a6f1cbd9d213" />

Following this, I merged into `cicd-floci`.

**this concludes my work for this lab.**

## Reflection

- I learned a lot from this lab about utilizing Github into my Terraform workflow. It was incredibly useful to see the failures, as it helped me understand what errors mean what and how to fix them. I ran into another error on my own with the destroy not working because of the bucket not being empty, and I was able to do research on how to force empty the bucket for deletion.