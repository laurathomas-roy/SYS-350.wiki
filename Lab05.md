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

### Networks and Port Isolation

Below, I added the `networks`, `corp_octet`, and the three image-path variables to my `main.tf`:

<img width="984" height="624" alt="image" src="https://github.com/user-attachments/assets/735b9970-1c1c-4555-8b8c-159ce76cc4ff" />

### OS Profiles with Locals

Windows VMs require UEFI firmware, a SATA disk bus, and an e1000e NIC. Ubuntu needs BIOS boot, virtio disk, and a virtio NIC. I will store these differences once in `locals`:

<img width="785" height="829" alt="image" src="https://github.com/user-attachments/assets/439b1697-963d-4254-92b6-c28a2571ca69" />

### Modifying terraform.tfvars

Within `terraform.tfvars`, I set my `student_name` variable, my `networks` list, and my `corp_octet`:

<img width="470" height="205" alt="image" src="https://github.com/user-attachments/assets/d6c8fe18-e55f-49fc-b7d8-592fa63bf3da" />

## Docker Networks and Gitea

### The Docker Network Resource

Each segment in `var.networks` becomes one bridge network.  It is built from my student_name and the segment key. Below shows adding the `docker_network.segment` to `main.tf`:

<img width="459" height="117" alt="image" src="https://github.com/user-attachments/assets/667fb079-b353-43fb-be48-2eee0bbcbffc" />

### The Docker Container Resource

One resource block will handle every service. The `for_each` will iterate the `services` map. Below shows appending `docker_container.service` to `main.tf`:

<img width="531" height="530" alt="image" src="https://github.com/user-attachments/assets/0d98ea5c-ccf2-42cc-a42b-7c0df7edf601" />

### Adding Gitea to tfvars

Gitea only needs one container, one network, and two ports (HTTP 300 and SSH 2222). I will only be publishing the web port for this lab. In `terraform.tfvars`, I added the following:

<img width="387" height="175" alt="image" src="https://github.com/user-attachments/assets/b1994db7-5e53-4668-914b-4b97625d44ca" />

### Plan and Apply

Now, time to plan! I ran `terraform plan` to make sure the proper resources are being created:

<img width="908" height="429" alt="image" src="https://github.com/user-attachments/assets/793ccb0f-8955-4233-bf2c-9c32ddff7cca" />

Everything looks correct, so now I will apply with `terraform apply`:

<img width="706" height="422" alt="image" src="https://github.com/user-attachments/assets/6a5e7263-d7ca-4cb7-b799-808285dd8961" />

### Verify

Below shows proper application of my Terraform project:

<img width="988" height="180" alt="image" src="https://github.com/user-attachments/assets/2973a3c5-b968-4fdc-9eb0-7aec237d0683" />

<img width="900" height="332" alt="image" src="https://github.com/user-attachments/assets/dc740291-e9fd-4149-8582-42cbbe064840" />

I set up Gitea, creating my admin account. I can now access my Gitea instance!

<img width="625" height="397" alt="image" src="https://github.com/user-attachments/assets/168978a5-961a-4c11-8f01-fb307409d98f" />

## Wordpress and MySQL

Gitea runs alone. WordPress does not. The WordPress image expects a MySQL server, database name, user, and password at first boot. Without them, the setup wizard fails with a database connection error.

In Docker Compose I would declare both services and a shared network. Here the services map plays that role. MySQL and WordPress will be added as two entries on the same segment.

### MySQL Entry

MySQL requires four environment variables, and the database user and password must match what Wordpress uses later. Within `terraform.tfvars, I extended the `services` map with `mysql` and `wordpress`:

<img width="486" height="563" alt="image" src="https://github.com/user-attachments/assets/747a9f42-2404-4203-99de-15c9614f599d" />

### Apply and Verify Wordpress

Same as before, I applied the changes and verified the existence of the containers:

<img width="990" height="494" alt="image" src="https://github.com/user-attachments/assets/b788e55f-9f30-4516-9450-b43c16e885bb" />

<img width="519" height="285" alt="image" src="https://github.com/user-attachments/assets/ba869348-dc60-47b7-ac5d-8b3bbd2a4e19" />

<img width="651" height="402" alt="image" src="https://github.com/user-attachments/assets/813ad83b-2cbf-48b1-b777-f72a552feb1d" />

### Cross-Network Isolation Check

Containers on `lthomasroy-devops-net` cannot reach containers on `lthomasroy-web-net`. I can test this from Gitea:

<img width="976" height="165" alt="image" src="https://github.com/user-attachments/assets/02a2e7cb-5c74-465f-92bf-d3fceca25e60" />

I added more services using the same pattern as the other services. Below are the added services and their execution:

<img width="461" height="495" alt="image" src="https://github.com/user-attachments/assets/02f9a03c-ee97-4505-a1ea-91128fba7f70" />

<img width="979" height="197" alt="image" src="https://github.com/user-attachments/assets/5a8226c7-f384-4f64-ba8e-5af1aba2dca6" />

Drawio:

<img width="484" height="225" alt="image" src="https://github.com/user-attachments/assets/8be016c2-29d7-405c-bd8f-ef745ea63ef2" />

Vaultwarden:

<img width="461" height="177" alt="image" src="https://github.com/user-attachments/assets/209c248b-8c3d-4e92-8cf4-601cd317a937" />

StirlingPDF:

<img width="482" height="146" alt="image" src="https://github.com/user-attachments/assets/61eae244-b802-4d3a-b00c-2b64df22602a" />

Privatebin:

<img width="596" height="245" alt="image" src="https://github.com/user-attachments/assets/c9d774e8-2a2e-473a-a107-5250c7162b5e" />

> It doesn't like my browser but that's an issue on my side, it executed properly!

Now, to add two of my choice to add! I chose CyberChef and Jellyfin:

<img width="445" height="204" alt="image" src="https://github.com/user-attachments/assets/5cce5987-71fa-41a5-8707-16b2495b4378" />

<img width="640" height="282" alt="image" src="https://github.com/user-attachments/assets/92290e32-5c02-431e-b670-0959b7dea502" />

<img width="583" height="253" alt="image" src="https://github.com/user-attachments/assets/7b9e1913-e327-4f23-8107-f6847d549fba" />

I can see how modular `terraform.tfvars` is by commenting out one of my services and applying again. I can see that only that one container is removed:

<img width="467" height="97" alt="image" src="https://github.com/user-attachments/assets/eb4f355d-5c75-445a-b1cb-2714d7a87c8a" />

<img width="763" height="151" alt="image" src="https://github.com/user-attachments/assets/31659186-7a4f-4fee-927e-6aed54c5d342" />

## KVM VMs and Cloud-Init

All three VMs sit on one NAT network. The third octet comes from `corp_octet` so two students on one host use different subnets. I appended the `libvirt_network.corp` resource to `main.tf`:

<img width="436" height="369" alt="image" src="https://github.com/user-attachments/assets/13724283-0318-4030-b0f4-4a8a2ad92557" />

Now, I am going to create a hashed password that doesn't have to live in user-data or cloud-init logs. On my hypervisor host, I ran the following:

<img width="665" height="110" alt="image" src="https://github.com/user-attachments/assets/8339210b-1fac-44fb-b6f3-813d79fa10a4" />

I saved this hash into `cloud-init-server.yaml` with the following config (pasted from assignment, not my hash):

```
# users block: hash goes in hashed_passwd
users:
  - default
  - name: ${student_name}
    lock_passwd: false
    hashed_passwd: $6$rounds=65536$sys350salt$K3f...longhash...==
    ssh_authorized_keys:
      - ${ssh_public_key}

ssh_pwauth: true

# runcmd: chpasswd -e accepts an already-hashed password
runcmd:
  - echo 'root:$6$rounds=65536$sys350salt$K3f...longhash...==' | chpasswd -e
  - systemctl restart sshd
```

I will now crate the entirety of my `cloud-init-server.yaml` file:

```
#cloud-config
# cloud-init-server.yaml: Part I, no Docker packages yet
# Paste the openssl passwd -6 hash you generated into hashed_passwd
# and the root line below. Keep the $6$ prefix and full hash string.
# First line MUST be #cloud-config or cloud-init ignores this file.
hostname: ${hostname}
fqdn: ${hostname}.local

users:
  - default
  - name: ${student_name}
    gecos: "Student User"
    sudo: "ALL=(ALL) NOPASSWD:ALL"
    groups: users, admin
    shell: /bin/bash
    lock_passwd: false
    hashed_passwd: $6$rounds=65536$REPLACE_SALT$REPLACE_HASH
    ssh_authorized_keys:
      - ${ssh_public_key}

ssh_pwauth: true

package_update: true
packages:
  - openssh-server
  - curl
  - wget
  - vim
  - git
  - net-tools

runcmd:
  - echo 'root:$6$rounds=65536$REPLACE_SALT$REPLACE_HASH' | chpasswd -e
  - systemctl restart sshd
  - echo "${hostname} - SYS-350 Enterprise VM" > /etc/motd
```

### Cloud-Init Disk and Ubuntu Volumes

I added `libvirt_cloudinit_disk.init`, `libvirt_volume.ubuntu_base`, and `libvirt_volume.vm_disk to `main.tf`:

<img width="680" height="787" alt="image" src="https://github.com/user-attachments/assets/b55f2c96-9932-418f-beee-dc01177a2439" />

### Windows Disk Copies

Windows can't use cloud-init, and each Windows VM gets a full standalone copy of its golden image. Below shows the added `terraform_data.windows_disk` resource:

<img width="772" height="312" alt="image" src="https://github.com/user-attachments/assets/85a2f331-cbbc-461c-964c-f6bfc9d58706" />

### The Domain Resources

Two domain resources keep firmware handling clear. Windows VMs use UEFI. Ubuntu uses BIOS. Both set running = true so libvirt starts the domain after create. Without that flag, provider 0.9 leaves the domain shut off. Below shows the addition of `libvirt_domain.windows` and `libvirt_domain.ubuntu` to `main.tf`:

<img width="677" height="748" alt="image" src="https://github.com/user-attachments/assets/2521dc47-bf5d-487e-8e5e-d32538d3aeed" />

As well as this, I added the following to `terraform.tfvars`:

<img width="293" height="240" alt="image" src="https://github.com/user-attachments/assets/b46049c5-cc52-4734-a71e-8d8fe0d137e6" />

## Deploy and Verify

Before running everything, I added outputs to the bottom of `main.tf`:

<img width="757" height="453" alt="image" src="https://github.com/user-attachments/assets/3c98fdb5-e44a-480d-a5af-c0bff385f333" />

Time for the apply!!

<img width="677" height="561" alt="image" src="https://github.com/user-attachments/assets/f305dcf7-3c9a-4a68-b84f-df79333136c0" />

<img width="569" height="801" alt="image" src="https://github.com/user-attachments/assets/130d16e6-3c86-4997-9568-bdcd418fd189" />

## Verification Checklist

Check all Docker services are up, prefixed with my student name:

<img width="1327" height="342" alt="image" src="https://github.com/user-attachments/assets/4cddce42-f649-450e-8b9b-63711531059f" />

Check there are three bridge networks: devops, internal, and web:

<img width="870" height="89" alt="image" src="https://github.com/user-attachments/assets/1e36532d-309c-4ffc-88b3-1a01301efc62" />

Check Gitea login page:

<img width="496" height="248" alt="image" src="https://github.com/user-attachments/assets/0dd67d0d-0a57-41f9-9415-313d0858d8b1" />

Check Wordpress:

<img width="889" height="526" alt="image" src="https://github.com/user-attachments/assets/7cf3b76a-a4ab-4276-b4f4-c91c9950c47f" />

Check that there is a cross-network block between devops container and web container:

<img width="883" height="92" alt="image" src="https://github.com/user-attachments/assets/1a32d827-ca4f-4215-a636-be1621526f5b" />

Check for three KVM domains, running or shut off:

<img width="636" height="110" alt="image" src="https://github.com/user-attachments/assets/8241ae21-0845-464c-b936-13fcb7e54343" />

Check that `lthomasroy-corp-lan` is active:

<img width="672" height="98" alt="image" src="https://github.com/user-attachments/assets/2432608b-34cb-4e9a-85f2-96494ebe0480" />

IPs in my octet:

<img width="884" height="292" alt="image" src="https://github.com/user-attachments/assets/41f7b734-fea3-4ee4-98ad-07d39a83061e" />

Check state of networks, containers, volumes, domains, and cloud-init disks:

<img width="669" height="396" alt="image" src="https://github.com/user-attachments/assets/fbe28ecb-48f1-416c-9192-71758d653983" />

Lastly, pinging between VMs:

<img width="630" height="492" alt="image" src="https://github.com/user-attachments/assets/f6c07ce2-8041-4230-a526-93ac982499e4" />

<img width="609" height="545" alt="image" src="https://github.com/user-attachments/assets/d8bb6a4b-480c-4c73-9ecc-7a8ed2880f7e" />

> for some reason, I cannot ping to certain VMs from each VM. I am, however to connect to all three in some way.

**this concludes my work for this module!!**