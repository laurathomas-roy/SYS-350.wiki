# Module 10: CI/CD Local

In the previous lab, I worked with Github Actions with Floci and Terraform. This lab is going to expand on the skills from the previous lab, running dockur containers on my lab host.

## Why CI/CD for Local VMs

For this lab, there are a number of new aspects. Firstly, the infrastructure will be staying up, not destroyed at the end. Next, the Windows VMs will utilize `/dev/kvm`, which will act as a self-hosted runner