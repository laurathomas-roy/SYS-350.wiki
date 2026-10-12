# Module 5: Enterprise Build with Terraform

> In this module, I will build a Terraform project that deploys Docker services and KVM virtual machines. I will write `main.tf` phase by phase with `terraform.tfvars` as my control panel!

I will be building one Terraform project that deploys two kinds of infrastructure on the same hypervisor host:


```
Docker services (host)

    Bridge networks for segmentation
    Containers: Gitea, WordPress, MySQL, and more
    Provider: kreuzwerker/docker

KVM virtual machines

    Windows Server, Windows 11, Ubuntu Server
    cloud-init on the Linux guest
    Provider: dmacvicar/libvirt
```

## Project Setup and Providers

