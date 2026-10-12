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

### Initializing the Project

Now. I will initialize my project! 

<img width="679" height="235" alt="image" src="https://github.com/user-attachments/assets/956ddd53-2c03-403f-8835-8016b80ed588" />

<img width="667" height="46" alt="image" src="https://github.com/user-attachments/assets/0e5e0b46-8e94-4ed8-8545-9da259370bc5" />

## Variables and the Control Panel

### The services Variable

Each key in `services` is a short name, such as `gitea` or `wordpress`. These containers will be built as `lthomasroy-<key>`. The `network` field names a segment, not a full network name. It will be built as `lthomasroy-<network>-net`. Below shows the `services` variable being added to `main.tf`:

<img width="765" height="288" alt="image" src="https://github.com/user-attachments/assets/f046166d-2c19-4eaf-a03c-f677fbbf5179" />

### The vms Variable

Each key in `vms` is a full domain name, which will be prefixed with my student name in `tfvars`. The `os` field selects an OS profile from `locals`. Memory and vCPU are optional overrides. Below shows the `vms` variable and the OS validation block being added to `main.tf`:

<img width="774" height="316" alt="image" src="https://github.com/user-attachments/assets/fde7b534-2c0b-4366-b6c5-b7bd2b10148f" />

