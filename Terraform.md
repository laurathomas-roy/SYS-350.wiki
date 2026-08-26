## Terraform: What is it?

**"Terraform is an infrastructure as code tool that lets you build, change, and version cloud and on-prem resources safely and efficiently."** ([link](https://developer.hashicorp.com/terraform/intro))

Terraform can be utilized to create readable configuration files for use within infrastructure. It can manage networking, storage, and computing resources, as well as DNS and SaaS. Through APIs, Terraform can create and manage resources on cloud platforms/other services. As mentioned, Terraform allows for the creation of configuration files, and works in three main steps:

1. Write! Within the configuration files, resources and their utilizations can be established. An example of this is deploying VMs with load balancing on a network.

2. Plan! In this step, Terraform will create a plan to execute that lays out how the infrastructure will be modified through creation, changes, and destruction.

3. Apply! Terraform will lastly perform the plan in order and properly utilize resources to not run into any issues with scaling. The example given in the documentation is "if you update the properties of a VPC and change the number of virtual machines in that VPC, Terraform will recreate the VPC before scaling the virtual machines."

![terraform steps](https://github.com/user-attachments/assets/4d763948-e741-4d65-8a8c-92ad8ce37530)

## Benefits of Terraform

- **Managing Infrastructure:** This includes such things like plugins for Terraform, either created by providers or yourself! These can be used to quickly deploy common infrastructure configurations.
- **Tracking Infrastructure:** On top of managing infrastructure, Terraform can also track it through a [state](https://developer.hashicorp.com/terraform/language/state) file. This file keeps track of the resources to map to the configuration and metadata. It uses this state to determine what changes should be made to the infrastructure. 
- **Automating Changes:** With Terraform, the configuration files declare the end state of the infrastructure, meaning that step-by-step instructions are not needed. Terraform determines the resource dependencies and creates/modifies non-dependent resources in parallel, allowing for efficient resource provision.
- **Standardizing Configurations:** Terraform's [modules](https://developer.hashicorp.com/terraform/language/modules) allow for defining configurable collections of infrastructure. These can be written or used from the Terraform Registry, much like plugins. Modules can be used for when you are dealing with collections of resources with similar configurations (like networking resources). Modules help standardize the provisioning of infrastructure and help for proper resource management.