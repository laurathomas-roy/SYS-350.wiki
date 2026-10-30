# [Module 2: Introduction to Terraform](https://research.cyfidant.com/sys350//module2-lecture.html)

## Manual Infrastructure

As completed in the previous lab, I built everything by hand. This included `virt-install` to create VMs, `virsh net-define` to create networks, and `docker run` to start containers. While this procedure works well for learning environments, it does not work equally as well for production:
- **Not Reproducible:** If anything happens to my server, it will be incredibly difficult to efficiently and quickly reimplement it, especially if I do not have every single command and procedure documented.
- **Not Version-Controlled:** It is impossible to know without in-depth documentation when network configurations were updated and changed. 
- **Not Scalable:** Similar to not being reproducible, implementing a large amount of VMs manually is incredibly error-prone and tedious.
- **Not Auditable:** With manual changes, there is no log on how anything was fixed if broken unless there is VERY in-depth documentation easily accessible.
With these downsides in mind, it is important to focus on alternative methods of managing infrastructure!

> **Infrastructure as Code (IaC):** the practice of managing infrastructure through machine-readable config files instead of manual commands

For our infrastructure, we will be utilizing [Terraform](https://github.com/laurathomas-roy/SYS-350/wiki/Lab02/Terraform). It is not the only existing IaC tool, but it is the dominant one for infrastructure provisioning.

> note: specific Terraform documentation is updated in my Terraform wiki page

## Terraform + Docker

In module 1, I ran these commands to deploy Nginx on my VM:

```
# Module 1: manual Docker deployment
docker pull nginx:latest
docker run -d --name web-server -p 8080:80 nginx:latest
```

From this, I am going to convert it over to Terraform using the Docker provider.

### The Docker Provider

To begin, I downloaded and installed Terraform on my server. I used the [Terraform Documentation](https://developer.hashicorp.com/terraform/install#linux) to  guide my installation process.

First, I ensured my system is up to date and installed the proper packages to be able to verify HashiCorp's GPG signature.

`sudo apt-get update && sudo apt-get install -y gnupg software-properties-common`

After this, I ran the following command to properly install terraform:

```
wget -O - https://apt.releases.hashicorp.com/gpg | 
sudo gpg --dearmor -o /usr/share/keyrings/hashicorp-archive-keyring.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com $(grep -oP '(?<=UBUNTU_CODENAME=).*' /etc/os-release || lsb_release -cs) main" | 
sudo tee /etc/apt/sources.list.d/hashicorp.list
sudo apt update && sudo apt install terraform
```

Very easy process, and now terraform was installed! After that was correctly installed, I created a new file named `main.tf` and placed it inside of a directory so each of my terraform deployments have their own folder. I made a folder called mod2 for this initial deployment.

<img width="383" height="190" alt="image" src="https://github.com/user-attachments/assets/590ea012-fe7c-4678-80db-e5965b535b78" /> 

Before creating the container, I need an image. `docker-image` pulls or builds an image for me! I added this block to my `main.tf` below the provider block:

<img width="522" height="95" alt="image" src="https://github.com/user-attachments/assets/98207c36-9a69-40d2-83e3-6176e56c88fd" />

As done previously with libirt, I created virtual networks. With Docker, I can create networks with the `docker-network` resource. I added the following block to my `main.tf`:

<img width="526" height="65" alt="image" src="https://github.com/user-attachments/assets/6a31c765-6578-4519-88a0-d4852d7797a8" />

Now, I want to add the `docker_container` resource, which defines a running container. I added the following block:

> this is the equivalent of `docker run`!

<img width="692" height="245" alt="image" src="https://github.com/user-attachments/assets/9677aea2-a6cf-448e-abf1-458886a6d173" />

Volumes persist data beyond the container's lifetime. This is the Terraform equivalent of `docker volume create` and `-v` flags. I added the following block to `main.tf` above the container resource:

<img width="355" height="66" alt="image" src="https://github.com/user-attachments/assets/063c9792-df7a-49f4-9219-2474390b4258" />

Lastly, I updated the container resource to add a `volumes` block:

<img width="395" height="93" alt="image" src="https://github.com/user-attachments/assets/8c4b581f-4af9-4524-ab15-55ee51031363" />

Below is the completed config after adding the `variable` block and the `output` block:

<img width="523" height="815" alt="image" src="https://github.com/user-attachments/assets/26ee190e-8f58-495b-bc4d-fd91cc23978d" />

## Testing Configuration

Now that I have completed my configuration, I can attempt to run some commands. First, I initialized the working directory with `terraform init`:

<img width="644" height="393" alt="image" src="https://github.com/user-attachments/assets/65437dc8-1b5a-4ae4-8a51-ef3bd46d45a0" />

Next, I previewed what Terraform would create  with `terraform plan`:

<img width="815" height="323" alt="image" src="https://github.com/user-attachments/assets/89f4b646-6859-4ade-a349-f2d5c3438d84" />

After this, I created the resources (typing yes when prompted) with `terraform apply`: 
<img width="650" height="348" alt="image" src="https://github.com/user-attachments/assets/ccf5ce2b-a6a1-4291-8462-54b70582d8d2" />

I verified if the container was running with `docker ps` and then tore down all of the resources when done with `terraform destroy`:

<img width="887" height="327" alt="image" src="https://github.com/user-attachments/assets/2c554c99-64f0-4df2-89d6-9b9addf73f91" />

# Terraform and Libvirt

The `dmacvicar/libvirt` provider lets Terraform manage KVM/libvirt resources - networks, storage pools, volumes, and VM domains. 

```
# Configure the libvirt provider
terraform {
  required_providers {
    libvirt = {
      source  = "dmacvicar/libvirt"
      version = "~> 0.9"
    }
  }
}

provider "libvirt" {
  uri = "qemu:///system"
}
```

Below are differences between the work I did in Module1 and Module2:

#### Module 1: XML + virsh

- Write XML file manually
- `virsh net-define lan.xml`
- `virsh net-start lan`
- `virsh net-autostart lan`
- Three commands + XML file

#### Module 2: Terraform HCL

- Define network in `main.tf`
- `terraform apply`
- One command, one file
- Includes autostart, DHCP, DNS
- Easily destroyed and recreated

## The Complete Libvirt Stack

I created the file `main-libvirt.tf` in a new directory, `~/mod2/libvirt`. I implemented network resources, storage pool and volume, domain VM resource, and a variable for VM resources and outputs for the network and VM IP.

<img width="664" height="936" alt="image" src="https://github.com/user-attachments/assets/17d2ef59-22f4-4b94-b4f3-20cc2d1d215f" />

<img width="735" height="936" alt="image" src="https://github.com/user-attachments/assets/d4a4c0a0-aef4-42f3-a44d-4b42c59feb92" />

<img width="775" height="484" alt="image" src="https://github.com/user-attachments/assets/dce773d3-4fe4-4d4a-b8d7-2d8219eac1a6" />

## Testing Configuration

Now that I have completed my configuration, I can attempt to run some commands. First, I initialized the working directory with `terraform init`:

<img width="642" height="392" alt="image" src="https://github.com/user-attachments/assets/782a6ae7-51e9-40d4-bfc7-e6a431fe2f64" />

Next, I previewed what Terraform would create  with `terraform plan`:

<img width="1036" height="409" alt="image" src="https://github.com/user-attachments/assets/a61d089f-d1d0-4709-84c8-c43b64e628c4" />

After this, I created the resources (typing yes when prompted) with `terraform apply`: 

<img width="875" height="306" alt="image" src="https://github.com/user-attachments/assets/6cdbc330-743f-430c-a306-ca707cdd4b4a" />

I verified if the VM was running and the network exists with `virsh list --all` and `virsh net-list --all`. 

<img width="531" height="189" alt="image" src="https://github.com/user-attachments/assets/5a4b9fa3-c3f7-40e2-81bc-5c1da6d040ef" />

Lastly, I tore down all of the resources when done with `terraform destroy`:

<img width="890" height="273" alt="image" src="https://github.com/user-attachments/assets/afed28c0-00e8-4a5e-a5cd-2df67f372151" />

> this replaces the entire module 1 KVM workflow: network definition, storage pool setup, disk image creation, and VM provisioning!

## State Management and Git

The state file (`terraform.tfstate`) is Terraform's memory. It stores the mapping between your configuration and the real infrastructure - resource IDs, attributes, dependencies, and metadata. Without it, Terraform cannot know what it manages.

```
# View the current state
terraform show

# List all resources in state
terraform state list
docker_container.web_server
docker_image.nginx
docker_network.lan

# Show details of a specific resource
terraform state show docker_container.web_server

# Remove a resource from state (does not destroy it)
terraform state rm docker_container.web_server
```

> state should NEVER be committed to public Git, as it may contain sensitive data!!

```
# .gitignore for Terraform projects
.terraform/
terraform.tfstate
terraform.tfstate.backup
terraform.tfstate.*.backup
*.tfvars
!example.tfvars
crash.log
override.tf
override.tf.json
*_override.tf
*_override.tf.json
```

### Version Control w/ Git

To end, I made sure to link my Github repository to my local machine. With this, I can commit my .tf files to my repo for safe keeping.

<img width="647" height="287" alt="image" src="https://github.com/user-attachments/assets/e3b5174f-2bdc-4100-a0b1-b1998ccf234f" />

**This concludes my work for this lab!**