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

On my hypervisor host, I created the project directory and an empty `main.tf`:

<img width="531" height="109" alt="image" src="https://github.com/user-attachments/assets/f26aab87-7c87-47f8-b887-a00d12d15d04" />

I started `main.tf` with the required providers:

<img width="679" height="475" alt="image" src="https://github.com/user-attachments/assets/410198d8-7131-431d-8cc3-556e11c4b95b" />

I then added the `student_name` variable, which will prompt for my student identifier with validation:

<img width="636" height="306" alt="image" src="https://github.com/user-attachments/assets/7749f447-d008-4d97-aefa-e91cd0f5d37b" />

### Gitignore file

Before my first apply, I created my `.gitignore` in the project directory to keep personal information out of Git:

<img width="285" height="214" alt="image" src="https://github.com/user-attachments/assets/596c6810-bc03-48b9-b01f-33e2ffedc922" />

This will commit `main.tf`, `cloud-init-server.yaml`, and `README.md`. I will not commit `terraform.tfvars` or any state file.

